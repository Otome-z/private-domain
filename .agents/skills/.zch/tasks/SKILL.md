---
name: zch-tasks
description: "从已批准的 TECH 生成精简的 XML 任务计划。每 plan 单文件，index.md 集中编排。 Use when the user invokes $zch-tasks, legacy /zch:tasks, or asks Codex to run this ZCH workflow step."
---

# ZCH Tasks

## Codex Usage Notes

- This skill replaces the legacy ZCH slash command `/zch:tasks`; invoke it as `$zch-tasks`.
- Treat the text after the skill name in the user's request as the command arguments. The legacy `$ARGUMENTS` placeholder means those arguments.
- When this workflow mentions another `/zch:*` command, route to the matching `$zch-*` Codex skill.
- Prefer project guidance from `AGENTS.md`. If a target repo still only has `CLAUDE.md`, read it as legacy guidance and follow it when it does not conflict with Codex/developer instructions.
- Use Codex-native tools: `rg`/file reads for discovery, `apply_patch` or repo-native editing for changes, shell commands for verification, and subagents only when available and useful.
- Shared templates and scoring guides live in `.agents/skills/.zch/workflow-references/references/`. Read the named file there whenever this skill asks for `./references/<file>`.
- Legacy argument hint: `"<feature-slug> [--add-plan]"`.

## Workflow

<objective>
生成 Codex 可直接执行的任务计划（Plan）。Plan 就是 prompt——executor 拿到后无需解读即可执行。

- ✅ 拆解任务、构建依赖图、分配 wave、定义验证命令
- ❌ 不写函数实现、不执行代码、不做运行时决策
</objective>

<rules>

## 系统契约

1. **TECH 是唯一真相** — 任务基于 TECH，不再读 PRD/UX
2. **CONTEXT.md 是决策锁** — 如果存在 `/docs/references/<feature-slug>/context.md`，必须遵守其中的 locked decisions，不得违背
3. **两阶段输出** — 先 Plan 大纲（写 index.md），用户 `Go` 后再展开各 plan-NN.md
4. **精简优先** — 每个 task 只有 5+1 个字段（files/action/test_cases/verify/done + ref）
5. **Context 预算** — 每个 plan 2-3 tasks，单 plan 文件 ≤150 行
6. **可追溯** — 每个 task 引用 TECH/FR ID

## Context 预算

| 复杂度 | Tasks/Plan | Context | 示例 |
|--------|-----------|---------|------|
| 简单（CRUD, 配置） | 2-3 | ~20-30% | 添加字段 |
| 中等（业务逻辑） | 2-3 | ~30-40% | 列表+搜索 |
| 复杂（认证, 支付） | 1-2 | ~40-50% | 权限系统 |

### 必须拆分的信号
- 超过 3 个 task
- 跨子系统（DB + API + UI 应拆成独立 plan）
- 单 task 修改 > 5 个文件
- action 超过 1 段
- 单 plan 文件超过 150 行

## Wave 依赖编排

```
depends_on: []      → Wave 1
depends_on: [01]    → Wave 2
depends_on: [01,02] → Wave 2 (max(deps.wave) + 1)
```

垂直切片优先（按功能而非按层拆 plan）。同 wave 内并行 plan 不修改相同文件。

## Parallel 字段（重要）

每个 plan 的 frontmatter 必须声明 `parallel: yes | no`：

- `parallel: yes` — 与同 wave 其他 plan 完全不重叠文件，executor 可 worktree 并行
- `parallel: no` — 修改了共享文件（schema.zmodel、index.ts、navigation.ts、AGENTS.md 等）或依赖同 wave 其他 plan 新建的文件，executor 必须顺序执行

**判定规则：**
- 同 wave 任意两 plan 的 `<files>` 出现以下任一情况 → 至少一方标 `parallel: no`：
  - 修改同一文件
  - 一方新建的文件被另一方读取或引用
  - 修改"汇总型"文件（路由注册、配置中心、导航、Prisma schema）

## 偏差规则

| 规则 | 触发 | 动作 |
|------|------|------|
| R1 自动修 bug | 代码不工作 | 直接修，记录 |
| R2 补关键缺失 | 缺校验/错误处理 | 直接补，记录 |
| R3 修阻塞 | 缺依赖/配置错 | 直接修，记录 |
| R4 架构变更 | 需新表/换框架 | **停下来问用户** |

单 task 自动修复上限 3 次。

</rules>

<process>

## 前置检查

1. 读取 `/docs/references/<feature-slug>/tech.md`
2. 确认 TECH 评分 ≥ 80
3. 不满足 → 引导 `$zch-tech`
4. 读取 `/docs/references/<feature-slug>/context.md`（如果存在）— 提取 locked decisions / deferred ideas
5. 多模块时一次只生成一个 feature-slug 的任务

## --add-plan 模式（增量加 plan）

当用户传 `--add-plan` 时：

1. 读取现有 `tasks/<slug>/index.md`，找到当前最大 plan 编号（如 03）
2. 询问新 plan 的目标、tasks、wave、依赖
3. 直接进入"阶段 2"为新 plan 生成 `plan-NN.md`（NN = 现有最大 + 1）
4. 在 index.md 的 Plans 表追加一行
5. 跳过自检全量重做，仅校验新增 plan 的 D2/D5

## 阶段 1：Plan 大纲（写到 index.md，等 Go）

向用户展示大纲后等待 `Go`。同时写入 `tasks/<slug>/index.md`：

```markdown
---
feature: <feature-slug>
phase: tasks-ready
plans_total: 3
waves_total: 2
created_at: {YYYY-MM-DD}
---

# Tasks: <feature-slug>

## Plans

| Plan | Name | Wave | Deps | Parallel | Status | Commits |
|------|------|------|------|----------|--------|---------|
| 01 | 共享层 | 1 | - | yes | pending | - |
| 02 | 后端 API | 1 | - | yes | pending | - |
| 03 | 前端页面 | 2 | 01,02 | no | pending | - |

## Wave 编排

- **Wave 1**: Plan 01, 02（worktree 并行）
- **Wave 2**: Plan 03（顺序）

## 可追溯性

| Plan | TECH | FR |
|------|------|-----|
| 01 | TECH-MODEL-1 | FR-1, FR-2 |
| 02 | TECH-API-1, TECH-API-2 | FR-1, FR-3 |
| 03 | TECH-UI-1 | FR-2, FR-3 |

## 文件
- [plan-01.md](./plan-01.md) — 共享层
- [plan-02.md](./plan-02.md) — 后端 API
- [plan-03.md](./plan-03.md) — 前端页面

---
确认大纲后回复 `Go` 展开各 plan-NN.md。
```

## 阶段 2：展开各 plan-NN.md

用户 `Go` 后，**逐个**写 `tasks/<slug>/plan-NN.md`（每个 plan 一个独立文件）。

**单 plan 文件硬上限：150 行。** 超过则回到大纲拆分。

## 阶段 3：Plan 自检（内部，不向用户展示中间过程）

展开完成后，**必须**对所有 plan 进行 5 维自检。不通过则自动修订，最多 2 轮。

### 自检维度

**D1 需求覆盖**：TECH 中每个 TECH-API / TECH-MODEL / FR 至少被一个 task 的 `ref` 引用。
- 漏覆盖 → blocker，补充 task

**D2 Task 完整性**：每个 task 都有 files + action + test_cases + verify + done，且每个 task 至少 2 个正向+反向 case。
- 缺字段或 action 模糊 → 补全

**D3 依赖正确性**：depends_on 引用的 plan 存在，无循环依赖，wave 编号与依赖一致。
- 循环或引用不存在 → 修复依赖图

**D4 Scope 合理性**：每个 plan ≤ 3 tasks，单 task ≤ 5 files，**单 plan 文件 ≤ 150 行**。超过则拆分。

**D5 Parallel 字段**：检查同 wave 内每对 plan 的 `<files>` 重叠情况，自动校正 `parallel` 字段。
- 重叠或依赖新建 → 至少一方设 `parallel: no`

### 自检输出（内部）

```
D1 需求覆盖: ✅ 12/12 FR covered
D2 Task 完整性: ✅ 全部完整
D3 依赖正确性: ✅ 无循环
D4 Scope: ⚠️ Plan 02 有 4 tasks → 已拆分为 Plan 02 (tasks 1-2) + Plan 02b (tasks 3-4)
D5 Parallel: ⚠️ Plan 02 + Plan 03 同改 src/index.ts → Plan 03 已设 parallel: no
```

自检全部通过后，才输出最终 plan 文件。如果修订了，重新输出修订后的大纲供用户确认。

---

## Task XML 格式

每个 task 只有 **5+1 个字段**，详见 `.agents/skills/.zch/workflow-references/references/task-xml-format.md`。

```xml
<task type="auto" ref="TECH-API-1, FR-1">
  <name>实现列表查询接口</name>
  <files>
    src/routes/items.ts (新建)
    src/services/item.service.ts (新建)
  </files>
  <action>
    创建 GET /api/items 端点：
    1. 定义请求参数 schema（page, pageSize, search）
    2. 实现 service 层查询逻辑，支持分页和搜索
    3. 注册路由并挂载中间件

    约束：分页默认 page=1, pageSize=20, 最大 100。
    参考 AGENTS.md 中的项目规范和现有代码模式。
  </action>
  <test_cases>
    <case type="positive">page=1, pageSize=20 → 返回分页数据，total 正确</case>
    <case type="positive">search="keyword" → 返回匹配项，不匹配返回空数组</case>
    <case type="negative">pageSize=999 → 被截断为 100，不报错</case>
    <case type="negative">page=-1 → 返回 ValidationError，DB 无查询</case>
  </test_cases>
  <verify>npm test -- --filter="items" && npm run typecheck</verify>
  <done>
    - 有效请求返回分页数据
    - 无数据返回空数组
    - 类型检查通过
    - 所有 test_cases 通过
  </done>
</task>
```

Task 类型：`auto`（默认）/ `checkpoint`（需用户确认）/ `tdd="true"`（RED→GREEN→REFACTOR）

## plan-NN.md 文件结构

```markdown
---
plan: 01
name: 共享层
wave: 1
depends_on: []
parallel: yes
ref: TECH-MODEL-1 | FR-1, FR-2
context_budget: ~20%
---

## 目标
一句话说明。

## Context
> 从 TECH 提取的关键约束（精简，3-5 行）

<files_to_read>
./AGENTS.md
/docs/references/<slug>/context.md
/docs/references/<slug>/tech.md
</files_to_read>

<task>...</task>
<task>...</task>
```

### `<files_to_read>` 生成规则

参考 `.agents/skills/.zch/workflow-references/references/context-manifests.md`：

1. **所有 plan** → `./AGENTS.md`
2. **有 context.md** → 加入（包含 Locked Decisions）
3. **task `<files>` 涉及 `apps/api/`** → 加 `tech.md`
4. **task `<files>` 涉及 `apps/web/`** → 加 `ux.md` + `tech.md`
5. **task `<files>` 涉及 `packages/`** → 加 `tech.md`
6. **context_budget** 根据 Context Budget 指南标注

## 输出路径

| 类型 | 路径 |
|------|------|
| 任务大纲 | `tasks/<slug>/index.md` |
| 单个 plan | `tasks/<slug>/plan-NN.md` |
| Verify 修复 plan | `tasks/<slug>/plan-fix-NN.md`（由 `$zch-verify` 产出） |
| Plan summary | `tasks/summaries/<slug>-plan-NN.md`（由 `$zch-exec` 产出） |
| PRD 索引 | `/docs/PRD.md`（更新该 feature 的 TASKS 状态列） |

## Legacy 兼容

- 旧格式 `tasks/tasks-<slug>.md` 不再产出，但 `$zch-exec` 仍能识别并执行
- 已有的旧文件保持只读，不强制迁移
- 如需迁移：手工拆分或后续提供 `bun scripts/zch-tools.ts tasks migrate --slug <slug>`

## 完成后交接

```markdown
---
## 交付信息

- **Feature**: `<feature-slug>`
- **Plans**: X 个 | **Waves**: X 个
- **入口**: `tasks/<slug>/index.md`

### 执行建议
- **顺序执行**: `$zch-exec <slug>`
- **指定 wave**: `$zch-exec <slug> --wave N`
- **指定 plan**: `$zch-exec <slug> --plan N`
- **多 feature 并行**: 不同 feature 在多 Codex session 中独立 `$zch-exec`，靠 `.zch/<slug>/lock` 互斥

### Parallel 编排
- Wave 1: Plan 01 (parallel: yes), Plan 02 (parallel: yes) — worktree 并行
- Wave 2: Plan 03 (parallel: no) — 顺序

---
```

完成后更新状态：

```bash
bun scripts/zch-tools.ts state advance --phase tasks-ready
bun scripts/zch-tools.ts state set --field plans_total --value {plan_count}
bun scripts/zch-tools.ts state set --field waves_total --value {wave_count}
```

同时更新 STATE.md markdown body 的"当前位置"部分，记录新结构入口路径 `tasks/<slug>/index.md`。

</process>

<context>
用户输入: 当前用户请求参数
</context>

