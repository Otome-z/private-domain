---
name: zch-pause
description: "暂停工作，保存完整上下文到 .continue-here.md，支持跨 session 恢复。 Use when the user invokes $zch-pause, legacy /zch:pause, or asks Codex to run this ZCH workflow step."
---

# ZCH Pause

## Codex Usage Notes

- This skill replaces the legacy ZCH slash command `/zch:pause`; invoke it as `$zch-pause`.
- Treat the text after the skill name in the user's request as the command arguments. The legacy `$ARGUMENTS` placeholder means those arguments.
- When this workflow mentions another `/zch:*` command, route to the matching `$zch-*` Codex skill.
- Prefer project guidance from `AGENTS.md`. If a target repo still only has `CLAUDE.md`, read it as legacy guidance and follow it when it does not conflict with Codex/developer instructions.
- Use Codex-native tools: `rg`/file reads for discovery, `apply_patch` or repo-native editing for changes, shell commands for verification, and subagents only when available and useful.
- Shared templates and scoring guides live in `.agents/skills/.zch/workflow-references/references/`. Read the named file there whenever this skill asks for `./references/<file>`.
- Legacy argument hint: `""`.

## Workflow

<objective>
保存当前工作状态到 `.continue-here.md`，使下次 session 可以无缝恢复。
</objective>

<process>

## Step 1：收集状态

1. 读取 `/docs/STATE.md`
2. 检查当前 feature 进度（PRD/UX/TECH/TASKS/EXEC/VERIFY）
3. 检查 git 状态（未提交的变更）
4. 检查正在进行的 plan（如果在 exec 中途）

## Step 2：生成断点文件

创建 `.continue-here.md`：

```markdown
# Continue Here

> 创建时间: YYYY-MM-DD HH:MM
> 创建方式: $zch-pause

## 当前位置

- **Feature:** `<feature-slug>`
- **阶段:** <PRD / UX / TECH / TASKS / EXEC / VERIFY>
- **具体位置:** <例如 "exec Wave 2, Plan 03 Task 2/3">

## 已完成

- [x] PRD: `/docs/references/<slug>/prd.md` (评分: 96)
- [x] UX: `/docs/references/<slug>/ux.md` (评分: 88)
- [x] TECH: `/docs/references/<slug>/tech.md` (评分: 85)
- [x] TASKS: `tasks/<slug>/index.md` (4 plans, 3 waves)
- [x] EXEC Wave 1: Plan 01 ✅, Plan 02 ✅
- [ ] EXEC Wave 2: Plan 03 (Task 2/3 进行中)

## 未完成

- Plan 03 Task 2: 前端页面组件（进行中）
- Plan 03 Task 3: 集成验证
- Plan 04: 测试
- 验证: 未开始

## 关键决策（本次 session）

- 选择了 DataTable 组件展示列表（UX 澄清 Q2 选 A）
- 数据库复用 materials 表，添加 specs JSON 字段（TECH 澄清 Q1 选 C）

## 阻塞/风险

- (列出任何已知阻塞)

## 恢复指令

运行 `$zch-resume` 自动恢复，或手动：
1. 读取本文件了解上下文
2. 运行 `$zch-exec <slug> --wave 2` 继续执行
```

## Step 3：保存断点（不 commit）

`.continue-here.md` 已在 `.gitignore` 中，不纳入版本控制。

只提交必要的 STATE.md 变更：
```bash
git add docs/STATE.md
git commit -m "wip: pause work on <feature-slug>"
```

## Step 4：确认

```markdown
✅ 工作已暂停

- 断点文件: `.continue-here.md`（本地文件，未提交到 git）
- 已提交: STATE.md 更新

下次恢复: 运行 `$zch-resume`
```

</process>

<context>
当前用户请求参数
</context>

