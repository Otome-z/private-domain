---
name: zch-init
description: "初始化项目工作流。扫描代码库，建立项目上下文，创建 STATE.md。 Use when the user invokes $zch-init, legacy /zch:init, or asks Codex to run this ZCH workflow step."
---

# ZCH Init

## Codex Usage Notes

- This skill replaces the legacy ZCH slash command `/zch:init`; invoke it as `$zch-init`.
- Treat the text after the skill name in the user's request as the command arguments. The legacy `$ARGUMENTS` placeholder means those arguments.
- When this workflow mentions another `/zch:*` command, route to the matching `$zch-*` Codex skill.
- Prefer project guidance from `AGENTS.md`. If a target repo still only has `CLAUDE.md`, read it as legacy guidance and follow it when it does not conflict with Codex/developer instructions.
- Use Codex-native tools: `rg`/file reads for discovery, `apply_patch` or repo-native editing for changes, shell commands for verification, and subagents only when available and useful.
- Shared templates and scoring guides live in `.agents/skills/.zch/workflow-references/references/`. Read the named file there whenever this skill asks for `./references/<file>`.
- Legacy argument hint: `"[--scan] [--from-scratch]"`.

## Workflow

<objective>
初始化 `$zch-*` 工作流的项目基础。扫描现有代码库（brownfield）或从零开始（greenfield），建立项目上下文文件。

**产出：**
- `/docs/STATE.md` — 项目状态（所有命令读写的中枢）
- `/docs/PROJECT.md` — 项目上下文（是什么、核心价值、约束、决策）
- `/docs/PRD.md` — PRD 索引（功能列表入口）

**Flags：**
- `--scan`：扫描代码库结构和已有文档（默认行为）
- `--from-scratch`：跳过扫描，从空白开始

**此命令运行后：** `$zch-prd` 开始第一个需求。
</objective>

<process>

## Step 1：检测项目状态

```bash
# 检查是否已初始化
ls docs/STATE.md docs/PROJECT.md 2>/dev/null
```

### 已初始化
```markdown
⚠️ 项目已初始化。

- STATE.md: `/docs/STATE.md`
- PROJECT.md: `/docs/PROJECT.md`

如需重新初始化，请先手动删除这两个文件。
或直接运行 `$zch-next` 查看当前状态。
```

### 未初始化 → 继续

## Step 2：扫描代码库（默认）

读取 `./AGENTS.md` 了解项目全貌，然后扫描：

```bash
# 项目结构（自动适配 monorepo 或单包）
ls -d */ 2>/dev/null | head -20

# 已有文档
ls docs/references/ docs/PRD.md 2>/dev/null
find docs/references -name "prd.md" 2>/dev/null

# 已有任务
ls tasks/ 2>/dev/null

# 技术栈（检测常见包管理器和配置文件）
cat package.json 2>/dev/null | head -30
cat pyproject.toml 2>/dev/null | head -20
cat Cargo.toml 2>/dev/null | head -20
cat go.mod 2>/dev/null | head -10
cat pubspec.yaml 2>/dev/null | head -20

# Git 状态
git log --oneline -10
git remote -v
```

如果 `--from-scratch`，跳过此步骤。

## Step 3：提问（2-5 个问题）

根据扫描结果，只问缺失的信息：

```markdown
## 项目初始化

基于代码库扫描，我需要确认以下信息：

1. [必答] 这个项目的核心价值是什么？（一句话描述）
   > 例如："帮助中小企业管理库存的 SaaS 平台"

2. [必答] 当前最优先的工作方向是什么？
   A. 新功能开发
   B. 现有功能优化/重构
   C. Bug 修复
   D. 其他（请说明）

3. [可选] 有哪些硬性约束需要记录？
   - 截止日期/里程碑
   - 团队规模/角色
   - 技术限制
   - 或"无特殊约束"

---
请回复如：`1: xxx平台, 2A, 3无特殊约束`
```

如果 AGENTS.md 已经回答了大部分问题，可以减少提问甚至跳过。

## Step 4：创建 PROJECT.md

```markdown
# <项目名称>

## What This Is

<2-3 句描述。是什么产品、给谁用。>

## Core Value

<一句话。如果只能做一件事，是什么。>

## 技术栈

| 层 | 技术 |
|----|------|
| 后端 | <从 AGENTS.md/package.json 提取> |
| 前端 | <从 AGENTS.md/package.json 提取> |
| 数据库 | <...> |
| 部署 | <...> |

## 约束

- **<类型>**: <什么> — <为什么>

## 已有功能（从代码库推断）

### 已落地（Validated）
- [x] <从代码/路由/页面推断的已有功能>

### 计划中（Active）
- [ ] <用户说的当前优先方向>

### 不做（Out of Scope）
- <用户指定的边界>

## Key Decisions

| 决策 | 原因 | 状态 |
|------|------|------|
| <初始化时确定的> | <...> | — |

---
*Last updated: <今天日期> after $zch-init*
```

## Step 4.5：询问工作流偏好

```markdown
### 模型分配策略（影响 subagent 执行成本）：

A. **quality** — 全链路 Opus（最高质量，最贵）
B. **balanced** — 规划用 Opus，执行用 Sonnet（推荐）
C. **budget** — 全链路 Sonnet（最便宜）

### Git 分支策略（exec 阶段的分支行为）：

1. **none** — 在当前分支执行（推荐，简单项目）
2. **phase** — 每个 exec 阶段创建分支 `zch/phase-<phase>-<feature>`
3. **milestone** — 每个里程碑创建分支 `zch/<milestone>-<feature>`

默认：B + 1。回复如 `B2` 或直接 Enter 使用默认。
```

## Step 5：创建 STATE.md

STATE.md 包含 YAML frontmatter（供 CLI 工具解析）和 markdown body（人类可读）。

```markdown
---
feature: ""
phase: "initialized"
wave: 0
plan: 0
prd_score: 0
ux_score: 0
tech_score: 0
plans_total: 0
waves_total: 0
model_profile: "balanced"
git_strategy: "none"
milestone: ""
---
# Project State

## Project Reference

See: /docs/PROJECT.md (updated <今天日期>)

**Core value:** <一句话>
**Current focus:** 待定（运行 $zch-prd 开始）

## 当前位置

- Feature: (无)
- Phase: initialized
- Status: 就绪
- Last activity: <今天日期> — 项目初始化

## 已完成的 Features

| Feature | PRD | UX | TECH | TASKS | EXEC | VERIFY | 状态 |
|---------|-----|-----|------|-------|------|--------|------|
| (暂无) | | | | | | | |

## Quick Tasks

| 日期 | 描述 | Commits | 状态 |
|------|------|---------|------|
| (暂无) | | | |

## 决策记录

见 /docs/PROJECT.md Key Decisions 表。

## 阻塞/风险

无。

## Session Continuity

Last session: <今天日期时间>
Stopped at: 项目初始化完成
Resume file: None
```

## Step 6：创建/更新 PRD.md 索引

如果 `/docs/PRD.md` 不存在，创建空索引：

```markdown
# PRD 索引

> 所有功能需求的入口。每个功能对应一个子目录。

## 功能列表

| Feature Slug | 功能名称 | PRD 状态 | 路径 |
|-------------|---------|---------|------|
| (暂无) | | | |

## 复杂需求包

(暂无)
```

如果已存在，保持不动。

## Step 6.5：创建 BACKLOG.md

如果 `/docs/BACKLOG.md` 不存在，创建：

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

## Step 7：确保目录结构

```bash
mkdir -p docs/references
mkdir -p tasks
mkdir -p tasks/summaries
```

## Step 8：Git commit

```bash
git add docs/STATE.md docs/PROJECT.md docs/PRD.md docs/BACKLOG.md
git commit -m "chore: initialize zch workflow"
```

## Step 9：输出

```markdown
## ✅ 项目初始化完成

### 创建的文件
- `/docs/PROJECT.md` — 项目上下文
- `/docs/STATE.md` — 工作流状态
- `/docs/PRD.md` — 功能索引

### 项目概况
- **名称:** <项目名称>
- **核心价值:** <一句话>
- **技术栈:** <简要>
- **已有功能:** X 个

### Hooks 状态

如果 statusline 显示了项目信息，说明 hook 已生效。
如未配置，可在 `.claude/settings.local.json` 中添加 hooks。

### 下一步

运行 `$zch-prd <需求描述>` 开始第一个需求。
或运行 `$zch-quick <描述>` 快速处理小任务。
或运行 `$zch-fast <描述>` 处理极小改动。
```

</process>

<context>
用户输入: 当前用户请求参数
</context>

