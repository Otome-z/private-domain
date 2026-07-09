---
name: zch-backlog
description: "想法停车场。记录、查看、提升待办想法。 Use when the user invokes $zch-backlog, legacy /zch:backlog, or asks Codex to run this ZCH workflow step."
---

# ZCH Backlog

## Codex Usage Notes

- This skill replaces the legacy ZCH slash command `/zch:backlog`; invoke it as `$zch-backlog`.
- Treat the text after the skill name in the user's request as the command arguments. The legacy `$ARGUMENTS` placeholder means those arguments.
- When this workflow mentions another `/zch:*` command, route to the matching `$zch-*` Codex skill.
- Prefer project guidance from `AGENTS.md`. If a target repo still only has `CLAUDE.md`, read it as legacy guidance and follow it when it does not conflict with Codex/developer instructions.
- Use Codex-native tools: `rg`/file reads for discovery, `apply_patch` or repo-native editing for changes, shell commands for verification, and subagents only when available and useful.
- Shared templates and scoring guides live in `.agents/skills/.zch/workflow-references/references/`. Read the named file there whenever this skill asks for `./references/<file>`.
- Legacy argument hint: `"add <想法> | list | promote <BL-ID>"`.

## Workflow

<objective>
管理想法和未来工作的停车场。防止好想法在 session 之间丢失，同时不让它们干扰当前工作流。

**存储：** `/docs/BACKLOG.md`
**编号：** BL-001, BL-002, ...（递增）
</objective>

<rules>
1. backlog 条目不进入工作流——它们只是记录
2. promote 操作触发 `$zch-prd`，让想法走正式流程
3. 来源可以是：user（用户主动添加）、session（会话中发现的）、deferred（discuss 或 verify 推迟的）、verify（验证阶段发现的额外需求）
</rules>

<process>

## 解析参数

解析 `当前用户请求参数`，判断子命令：

### `add <想法>` — 添加想法

1. 读取 `/docs/BACKLOG.md`（不存在则创建）
2. 从 Ideas 表格中提取最大 BL-ID，+1 生成新 ID
3. 添加新行：

```markdown
| BL-{NNN} | {今天日期} | {想法描述} | user | medium |
```

4. 输出确认：`已添加 BL-{NNN}: {想法描述}`

### `list` — 查看列表（默认）

1. 读取 `/docs/BACKLOG.md`
2. 展示 Ideas 表格内容
3. 如果为空，提示：`Backlog 为空。使用 $zch-backlog add <想法> 添加。`

### `promote <BL-ID>` — 提升为 PRD

1. 读取 `/docs/BACKLOG.md`
2. 在 Ideas 表中找到对应 BL-ID
3. 将该行移动到 Promoted 表，记录提升日期
4. 输出想法描述，提示用户：
   > 已提升 BL-{ID}。现在运行 `$zch-prd {想法描述}` 开始需求流程。

## BACKLOG.md 初始模板

如果文件不存在，创建：

```markdown
# Backlog

> 想法停车场。使用 `$zch-backlog add` 添加，`$zch-backlog promote` 提升为正式需求。

## Ideas

| ID | 日期 | 描述 | 来源 | 优先级 |
|----|------|------|------|--------|

## Promoted

| ID | 提升日期 | Feature Slug | PRD 路径 |
|----|----------|-------------|----------|
```

</process>

