---
name: zch-change
description: "分析需求变更的影响范围，确定回滚层级，防止文档不一致。 Use when the user invokes $zch-change, legacy /zch:change, or asks Codex to run this ZCH workflow step."
---

# ZCH Change

## Codex Usage Notes

- This skill replaces the legacy ZCH slash command `/zch:change`; invoke it as `$zch-change`.
- Treat the text after the skill name in the user's request as the command arguments. The legacy `$ARGUMENTS` placeholder means those arguments.
- When this workflow mentions another `/zch:*` command, route to the matching `$zch-*` Codex skill.
- Prefer project guidance from `AGENTS.md`. If a target repo still only has `CLAUDE.md`, read it as legacy guidance and follow it when it does not conflict with Codex/developer instructions.
- Use Codex-native tools: `rg`/file reads for discovery, `apply_patch` or repo-native editing for changes, shell commands for verification, and subagents only when available and useful.
- Shared templates and scoring guides live in `.agents/skills/.zch/workflow-references/references/`. Read the named file there whenever this skill asks for `./references/<file>`.
- Legacy argument hint: `"<feature-slug> <变更描述>"`.

## Workflow

<objective>
分析需求变更的影响范围，确定回滚到哪个层级（PRD/UX/TECH/TASKS），标记下游文档为过时。

**只分析和建议，不自动改文档。**
</objective>

<rules>

## 系统契约

1. **分析优先** — 先分析影响，再决定行动
2. **最高层回滚** — 多层受影响时，回滚到最高层
3. **标记过时** — 下游文档标记为 Outdated
4. **不自动修改** — 只分析和建议

## 输入要求

用户必须提供：
1. **Feature Slug**: 要变更的功能标识
2. **变更描述**: 具体改了什么

## 变更分类矩阵

| 变更类型 | 关键信号 | 回滚层 |
|----------|----------|--------|
| 目标变更 | "新增目标"、"目标改为" | PRD |
| 用户变更 | "新增角色"、"权限变更" | PRD |
| 范围变更 | "新增功能"、"删除功能" | PRD |
| 流程变更 | "步骤变更"、"交互改变" | UX |
| 数据变更 | "字段增删"、"表结构变更" | TECH |
| 接口变更 | "新增接口"、"参数变更" | TECH |
| 实现变更 | "优化实现"、"重构"、"Bug修复" | TASKS |

### 判断规则

1. 从上往下匹配，命中即停
2. 多层命中取最高层：PRD > UX > TECH > TASKS
3. 不确定时往高层判断

### 决策流程

```
变更进来
  → 目标或用户变了？ → PRD
  → 功能范围变了？ → PRD
  → 用户流程/交互变了？ → UX
  → 数据模型或 API 变了？ → TECH
  → 只是实现细节？ → TASKS
  → 无法判断 → PRD（保守）
```

## 文档状态标记

| 层级 | 回滚到 PRD | 回滚到 UX | 回滚到 TECH | 回滚到 TASKS |
|------|-----------|-----------|-------------|--------------|
| PRD | 🔄 更新 | - | - | - |
| UX | ⚠️ 过时 | 🔄 更新 | - | - |
| TECH | ⚠️ 过时 | ⚠️ 过时 | 🔄 更新 | - |
| TASKS | ⚠️ 过时 | ⚠️ 过时 | ⚠️ 过时 | 🔄 更新 |

</rules>

<process>

## Step 1：识别变更类型

根据用户描述匹配变更分类矩阵。

## Step 2：确定回滚层级

## Step 3：标记文档状态

## Step 4：输出分析报告

```markdown
## 变更影响分析

### 基本信息
- Feature Slug: `<feature-slug>`
- 变更描述: <变更内容>
- 分析时间: YYYY-MM-DD

### 变更分类
- 变更类型: <类型>
- 判断依据: <为什么>

### 影响层级

| 层级 | 文档路径 | 状态 |
|------|----------|------|
| PRD | `/docs/references/<slug>/prd.md` | ✅ 无影响 / 🔄 需更新 |
| UX | `/docs/references/<slug>/ux.md` | ✅ / ⚠️ 过时 / 🔄 需更新 |
| TECH | `/docs/references/<slug>/tech.md` | ✅ / ⚠️ 过时 / 🔄 需更新 |
| TASKS | `tasks/<slug>/index.md` (+ `plan-*.md`) 或 legacy `tasks/tasks-<slug>.md` | ✅ / ⚠️ 过时 / 🔄 需更新 |

### 回滚层级
**回滚到: <PRD/UX/TECH/TASKS>**

### 影响说明
1. ...
2. ...

### 级联警告
> ⚠️ 你修改了 <层级>，下游 X 个文档将失效。
> 建议按顺序重新生成：<层级1> → <层级2> → ...

### 下一步行动
1. 运行 `$zch-prd` 更新 PRD
2. 运行 `$zch-ux` 重新生成 UX
3. ...
```

## 边界情况

- **多功能关联**：列出所有受影响 feature-slug，每个单独分析
- **不确定范围**：往高层判断，标注"建议保守处理"
- **文档不存在**：标注"文档不存在"，建议先生成

## 常见误判

| 误判 | 正确 | 原因 |
|------|------|------|
| "加个按钮"→TASKS | 可能是 UX/PRD | 按钮可能代表新功能 |
| "改个颜色"→TASKS | 通常是 TASKS | 纯视觉 |
| "加个字段"→TASKS | 通常是 TECH | 数据模型变了 |
| "优化性能"→TECH | 通常是 TASKS | 除非改了架构 |

</process>

<context>
用户输入: 当前用户请求参数
</context>

