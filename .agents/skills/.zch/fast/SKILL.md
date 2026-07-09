---
name: zch-fast
description: "内联微任务快速执行。无 subagent、无 plan，直接在当前 context 中完成。 Use when the user invokes $zch-fast, legacy /zch:fast, or asks Codex to run this ZCH workflow step."
---

# ZCH Fast

## Codex Usage Notes

- This skill replaces the legacy ZCH slash command `/zch:fast`; invoke it as `$zch-fast`.
- Treat the text after the skill name in the user's request as the command arguments. The legacy `$ARGUMENTS` placeholder means those arguments.
- When this workflow mentions another `/zch:*` command, route to the matching `$zch-*` Codex skill.
- Prefer project guidance from `AGENTS.md`. If a target repo still only has `CLAUDE.md`, read it as legacy guidance and follow it when it does not conflict with Codex/developer instructions.
- Use Codex-native tools: `rg`/file reads for discovery, `apply_patch` or repo-native editing for changes, shell commands for verification, and subagents only when available and useful.
- Shared templates and scoring guides live in `.agents/skills/.zch/workflow-references/references/`. Read the named file there whenever this skill asks for `./references/<file>`.
- Legacy argument hint: `"<任务描述>"`.

## Workflow

<objective>
处理极小的任务（typo 修复、配置调整、单文件改动），不需要任何工作流开销。

**与 `$zch-quick` 的区别：**
- `$zch-fast` — 内联执行，无 plan 无 subagent，≤3 文件改动
- `$zch-quick` — 生成 plan（XML tasks），可选 subagent，有正式验证

**适用场景：** 改个 typo、调个配置、修个显而易见的 bug、加个小调整。
**不适用：** 需要理解业务逻辑、涉及 >3 个文件、需要新增依赖 → 用 `$zch-quick`。
</objective>

<rules>
1. 不生成 plan 文件、不 spawn subagent
2. 最多修改 3 个文件
3. 不新增依赖（bun add / npm install）
4. 不改数据库 schema
5. 不改架构或模块结构
6. 超出范围时立即提示转到 `$zch-quick`
</rules>

<process>

## Step 1: 范围检查

1. 解析 `当前用户请求参数` 获取任务描述
2. 判断任务是否符合 fast 范围：
   - 预期改动文件 ≤3
   - 无新依赖
   - 无 schema 变更
   - 可一句话描述目标
3. 如果不符合，输出：
   > 这个任务超出 `$zch-fast` 的范围（预期改动 >3 文件 / 涉及架构变更）。
   > 建议使用 `$zch-quick <描述>` 走正式的 plan + exec 流程。
   然后停止。

## Step 2: 定位 & 阅读

1. 用 Grep/Glob 找到相关文件
2. 读取需要修改的文件
3. 理解当前代码逻辑

## Step 3: 执行修改

1. 使用 Edit 工具进行修改
2. 确保修改符合 AGENTS.md 中的代码规范

## Step 4: 快速验证

根据修改范围选择性执行：
- TypeScript 文件 → 如果有快速 typecheck 命令则运行
- 有对应测试 → 运行相关测试
- 纯文本/配置 → 跳过验证

## Step 5: 提交

使用 conventional commit 格式：
```
fix|feat|chore|refactor(<scope>): <简要描述>
```

## Step 6: 记录

```bash
bun scripts/zch-tools.ts state set --field last_fast_task --value "<日期>: <描述>"
```

输出完成确认，包含 commit hash。

</process>

