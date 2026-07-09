---
name: zch-quick
description: "小任务快速通道。跳过 PRD/UX 流程，直接 plan + exec，仍有 atomic commit。 Use when the user invokes $zch-quick, legacy /zch:quick, or asks Codex to run this ZCH workflow step."
---

# ZCH Quick

## Codex Usage Notes

- This skill replaces the legacy ZCH slash command `/zch:quick`; invoke it as `$zch-quick`.
- Treat the text after the skill name in the user's request as the command arguments. The legacy `$ARGUMENTS` placeholder means those arguments.
- When this workflow mentions another `/zch:*` command, route to the matching `$zch-*` Codex skill.
- Prefer project guidance from `AGENTS.md`. If a target repo still only has `CLAUDE.md`, read it as legacy guidance and follow it when it does not conflict with Codex/developer instructions.
- Use Codex-native tools: `rg`/file reads for discovery, `apply_patch` or repo-native editing for changes, shell commands for verification, and subagents only when available and useful.
- Shared templates and scoring guides live in `.agents/skills/.zch/workflow-references/references/`. Read the named file there whenever this skill asks for `./references/<file>`.
- Legacy argument hint: `"<任务描述> [--verify] [--research] [--discuss] [--full]"`.

## Workflow

<objective>
快速执行小任务，跳过完整的 PRD→UX→TECH→TASKS 流程，但仍保留：
- 结构化 plan（XML task 格式）
- Atomic commit
- STATE.md 追踪
- 偏差规则

**适用场景：** Bug 修复、小功能、配置变更、重构——你明确知道要做什么。
**不适用：** 新功能模块、架构变更、涉及多模块的改动 → 用 `$zch-prd` 走完整流程。

**Composable Flags（可组合）：**
- `--verify` — 执行后自动运行验证（类型检查 + 测试）
- `--research` — Plan 前做聚焦调研（搜索代码库 + 可选 WebSearch）
- `--discuss` — Plan 前识别灰色地带并向用户提问（2-4 个 A/B/C/D 问题）
- `--full` — 启用 plan checker（最多 2 轮自检）+ 执行后验证（等于 `--verify`）

Flags 可组合使用：`$zch-quick "添加导出功能" --discuss --research --full`
</objective>

<process>

## Step 0：解析 Flags

从 `当前用户请求参数` 中提取 flags：
- `--verify` → `do_verify = true`
- `--research` → `do_research = true`
- `--discuss` → `do_discuss = true`
- `--full` → `do_verify = true, do_plan_check = true`

剩余文本为任务描述。

## Step 1：理解任务

读取用户描述，如果不够清晰，问 1-2 个 A/B/C/D 澄清问题。

## Step 1.5：可选 — Discuss（`--discuss`）

如果 `do_discuss`：
1. 从任务描述中识别 1-3 个灰色地带（注意：最多 3 个，quick 追求快速）
2. 向用户提问（A/B/C/D 格式）
3. 记录选择为 context 约束（内存中保持，不写 context.md）
4. Plan 生成时遵守这些决策

## Step 1.6：可选 — Research（`--research`）

如果 `do_research`：
1. 用 Grep/Glob 搜索代码库中类似功能的实现模式
2. 如果 WebSearch 可用，搜索 1-2 个相关最佳实践
3. 产出简短研究摘要（200-500 字），作为 plan 生成的输入
4. 不写文件——研究结果直接影响 plan 质量

## Step 2：快速 Plan

直接生成 1 个 plan（1-3 tasks），不需要两阶段确认：

```markdown
## Quick Plan

**任务:** <一句话描述>
**预估:** ~{X}% context

<task type="auto" ref="N/A">
  <name>...</name>
  <files>...</files>
  <action>...</action>
  <verify>...</verify>
  <done>...</done>
</task>
```

输出 plan 后等用户确认 `Go`（或用户说"直接执行"则跳过确认）。

## Step 2.5：可选 — Plan Check（`--full`）

如果 `do_plan_check`：
1. 对 plan 进行自检（简化版 D1-D4）：
   - 每个 task 有 files + action + verify + done
   - action 足够具体（不是"实现XX"）
   - 文件数合理（≤5 files/task）
   - verify 命令可执行
2. 如不通过，自动修订（最多 2 轮）
3. 修订后重新展示给用户

## Step 3：执行

按 `$zch-exec` 的 executor 协议执行：
- 读取 `./AGENTS.md` 了解项目规范
- 逐 task 执行 → verify → atomic commit
- 应用偏差规则（R1-R4）

## Step 4：完成

```markdown
## Quick Task 完成

**任务:** <描述>
**Commits:**
- {hash}: {message}

**偏差:** 无 / [R1] ...
```

如果 `do_verify`（`--verify` 或 `--full`）：
```bash
# 参考 AGENTS.md 中的验证命令
npm run typecheck && npm run lint
# 如果有相关测试
npm test -- --filter="<相关模块>"
```

如果验证失败，输出失败原因并建议修复方式（不自动修复——这是 quick 不是 exec）。

## Step 5：更新 STATE.md

通过 CLI 工具记录：
```bash
bun scripts/zch-tools.ts state set --field last_quick_task --value "<日期>: <描述>"
```

同时手动追加到 STATE.md 的 Quick Tasks 表格：

```markdown
## Quick Tasks

| 日期 | 描述 | Commits | 状态 |
|------|------|---------|------|
| 2026-03-23 | 修复搜索 bug | abc1234 | ✅ |
```

</process>

<context>
用户输入: 当前用户请求参数
</context>

