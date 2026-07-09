---
name: zch-verify
description: "验证已执行的代码是否真正达成目标。Goal-backward 检查，不信任 commit message。 Use when the user invokes $zch-verify, legacy /zch:verify, or asks Codex to run this ZCH workflow step."
---

# ZCH Verify

## Codex Usage Notes

- This skill replaces the legacy ZCH slash command `/zch:verify`; invoke it as `$zch-verify`.
- Treat the text after the skill name in the user's request as the command arguments. The legacy `$ARGUMENTS` placeholder means those arguments.
- When this workflow mentions another `/zch:*` command, route to the matching `$zch-*` Codex skill.
- Prefer project guidance from `AGENTS.md`. If a target repo still only has `CLAUDE.md`, read it as legacy guidance and follow it when it does not conflict with Codex/developer instructions.
- Use Codex-native tools: `rg`/file reads for discovery, `apply_patch` or repo-native editing for changes, shell commands for verification, and subagents only when available and useful.
- Shared templates and scoring guides live in `.agents/skills/.zch/workflow-references/references/`. Read the named file there whenever this skill asks for `./references/<file>`.
- Legacy argument hint: `"<feature-slug>"`.

## Workflow

<objective>
验证 `$zch-exec` 执行的代码是否真正达成了 PRD/TECH 定义的目标。

**核心原则：** Task 完成 ≠ 目标达成。一个 task 标记完成只代表 commit 了代码，不代表功能真正工作。

**Goal-backward 方法：**
1. 从目标出发：什么必须为 TRUE？
2. 什么必须 EXIST 才能让这些 TRUE 成立？
3. 它们之间的 WIRING 是否正确？

**不信任 SUMMARY / commit message** — 只信任实际代码。
</objective>

<process>

## Step 1：加载上下文

1. 读取 PRD（`/docs/references/<feature-slug>/prd.md`）提取：
   - 主目标 + 成功指标
   - FR 列表 + 验收标准（Given/When/Then）
2. 读取 TECH（`/docs/references/<feature-slug>/tech.md`）提取：
   - `tech_summary` 中的 APIs、entities、test_commands
3. 读取 UX（如适用）提取：
   - 页面状态、交互规则
4. 读取 Tasks 入口（按格式探测）：
   - 新格式（优先）：`tasks/<feature-slug>/index.md` 拿到 plans 表，按需 Read 每个 `tasks/<feature-slug>/plan-NN.md` 拿 `<done>` 标准
   - Legacy：`tasks/tasks-<feature-slug>.md`（旧 feature）一次性读取所有 plan 的 `<done>` 标准

## Step 2：构建验证清单

从 FR/TECH 推导出 must-be-true 列表：

```markdown
### Must Be True（从目标推导）

| ID | 断言 | 来源 | 验证方式 |
|----|------|------|---------|
| V-1 | 列表接口返回分页数据 | FR-1, TECH-API-1 | 代码检查 + 测试 |
| V-2 | 无数据时返回空数组 | FR-1 验收标准 | 代码检查 |
| V-3 | Schema 定义导出且被路由使用 | TECH-MODEL-1 | grep 检查 |
| V-4 | 前端页面正确调用 API | UX-INT-1 | 代码检查 |
```

## Step 3：三层验证

对每个 must-be-true 项：

### Level 1：存在性（EXISTS）
```bash
# 文件是否存在（路径从 TECH tech_summary.touched_paths 和 task <files> 推导）
[ -f "path/to/expected/file" ] && echo "FOUND" || echo "MISSING"

# 关键函数/类型是否存在
grep -r "expectedFunction" src/
```

### Level 2：实质性（SUBSTANTIVE）
- 不是空文件 / placeholder / TODO
- 包含实际业务逻辑
- 扫描 stub 模式：`= []`、`= {}`、`= null`、`TODO`、`FIXME`、`placeholder`、`coming soon`

```bash
# 检查 stub（在 TECH touched_paths 范围内扫描）
grep -rn "TODO\|FIXME\|placeholder\|coming soon\|not implemented" <touched_paths>
```

### Level 3：连通性（WIRED）
- 后端：路由是否注册到 server entry point
- 前端：是否调用了对应 API
- 共享层：类型是否导出并被消费
- 根据 TECH 的 `tech_summary.apis` 和 `key_links` 推导需要检查的连接点

```bash
# 路由注册检查（根据项目 entry point 调整）
grep -r "<route-pattern>" <server-entry>

# 前端调用检查
grep -r "<api-path>" <frontend-dir>
```

## Step 4：运行自动验证

从 TECH 的 `tech_summary.test_commands` 获取验证命令：

```bash
# 执行 TECH 中定义的验证命令
# 通常包含：typecheck + lint + test
<test_commands from tech_summary>
```

如果 TECH 没有 test_commands，参考 AGENTS.md 或 package.json 中的脚本。

## Step 5：输出验证报告

```markdown
## 验证报告: <feature-slug>

**验证时间:** YYYY-MM-DD HH:MM
**对应 PRD:** `/docs/references/<feature-slug>/prd.md`

### 验证结果

| ID | 断言 | EXISTS | SUBSTANTIVE | WIRED | 状态 |
|----|------|--------|-------------|-------|------|
| V-1 | 列表接口返回分页 | ✅ | ✅ | ✅ | PASS |
| V-2 | 空数据返回空数组 | ✅ | ✅ | - | PASS |
| V-3 | Schema 导出 | ✅ | ✅ | ❌ 未被路由引用 | FAIL |
| V-4 | 前端调用 API | ❌ | - | - | FAIL |

### CONTEXT.md 合规检查（如存在）
- Locked decision D-01: ✅ 已实现 / ❌ 未实现
- Deferred idea X: ✅ 未包含 / ❌ 被错误实现

### 自动验证

| 检查 | 结果 |
|------|------|
| 类型检查 | ✅ 通过 |
| 测试 | ⚠️ 无测试 |
| Lint | ✅ 通过 |

### Stubs 检测
- `src/services/item.service.ts:15` — TODO: 添加搜索逻辑

### 总结
- **PASS:** X/Y 项
- **FAIL:** Z 项
- **状态:** ✅ 验证通过 / ❌ 有未达标项

### 未达标项修复计划
（仅当有 FAIL 时生成）

<task type="auto" ref="V-3">
  <name>修复 Schema 未被路由引用</name>
  <files>
    src/routes/items.ts (修改)
  </files>
  <action>
    在路由中 import 并使用 schema 做参数校验。
    参考 AGENTS.md 中的项目模式。
  </action>
  <verify>npm run typecheck && grep "schema" src/routes/items.ts</verify>
  <done>Schema 被路由引用且类型检查通过</done>
</task>
```

## Step 6：根据结果路由

- **全部 PASS** → 更新 STATE.md 为 `verified`，提示用户功能完成
- **有 FAIL** → 生成修复 plan：
  - 新格式：写入 `tasks/<feature-slug>/plan-fix-NN.md`（NN = 现有最大 + 1），并在 `tasks/<feature-slug>/index.md` 的 Plans 表追加一行（status=pending），提示运行 `$zch-exec <slug> --plan fix`
  - Legacy：追加到 `tasks/tasks-<feature-slug>.md` 末尾，提示运行 `$zch-exec <slug> --plan fix`
- **有 Stubs** → 列出 stub 位置，让用户决定是否修复

## Step 7：更新 STATE.md

通过 CLI 工具记录验证结果：
```bash
bun scripts/zch-tools.ts verify record --slug <slug> --pass {pass} --fail {fail} --total {total}
```

同时更新 STATE.md markdown body：
```markdown
## 当前位置
- Feature: `<feature-slug>`
- Phase: verified ✅ / verify-failed ❌
- 验证通过率: X/Y
- 未达标项: Z
```

可选：扫描 stub（辅助 Level 2 验证）：
```bash
bun scripts/zch-tools.ts verify stubs --paths <touched_paths>
```

</process>

<context>
用户输入: 当前用户请求参数
</context>

