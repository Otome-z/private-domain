---
name: zch-next
description: "自动检测当前进度，路由到下一步。不需要参数。 Use when the user invokes $zch-next, legacy /zch:next, or asks Codex to run this ZCH workflow step."
---

# ZCH Next

## Codex Usage Notes

- This skill replaces the legacy ZCH slash command `/zch:next`; invoke it as `$zch-next`.
- Treat the text after the skill name in the user's request as the command arguments. The legacy `$ARGUMENTS` placeholder means those arguments.
- When this workflow mentions another `/zch:*` command, route to the matching `$zch-*` Codex skill.
- Prefer project guidance from `AGENTS.md`. If a target repo still only has `CLAUDE.md`, read it as legacy guidance and follow it when it does not conflict with Codex/developer instructions.
- Use Codex-native tools: `rg`/file reads for discovery, `apply_patch` or repo-native editing for changes, shell commands for verification, and subagents only when available and useful.
- Shared templates and scoring guides live in `.agents/skills/.zch/workflow-references/references/`. Read the named file there whenever this skill asks for `./references/<file>`.
- Legacy argument hint: `""`.

## Workflow

<objective>
读取 STATE.md 和项目文件，自动判断当前处于工作流的哪个阶段，然后路由到正确的下一步命令。

用户不需要记住自己在哪一步——直接 `$zch-next` 就行。
</objective>

<process>

## Step 1：读取状态

优先使用 CLI 工具获取结构化状态：
```bash
bun scripts/zch-tools.ts phase detect
```

如果 CLI 工具不可用，读取 `/docs/STATE.md`（如果存在）。
如果不存在，扫描 `/docs/references/` 和 `/tasks/` 目录推断状态。

## Step 2：检测当前阶段并路由

按以下优先级判断：

### Route 0：未初始化
```
没有找到 STATE.md / PROJECT.md。
→ 运行 `$zch-init` 初始化项目
```

### Route A：已初始化但无 Feature
```
项目已初始化，但没有进行中的 Feature。
→ 运行 `$zch-prd` 开始新需求
```

### Route B：有 PRD，无 context.md（可选 discuss）
```
PRD 已批准，但未进行灰色地带讨论。
→ 建议运行 `$zch-discuss <feature-slug>`（可选，如需捕捉实现偏好）
→ 或直接跳到 UX/TECH
```

### Route B2：有 PRD，无 UX（且 PRD 含 UI FR）
```
PRD 已批准（或已 discuss），但 UX 规格未生成。
→ 运行 `$zch-ux <feature-slug>`
```

### Route C：有 PRD（无 UI 或 UX 已完成），无 TECH
```
UX 已完成（或无需 UX），TECH 未生成。
→ 运行 `$zch-tech <feature-slug>`
```

### Route D：有 TECH，无 TASKS
```
TECH 已批准，任务计划未生成。
→ 运行 `$zch-tasks <feature-slug>`
```

### Route E：有 TASKS，未执行完
```
任务计划已生成，尚未全部执行。
当前进度: Wave {X}/{Y}, Plan {N}/{M}
→ 运行 `$zch-exec <feature-slug>` [--wave N]
```

### Route F：执行完毕，未验证
```
所有 plan 已执行，但未验证。
→ 运行 `$zch-verify <feature-slug>`
```

### Route G：验证失败
```
验证发现 {N} 个未达标项，修复 plan 已生成。
→ 运行 `$zch-exec <feature-slug> --plan fix`
```

### Route H：验证通过
```
✅ Feature `<feature-slug>` 已完成！

所有文档:
- PRD: /docs/references/<slug>/prd.md
- UX: /docs/references/<slug>/ux.md
- TECH: /docs/references/<slug>/tech.md
- TASKS: tasks/<slug>/index.md（新格式） 或 tasks/tasks-<slug>.md（legacy）

可以开始下一个需求：`$zch-prd`
```

### Route I：已完成 ≥3 个 Feature，建议归档
```
从 STATE.md "已完成的 Features" 表格 + `docs/MILESTONES.md` 统计未归档的已验证 feature 数量。

已完成 {N} 个 features，建议归档为里程碑：

已完成: <feature-1>, <feature-2>, <feature-3>, ...

→ 运行 `$zch-milestone complete <version>` 归档并打 git tag
→ 或继续 `$zch-prd` 添加新需求

归档后工作目录会清理，已完成的 feature 文档移到 docs/archive/。
```

## Step 3：输出

```markdown
## 当前状态

**Feature:** `<feature-slug>`
**阶段:** <PRD / UX / TECH / TASKS / EXEC / VERIFY>
**进度:** <具体描述>

**下一步:** `$zch-<command> <args>`

直接执行上述命令继续。
```

</process>

<context>
当前用户请求参数
</context>

