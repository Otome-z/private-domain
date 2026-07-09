---
name: zch-milestone
description: "里程碑归档。打包已完成 feature，清理工作状态，开始新周期。 Use when the user invokes $zch-milestone, legacy /zch:milestone, or asks Codex to run this ZCH workflow step."
---

# ZCH Milestone

## Codex Usage Notes

- This skill replaces the legacy ZCH slash command `/zch:milestone`; invoke it as `$zch-milestone`.
- Treat the text after the skill name in the user's request as the command arguments. The legacy `$ARGUMENTS` placeholder means those arguments.
- When this workflow mentions another `/zch:*` command, route to the matching `$zch-*` Codex skill.
- Prefer project guidance from `AGENTS.md`. If a target repo still only has `CLAUDE.md`, read it as legacy guidance and follow it when it does not conflict with Codex/developer instructions.
- Use Codex-native tools: `rg`/file reads for discovery, `apply_patch` or repo-native editing for changes, shell commands for verification, and subagents only when available and useful.
- Shared templates and scoring guides live in `.agents/skills/.zch/workflow-references/references/`. Read the named file there whenever this skill asks for `./references/<file>`.
- Legacy argument hint: `"complete <version> | new <version>"`.

## Workflow

<objective>
管理里程碑生命周期。防止 `docs/references/` 和 `tasks/` 随 feature 累积而膨胀。

**子命令：**
- `complete <version>` — 归档当前周期所有已完成 feature，打 git tag
- `new <version>` — 开始新的里程碑周期

**归档位置：** `docs/archive/<version>/`
**里程碑索引：** `docs/MILESTONES.md`
</objective>

<rules>
1. 只归档已验证通过（verified）的 feature
2. 进行中的 feature（未 verified）不能归档——必须先完成或手动放弃
3. 归档是物理移动文件，不是复制（保持工作目录干净）
4. git tag 必须用 annotated tag（`git tag -a`）
5. 不自动 push——询问用户
</rules>

<process>

## 解析参数

从 `当前用户请求参数` 判断子命令：`complete <version>` 或 `new <version>`。

---

## `complete <version>` — 归档当前周期

### Step 1：验证前置条件

1. 确认 `docs/STATE.md` 存在
2. 读取 STATE.md，检查当前状态：
   - 如果有进行中的 feature（phase 不是 `verified`、`initialized`、空），警告：
     > Feature `<slug>` 仍在进行中（phase: `<phase>`）。
     > 请先完成（`$zch-verify`）或放弃后再归档。
   - 如果没有已完成的 feature，提示没有可归档内容

3. 使用 CLI 工具获取状态：
   ```bash
   bun scripts/zch-tools.ts state snapshot
   ```

### Step 2：收集已完成 Features

1. 读取 STATE.md "已完成的 Features" 表格
2. 提取每个已完成 feature 的 slug
3. 对每个 slug，确认文件存在：
   - `docs/references/<slug>/prd.md`
   - `tasks/<slug>/index.md` + `tasks/<slug>/plan-*.md`（新格式，可选）或 `tasks/tasks-<slug>.md`（legacy，可选）
   - `tasks/summaries/<slug>-*`（可选）

4. 统计数据：
   - feature 总数
   - 每个 feature 的 PRD/TECH 评分（从文档中提取）
   - plan 总数（扫描 summaries）

### Step 3：生成归档摘要

创建 `docs/archive/<version>/MILESTONE.md`：

```markdown
# Milestone <version>

**归档日期:** <今天日期>
**状态:** SHIPPED

## 统计

- Features: N 个
- Plans 执行: M 个

## 已完成 Features

| Feature | 功能名称 | PRD 评分 | TECH 评分 | 验证 |
|---------|---------|---------|----------|------|
| <slug> | <从 PRD 提取> | <分数> | <分数> | <通过率> |

## 关键成果

<从每个 feature 的 PRD "目标" 章节提取一句话概括>

- **<feature-a>**: <一句话目标>
- **<feature-b>**: <一句话目标>
```

### Step 4：移动文件

```bash
# 创建归档目录
mkdir -p docs/archive/<version>/tasks/summaries

# 移动 feature 文档
mv docs/references/<slug>/ docs/archive/<version>/<slug>/

# 移动任务文件（新格式：整个 feature 目录；legacy：单 md 文件）
mv tasks/<slug>/ docs/archive/<version>/tasks/ 2>/dev/null
mv tasks/tasks-<slug>.md docs/archive/<version>/tasks/ 2>/dev/null
mv tasks/summaries/<slug>-* docs/archive/<version>/tasks/summaries/ 2>/dev/null

# 清理执行状态（.zch/<slug>/ 不入库，删除即可）
rm -rf .zch/<slug>/ 2>/dev/null
```

对每个已完成的 slug 重复上述操作。

### Step 5：更新 MILESTONES.md

如果 `docs/MILESTONES.md` 不存在，创建：

```markdown
# Milestones

> 里程碑归档记录。每次 `$zch-milestone complete` 追加一条。
```

在文件顶部（标题下方）prepend 本次归档条目：

```markdown
## <version> (Shipped: <今天日期>)

**Features:** N 个 | **Plans:** M 个

| Feature | 功能名称 |
|---------|---------|
| <slug> | <名称> |

---
```

### Step 6：清理 STATE.md

通过 CLI 工具重置：
```bash
bun scripts/zch-tools.ts state set --field feature --value ""
bun scripts/zch-tools.ts state advance --phase initialized
bun scripts/zch-tools.ts state set --field wave --value 0
bun scripts/zch-tools.ts state set --field plan --value 0
bun scripts/zch-tools.ts state set --field prd_score --value 0
bun scripts/zch-tools.ts state set --field ux_score --value 0
bun scripts/zch-tools.ts state set --field tech_score --value 0
bun scripts/zch-tools.ts state set --field plans_total --value 0
bun scripts/zch-tools.ts state set --field waves_total --value 0
bun scripts/zch-tools.ts state set --field milestone --value "<version>"
```

手动更新 STATE.md markdown body：
- "已完成的 Features" 表清空（数据已在 MILESTONES.md）
- "Last activity" 更新为归档时间
- 保留 Quick Tasks 和决策记录

### Step 7：更新 PRD.md 索引

在 `docs/PRD.md` 的功能列表表格中，已归档的 feature 标记为：
```
| <slug> | <名称> | archived → <version> | docs/archive/<version>/<slug>/ |
```

### Step 8：Git tag + commit

```bash
git add docs/archive/<version>/ docs/MILESTONES.md docs/STATE.md docs/PRD.md
git commit -m "chore: archive milestone <version>"
git tag -a <version> -m "<version>: N features shipped"
```

询问用户：
> Git tag `<version>` 已创建。是否推送到远端？
> - Y: `git push origin <version>`
> - N: 稍后手动推送

### Step 9：输出确认

```markdown
## Milestone <version> 归档完成

### 归档内容
- **Features:** N 个
- **归档位置:** `docs/archive/<version>/`
- **Git tag:** `<version>`

### 已清理
- STATE.md 已重置
- PRD.md 索引已更新
- `docs/references/` 已清空归档项

### 下一步
- 运行 `$zch-milestone new <next-version>` 开始新周期
- 或直接 `$zch-prd` 开始新 feature
```

---

## `new <version>` — 开始新周期

### Step 1：验证前置条件

1. 确认没有进行中的 feature
2. 如果上一个 milestone 未 complete → 建议先归档

### Step 2：设置新 milestone

```bash
bun scripts/zch-tools.ts state set --field milestone --value "<version>"
```

更新 STATE.md markdown body：
```markdown
## 当前位置
- Feature: (无)
- Phase: initialized
- Milestone: <version>
- Last activity: <今天日期> — 开始新里程碑
```

### Step 3：输出确认

```markdown
## Milestone <version> 已开始

运行 `$zch-prd <需求描述>` 开始第一个 feature。
```

</process>

<context>
用户输入: 当前用户请求参数
</context>

