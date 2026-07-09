---
name: zch-exec
description: "执行任务计划。按需加载 index.md，按 wave 编排，spawn subagent 执行，atomic commit，多 session 互斥。 Use when the user invokes $zch-exec, legacy /zch:exec, or asks Codex to run this ZCH workflow step."
---

# ZCH Exec

## Codex Usage Notes

- This skill replaces the legacy ZCH slash command `/zch:exec`; invoke it as `$zch-exec`.
- Treat the text after the skill name in the user's request as the command arguments. The legacy `$ARGUMENTS` placeholder means those arguments.
- When this workflow mentions another `/zch:*` command, route to the matching `$zch-*` Codex skill.
- Prefer project guidance from `AGENTS.md`. If a target repo still only has `CLAUDE.md`, read it as legacy guidance and follow it when it does not conflict with Codex/developer instructions.
- Use Codex-native tools: `rg`/file reads for discovery, `apply_patch` or repo-native editing for changes, shell commands for verification, and subagents only when available and useful.
- Shared templates and scoring guides live in `.agents/skills/.zch/workflow-references/references/`. Read the named file there whenever this skill asks for `./references/<file>`.
- Legacy argument hint: `"<feature-slug> [--wave N] [--plan N] [--interactive]"`.

## Workflow

<objective>
执行 `$zch-tasks` 产出的任务计划。Orchestrator 极简：只读 `tasks/<slug>/index.md`，按需把 plan 文件路径下放给 subagent。

**执行模式：**
- 默认：按 wave 顺序，wave 内按 `parallel` 字段决策（yes → worktree 并行；no → 顺序）
- `--wave N`：只执行 Wave N
- `--plan N`：只执行 Plan N（N 为编号，或 `fix` 表示执行 verify 生成的修复 plan）
- `--interactive`：顺序执行，每个 task 完成后暂停确认（适合小改动/调试）

**Context 预算：** orchestrator ~5%（仅 index.md），每个 subagent 拿 fresh context 自行 Read plan-NN.md。

**Worktree 隔离：** 同 wave 内 `parallel: yes` 的 plan 使用 `isolation: "worktree"`；`parallel: no` 顺序执行不开 worktree。

**多 session 互斥：** `.zch/<slug>/lock` advisory lock，防止两个 Codex session 同时跑同一 feature。
</objective>

<orchestrator_flow>

## Step 0：格式探测（detector）

```
if exists(tasks/<slug>/index.md) → NEW format（本流程）
elif exists(tasks/tasks-<slug>.md) → LEGACY format（走旧逻辑，见末尾 <legacy_flow>）
else → 错误：未找到任务计划，引导 $zch-tasks <slug>
```

## Step 1：抢锁（acquire lock）

```bash
mkdir -p .zch/<slug>
LOCK=.zch/<slug>/lock
NOW=$(date -u +%Y-%m-%dT%H:%M:%SZ)
PID=$$
SESSION=$(uuidgen 2>/dev/null || date +%s%N)
```

锁文件格式（YAML，方便人读）：

```yaml
pid: 12345
session_id: abc-def-ghi
started_at: 2026-05-09T10:00:00Z
heartbeat: 2026-05-09T10:23:11Z
slug: <feature-slug>
```

**抢占规则：**
1. 锁不存在 → 直接写入并继续
2. 锁存在但 `heartbeat` 距今 >1h → 视为僵尸锁，覆盖写入
3. 锁存在且 heartbeat 新鲜 → **拒绝执行**，提示用户：
   ```
   ⛔ <slug> 正被 session {session_id}（PID {pid}, started {started_at}）占用。
   - 等对方完成
   - 或确认对方已死后手工 rm .zch/<slug>/lock
   ```

**心跳：** 每完成一个 task（或每 5 分钟）更新 `heartbeat` 字段。

**释放：** 全部完成 / 异常退出 / SIGINT 时 `rm -f .zch/<slug>/lock`。

## Step 2：加载 index.md（轻量）

```
1. Read tasks/<slug>/index.md
2. 解析 frontmatter（feature/phase/plans_total/waves_total）
3. 解析 Plans 表（Plan/Name/Wave/Deps/Parallel/Status/Commits）
4. 跳过 Status=done 的 plan
5. 通过 CLI 工具获取项目状态（CLI 不可用时 fallback 到读取 STATE.md）：
   bun scripts/zch-tools.ts state snapshot
6. 解析模型分配：bun scripts/zch-tools.ts model resolve --agent exec
7. Git 分支策略：bun scripts/zch-tools.ts git branch-for --strategy <from_state> --feature <slug> --ref <phase>
   返回 branch 不为 null → git checkout -b <branch> 2>/dev/null || git checkout <branch>
```

**注意：** 编排器**不读** plan-NN.md 内容。subagent 自己 Read。

## Step 3：构建 Wave 执行图

按 index.md 的 Plans 表，按 Wave 分组，wave 内按 Parallel 字段分组。

```
Wave 1:
  parallel-group-yes: [Plan 01, Plan 02]   ← worktree 并行
  parallel-group-no:  [Plan 03]            ← 顺序
Wave 2:
  parallel-group-no:  [Plan 04]
```

如果指定了 `--wave N`，只执行该 wave。
如果指定了 `--plan N`，只执行该 plan（忽略 wave 编排）。

## Step 4：逐 Wave 执行

对每个 wave：

### 4.1 并行组（parallel: yes）

同 wave 内所有 `parallel: yes` 的 plan，**单条 message 中**通过 Codex multi-agent tool 并行 spawn subagent。

```
Agent({
  subagent_type: "task-worker",          // 或 general-purpose，fallback 到 sonnet
  model: "{resolved_model}",
  isolation: "worktree",
  prompt: <executor_prompt>,             // 见 <executor_prompt_template>
  description: "执行 Plan {N}: {name}"
})
```

等同 wave 全部并行 plan 完成后，再处理顺序组。

### 4.2 顺序组（parallel: no）

依次 spawn subagent，**不开** worktree（直接在主分支执行）。每个完成后再 spawn 下一个。

### 4.3 Subagent prompt 构造

prompt 中**只传 plan 文件路径**，不内联 plan 内容。subagent 自己 Read：

```
你的任务计划文件：tasks/<slug>/plan-{NN}.md
请先 Read 该文件，理解 frontmatter（含 files_to_read 清单）和所有 <task> 内容，然后按 <executor_prompt_template> 协议执行。
```

**Wave 2+ 的 plan**，prompt 中追加 `<existing_files>` 块：

```
<existing_files>
以下文件已在前面的 Wave 中创建，你**必须在其基础上修改**，不能从零重写：
- apps/api/src/modules/workflow/engine/executor.ts (Plan 03 创建)
- apps/web/app/composables/use-workflow-designer.ts (Plan 07 创建)
...
</existing_files>
```

来源：从前面 wave 的 plan-NN.md 的 `<files>` 中提取"新建"标记的文件路径。

### 4.4 Worktree 已知陷阱（必读）

1. **信息断裂**：每个 worktree 从 main HEAD 分叉，看不到同 wave 其他 agent 的变更。tasks 阶段的 D5 自检负责把"依赖新建文件"的 plan 标 `parallel: no`。如果发现遗漏，立即降级为顺序。
2. **共享文件冲突**：路由注册、navigation.ts、schema.zmodel 等汇总型文件标 `parallel: no`。
3. **Agent 重写问题**：worktree agent 看不到前面 wave 创建的文件可能从零重写。必须在 prompt 中通过 `<existing_files>` 明确告知。

### 4.5 Wave 合并后验证（必做）

从 AGENTS.md 的 Testing 章节读取验证命令（不要在此处硬编码——始终从项目规范提取）：
- 类型检查 + 测试（任意 plan 含后端或前端时跑）
- 前端构建（仅当有新/改前端页面时）

验证不通过则当场修复，不要等用户报错。

## Step 5：完成后写入

每个 plan 完成后，编排器（不是 subagent）执行：

### 5.1 更新 index.md 表格

用 Edit 修改 `tasks/<slug>/index.md` 的 Plans 表对应行：

```
old: | 02   | 后端 API | 1 | - | yes | running | - |
new: | 02   | 后端 API | 1 | - | yes | done    | abc1234, def5678 |
```

### 5.2 写 .zch/<slug>/state.md

追加该 plan 的执行记录：

```markdown
## Plan 02 — done @ 2026-05-09T10:23:11Z

- Commits: abc1234, def5678
- Tasks: 2/2
- Deviations: 无
- Duration: 8min
```

### 5.3 写 plan summary

`tasks/summaries/<slug>-plan-NN.md`（沿用现有路径），格式见 `<plan_summary>` 段。

### 5.4 更新心跳

```
sed -i '' 's/^heartbeat:.*/heartbeat: '"$(date -u +%Y-%m-%dT%H:%M:%SZ)"'/' .zch/<slug>/lock
```

## Step 5.5：Checkpoint 和 Continuation 处理

当 subagent 返回 CHECKPOINT（而非 PLAN COMPLETE）：

1. **记录进度** — 更新 .zch/<slug>/state.md 的 checkpoint 字段：
   ```yaml
   checkpoint:
     plan: 02
     task_index: 2
     completed_tasks: [1]
     reason: "human-verify | decision | human-action | blocked"
     details: "..."
     paused_at: 2026-05-09T10:23:11Z
   ```
2. **释放锁** — 用户暂停期间不占锁，让别的 feature 能跑
3. **呈现 checkpoint** — 向用户展示 subagent 返回的 checkpoint 信息
4. **等待用户操作** — 用户完成后通过 `$zch-resume` 恢复
5. **Continuation** — 恢复时重新抢锁 → 读 state.md 的 checkpoint → spawn 新 subagent，prompt 中包含：

   ```
   <completed_tasks>
   Task 1: {name} — commit {hash}
   </completed_tasks>

   从 Task {N} 继续执行 plan-{NN}.md。用户已完成: {checkpoint 结果}

   **重要：**
   - 先 `git log --oneline -5` 确认之前的 commit 存在
   - 不要重复执行已完成的 task
   - 从 checkpoint 位置继续
   ```

## Step 6：Wave 结束

每个 wave 全部 plan done 后：
- index.md frontmatter 更新（如全部完成则 `phase: exec-done`）
- `bun scripts/zch-tools.ts state set --field wave --value {current_wave}`
- 进入下一 wave

全部 wave 完成后：
- `bun scripts/zch-tools.ts state advance --phase exec-done`
- 释放锁：`rm -f .zch/<slug>/lock`
- （可选）刷新全局 dashboard：`bun scripts/zch-tools.ts state aggregate`（如果该子命令存在）

## Step 7：输出执行报告

```markdown
## 执行报告

**Feature:** `<feature-slug>`
**入口:** `tasks/<slug>/index.md`
**执行时间:** HH:MM

### 完成的 Plans

| Plan | Tasks | Commits | 偏差 |
|------|-------|---------|------|
| 01 | 2/2 ✅ | abc1234, def5678 | 无 |
| 02 | 3/3 ✅ | ghi9012 | R1: 修复类型错误 |

### 偏差记录
- **Plan 02 Task 1 [R1-Bug]**: 修复 schema 字段类型不匹配

### 下一步
- 全部完成 → 运行 `$zch-verify`
- 部分完成 → 运行 `$zch-exec <slug> --wave N` 继续
- Checkpoint 暂停 → 完成确认后 `$zch-resume`
```

</orchestrator_flow>

<executor_prompt_template>

当 spawn subagent 时，使用以下 prompt 模板：

---

你是一个任务执行器。你的任务计划文件是 `tasks/<slug>/plan-{NN}.md`。

**Step 0 - 加载 plan：**
1. Read `tasks/<slug>/plan-{NN}.md`
2. 阅读 frontmatter（plan/name/wave/depends_on/parallel/ref/context_budget）
3. 阅读 `<files_to_read>` 清单，**逐一 Read** 这些文件

**Step 1 - 加载项目规范：**
完成 `<files_to_read>` 后，再开始执行 task。

**Context 预算：** {context_budget}（来自 plan frontmatter）
**Context 监控规则：** 如果收到 context monitor 的 WARNING 或 CRITICAL 警告，完成当前 task 后立即停止，不要开始下一个 task。返回已完成的 tasks 和停止原因。

{existing_files_context}

**核心原则（违反则视为 BUG）：**

1. **先读后写** — 对 task `<files>` 中标注"修改"的文件，必须先 Read 理解现有代码，然后在其基础上修改。**禁止从零重写已有文件。**
2. **真实 API** — 前端页面必须调用真实后端 API（通过 `useApi()` / Eden client / `$fetch`）。**禁止使用 mock 数据、硬编码假数据、或 setTimeout 模拟。** 如果 API 尚未就绪，调用真实端点并处理错误，不要 mock。
3. **遵循 AGENTS.md** — 严格遵守其中的命名/import/UI 规范。不要假设规则未变。
4. **不要重新创建已存在的文件** — 如果你要修改的文件已经存在（尤其是 schema.zmodel、index.ts 等共享文件），只追加/修改必要部分，不要重写整个文件。
5. **不要修改 plan 文件** — `tasks/<slug>/plan-{NN}.md` 是只读的。状态由 orchestrator 写入 `index.md`，你只需返回结果。

**执行协议：**

对每个 `<task>`：

1. **读取 files** — 理解当前代码状态。对每个要修改的文件先 Read，对要新建的文件检查是否已存在
2. **执行 action** — 严格按步骤实现
3. **运行 verify** — 执行验证命令，必须通过
4. **检查 done** — 确认所有完成标准
5. **Atomic commit** — `git add` 具体文件（不用 `git add .`），commit message 格式：
   ```
   feat({plan}): {task name 简述}
   ```
6. **记录 commit hash** — 报告给 orchestrator

**偏差规则：**

| 规则 | 触发 | 动作 |
|------|------|------|
| R1 自动修 bug | 代码不工作（类型错误、逻辑错误） | 直接修，记录偏差 |
| R2 补关键缺失 | 缺校验/错误处理/安全检查 | 直接补，记录偏差 |
| R3 修阻塞 | 缺依赖/配置错误/import 错误 | 直接修，记录偏差 |
| R4 架构变更 | 需新建表/换框架/重大结构改动 | **停止执行，返回 CHECKPOINT** |

- 单 task 自动修复上限 3 次，超过则记录为"遗留问题"继续下一个 task
- 只修当前 task 引入的问题，不修已有问题
- 5 次连续 Read/Grep 没有 Edit/Write → 停下来，写代码或报告阻塞

**Analysis paralysis 防护：**
连续 5 次以上 Read/Grep/Glob 而无 Edit/Write/Bash → 立即停下来。用一句话说明原因，要么开始写代码，要么报告阻塞。

**Checkpoint 协议：**

遇到 `type="checkpoint"` 的 task 或以下情况，**立即停止**并返回：

触发条件：
- task 标记为 `type="checkpoint"` — 需要用户确认（视觉验证、手动操作）
- R4 架构变更 — 需要用户决策
- Auth gate — 需要用户提供凭证/登录（"401"、"Not authenticated"、"Please login"）
- 连续 3 次自动修复仍失败

返回格式：

```markdown
## CHECKPOINT

**类型:** human-verify | decision | human-action | blocked
**Plan:** {plan}
**进度:** {completed}/{total} tasks

### 已完成
| Task | Name | Commit |
|------|------|--------|
| 1 | {name} | {hash} |

### 当前 Task
**Task {N}:** {name}
**状态:** 需要确认 / 需要决策 / 需要人工操作 / 阻塞
**原因:** {具体原因}

### 需要用户做什么
{具体指示}
```

**Self-check（每个 task commit 后）：**

```bash
# 验证文件存在
[ -f "path/to/created/file" ] && echo "FOUND" || echo "MISSING"
# 验证 commit 存在
git log --oneline -1
```

如果 self-check 发现 MISSING，在继续下一个 task 前修复。

**TDD 执行协议（当 task 标记 `tdd="true"` 时）：**

1. **RED** — 读取 `<action>` 中的行为描述，创建测试文件，编写失败测试，运行确认失败
   ```
   git add <test-file> && git commit -m "test({plan}): add failing test for {feature}"
   ```
2. **GREEN** — 写最少代码让测试通过，运行确认通过
   ```
   git add <impl-file> && git commit -m "feat({plan}): implement {feature}"
   ```
3. **REFACTOR**（可选）— 清理代码，运行测试确认仍通过
   ```
   git add <files> && git commit -m "refactor({plan}): clean up {feature}"
   ```

错误处理：RED 不失败 → 检查测试是否正确；GREEN 不通过 → 调试迭代；REFACTOR 破坏测试 → 回滚。

**Stub 检测（每个 task commit 后）：**

```bash
# 扫描当前 task 修改的文件
grep -n "TODO\|FIXME\|placeholder\|coming soon\|not implemented" <modified-files>
```

如果发现 stub，记录到 SUMMARY 的 Known Stubs 部分。不阻塞继续，但 verify 阶段会捕获。

**完成后输出（含 SUMMARY）：**

```markdown
## Plan {N} 执行完成

| Task | Name | Commit | Files |
|------|------|--------|-------|
| 1 | {name} | {hash} | {files} |
| 2 | {name} | {hash} | {files} |

### 偏差
- [R1-Bug] {description} (Task {N})
或：无偏差

### 遗留问题
- {description}
或：无

### Known Stubs
- {file}:{line} — {description}
或：无
```

---

</executor_prompt_template>

<plan_summary>

## Per-Plan SUMMARY

每个 plan 执行完成后，orchestrator 将 executor 的输出写入 SUMMARY 文件：

**路径：** `tasks/summaries/{feature-slug}-plan-{NN}.md`（沿用现有路径，不变）

```markdown
---
feature: <feature-slug>
plan: {NN}
wave: {N}
completed: YYYY-MM-DD HH:MM
duration: {X}min
tasks_completed: {N}/{N}
---

# Plan {NN}: {name} — Summary

## 完成的 Tasks

| Task | Name | Commit | Files Modified |
|------|------|--------|---------------|
| 1 | {name} | {hash} | {files} |

## Deviations
- [R1-Bug] {description} — Task {N}, commit {hash}
或：None

## Known Stubs
- {file}:{line} — {description}
或：None

## Key Decisions Made During Execution
- {decision description}
或：None
```

SUMMARY 用途：
- `$zch-verify` 读取 SUMMARY 了解执行历史
- `$zch-resume` 读取 SUMMARY 了解已完成的工作
- `$zch-next` 读取 SUMMARY 判断执行进度

</plan_summary>

<state_updates>

执行过程中：

### `.zch/<slug>/state.md`（feature 级，每次写）

```markdown
---
feature: <slug>
phase: exec-running
current_wave: 2
current_plan: 03
last_heartbeat: 2026-05-09T10:30:00Z
---

# Execution Log

## Plan 01 — done @ 2026-05-09T10:00:00Z
- Commits: abc1234
- Tasks: 2/2
- Deviations: 无
- Duration: 6min

## Plan 02 — done @ 2026-05-09T10:08:00Z
- Commits: def5678, ghi9012
- Tasks: 3/3
- Deviations: [R1] Task 1 修复类型错误
- Duration: 8min

## Plan 03 — running @ 2026-05-09T10:09:00Z
...

# Checkpoint
（无 checkpoint 时省略此段）
```

### `/docs/STATE.md`（全局 dashboard）

仍由 `bun scripts/zch-tools.ts state set` 维护当前进行中的 feature。多 feature 并行场景下，每个 session 只更新自己 feature 对应的字段。

```markdown
## 当前位置
- Feature: `<feature-slug>`（多 feature 并行时显示当前 session 的）
- Phase: exec
- Wave: {N}/{total}
- Plan: {N}/{total}

## 已完成
（详细执行记录在 .zch/<slug>/state.md）
```

</state_updates>

<legacy_flow>

## Legacy 格式兼容（tasks/tasks-<slug>.md）

如 detector 命中 legacy：

1. 不抢 `.zch/<slug>/lock`（旧格式不支持多 session）
2. 一次性读完整 `tasks-<slug>.md`
3. 解析 plans（同旧逻辑）
4. spawn subagent prompt 中**内联 plan 内容**（旧格式的 plan 不是独立文件）
5. 每个 plan 完成后写 `tasks/summaries/<slug>-plan-NN.md`（路径同新格式）
6. 状态更新写到 `/docs/STATE.md`（不写 .zch/）

旧格式不支持：增量 plan、多 session 互斥、按需加载、verify fix plan。建议旧 feature 保留旧流程；新 feature 全部使用新格式。

</legacy_flow>

<context>
用户输入: 当前用户请求参数
</context>

