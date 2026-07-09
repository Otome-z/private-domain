---
name: zch-resume
description: "恢复之前暂停的工作，自动加载上下文并路由到正确位置。 Use when the user invokes $zch-resume, legacy /zch:resume, or asks Codex to run this ZCH workflow step."
---

# ZCH Resume

## Codex Usage Notes

- This skill replaces the legacy ZCH slash command `/zch:resume`; invoke it as `$zch-resume`.
- Treat the text after the skill name in the user's request as the command arguments. The legacy `$ARGUMENTS` placeholder means those arguments.
- When this workflow mentions another `/zch:*` command, route to the matching `$zch-*` Codex skill.
- Prefer project guidance from `AGENTS.md`. If a target repo still only has `CLAUDE.md`, read it as legacy guidance and follow it when it does not conflict with Codex/developer instructions.
- Use Codex-native tools: `rg`/file reads for discovery, `apply_patch` or repo-native editing for changes, shell commands for verification, and subagents only when available and useful.
- Shared templates and scoring guides live in `.agents/skills/.zch/workflow-references/references/`. Read the named file there whenever this skill asks for `./references/<file>`.
- Legacy argument hint: `""`.

## Workflow

<objective>
从 `.continue-here.md` 恢复工作上下文，自动路由到中断的位置继续。
</objective>

<process>

## Step 1：检测断点

```bash
# 检查断点文件
ls .continue-here.md 2>/dev/null
```

### 有断点文件
1. 读取 `.continue-here.md`
2. 提取：feature-slug、当前阶段、具体位置、已完成/未完成清单、关键决策

### 无断点文件
1. 读取 `/docs/STATE.md`（如果存在）
2. 如果也不存在 → 提示"没有找到暂停的工作，运行 `$zch-next` 查看状态"

## Step 2：验证状态一致性

```bash
# 确认 git 状态
git log --oneline -5
git status --short
```

检查：
- 断点文件提到的 commits 是否存在
- 是否有未提交的变更（可能是 pause 后手动改了代码）

## Step 3：呈现恢复上下文

```markdown
## 恢复工作

**Feature:** `<feature-slug>`
**暂停于:** YYYY-MM-DD HH:MM
**暂停位置:** <阶段 + 具体位置>

### 进度回顾
- ✅ PRD (96分) → ✅ UX (88分) → ✅ TECH (85分) → ✅ TASKS → ⏳ EXEC (Wave 2)

### 未完成的工作
1. Plan 03 Task 2: 前端页面组件
2. Plan 03 Task 3: 集成验证
3. Plan 04: 测试
4. 验证

### 本次 session 关键决策
- DataTable 组件展示列表
- 复用 materials 表 + specs JSON 字段

### 建议下一步
→ `$zch-exec <slug> --wave 2`
```

## Step 4：路由

根据暂停位置，自动建议（或直接执行）下一步命令：

| 暂停阶段 | 恢复命令 |
|---------|---------|
| PRD 澄清中 | `$zch-prd <需求描述>`（重新开始澄清） |
| UX 生成中 | `$zch-ux <slug>` |
| TECH 生成中 | `$zch-tech <slug>` |
| TASKS 生成中 | `$zch-tasks <slug>` |
| EXEC 中途 | `$zch-exec <slug> --wave N` |
| VERIFY 中途 | `$zch-verify <slug>` |

## Step 5：清理

恢复成功后，删除本地断点文件（不在 git 中）：
```bash
rm -f .continue-here.md
```

</process>

<context>
当前用户请求参数
</context>

