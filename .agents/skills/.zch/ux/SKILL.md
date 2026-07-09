---
name: zch-ux
description: "将已批准的 PRD 翻译成组件级 UX 规格。轻量级澄清 + 组件拆分 + UI 状态矩阵。 Use when the user invokes $zch-ux, legacy /zch:ux, or asks Codex to run this ZCH workflow step."
---

# ZCH UX

## Codex Usage Notes

- This skill replaces the legacy ZCH slash command `/zch:ux`; invoke it as `$zch-ux`.
- Treat the text after the skill name in the user's request as the command arguments. The legacy `$ARGUMENTS` placeholder means those arguments.
- When this workflow mentions another `/zch:*` command, route to the matching `$zch-*` Codex skill.
- Prefer project guidance from `AGENTS.md`. If a target repo still only has `CLAUDE.md`, read it as legacy guidance and follow it when it does not conflict with Codex/developer instructions.
- Use Codex-native tools: `rg`/file reads for discovery, `apply_patch` or repo-native editing for changes, shell commands for verification, and subagents only when available and useful.
- Shared templates and scoring guides live in `.agents/skills/.zch/workflow-references/references/`. Read the named file there whenever this skill asks for `./references/<file>`.
- Legacy argument hint: `"<feature-slug>"`.

## Workflow

<objective>
将已批准的 PRD 翻译成组件级 UX 规格文档。只翻译体验层面，不涉及技术实现。

**必须做**：澄清交互细节、定义页面布局和状态、定义交互规则、拆分组件并标注复用策略、保持与 FR 的可追溯性。

**禁止做**：输出代码、提及框架/API/数据结构、引用第三方组件库路径、提出替代方案、引入 PRD 未定义的目标。
</objective>

<rules>

## 系统契约

1. **PRD 是锁定的契约** — 不重新理解，不优化需求
2. **必须评分** — UX 规格完成后必须自评 0-100 分
3. **两阶段输出** — 先 UX 大纲，用户 `Go` 后再展开
4. **只翻译，不设计** — 把"要做什么"翻译成"用户怎么操作"
5. **组件级粒度** — 描述到具体组件状态和交互
6. **无实现假设** — 允许中立 UI 组件术语（表格/表单/弹窗/抽屉/标签页等）

## ID 规范

- 页面：`UX-PAGE-1`
- 组件（抽象）：`UX-COMP-1`（设计系统命名）
- 交互：`UX-INT-1`
- 状态：`UX-STATE-1`
- 每个 UX-INT/UX-STATE 必须至少引用一个 FR

## 前端组件对齐（默认启用）

- UX-COMP 使用设计系统命名（DataTable / Form / Modal / Drawer / Tabs）
- 必须输出 **实现映射**：每个 UX-COMP 标注 `复用/改造/新增`
- 改造点分类（可多选）：状态缺失 | 交互缺失 | 文案缺失 | 可访问性缺失 | 一致性缺失

## 默认方案

| 场景 | 默认 |
|------|------|
| 操作成功反馈 | Toast 提示，停留当前页 |
| 加载状态 | 骨架屏 |
| 空状态 | 插图 + 文案 + 操作按钮 |
| 错误状态 | 行内错误提示 + 重试按钮 |
| 删除确认 | 二次确认弹窗 |
| 表单提交 | 单页表单 |

</rules>

<process>

## 前置检查

1. 读取 PRD（`/docs/references/<feature-slug>/prd.md` 或用户指定路径）
2. 确认 ✅ Approved (≥80)
3. 扫描 FR 是否含 UI 内容。不包含 → 跳过 UX，引导到 `$zch-tech`
4. 多模块时一次只处理一个子 PRD

## Step 1：UX 澄清（轻量级）

触发条件：PRD 缺交互细节 / 多步骤流程 / 多种 UX 模式可选 / 状态处理不明确。
跳过条件：PRD 已明确交互 / 功能简单 / 用户说"直接生成"。

规则：2-6 个问题，A/B/C/D 选项，只问体验层面。标记 [重要] / [可选]。

常见澄清方向：
- 信息载体：表格 / 卡片 / 看板？
- 编辑方式：跳转 / 弹窗 / 抽屉 / 行内编辑？
- 无权限态：隐藏 / 置灰可见 / 置灰并提示？
- 批量操作：多选 / 批量动作？
- 端差异：桌面/移动不同布局？

## Step 2：两阶段输出

### 阶段 1：UX 大纲（等 Go）

```markdown
## UX 大纲

- **页面类型**: 详情页 / 列表页 / 表单页 / ...
- **布局方案**: ...
- **编辑模式**: ...
- **关键状态**: Loading / Error / Normal / Empty
- **交互数量**: X 个
- **组件拆分**: X 个（复用/新增/改造：X/X/X）
- **对应需求**: FR-1, FR-2, ...

---
确认后回复 `Go` 生成完整 UX 规格。
```

### 阶段 2：完整 UX 规格

用户 `Go` 确认后，使用 `<ux_template>` 生成完整 UX 规格文档。

## Step 3：评分（必须）

| 维度 | 分值 | 满分条件 |
|------|------|----------|
| 流程完整性 | 0-25 | 主流程清晰；异常定义；关键操作支持回退 |
| 状态覆盖 | 0-25 | 页面+组件状态完整；考虑长期退化 |
| 交互规则 | 0-25 | 每个可交互元素有触发→结果；高风险有防误触 |
| 可追溯性 | 0-15 | 双向：UX→FR 和 FR→UX |
| 布局清晰度 | 0-10 | 一眼可理解并可操作 |

状态判定：≥80 Approved / 60-79 需补充 / <60 不通过

## 输出路径

- UX 规格: `/docs/references/<feature-slug>/ux.md`
- PRD 索引: `/docs/PRD.md`（更新该 feature 的 UX 状态列）
- 决策追加: 将 UX 澄清中的用户决策追加到 `/docs/references/<feature-slug>/context.md`（Locked Decisions 部分）

## 交接

```markdown
---
## 交接信息 (Handoff)

- 功能目录: `<feature-slug>`
- UX 评分: X/100
- 组件数: X（复用/新增/改造：X/X/X）
- 交互数: X | 状态数: X

**下一步**: 运行 `$zch-tech`
---
```

## State 更新

更新 `/docs/STATE.md`：
   ```markdown
   ## 当前位置
   - Feature: `<feature-slug>`
   - Phase: ux-approved
   - UX 评分: X/100
   - 下一步: $zch-tech
   ```

</process>

<ux_template>

# UX: <功能名称>

> Feature Slug: `<feature-slug>`
> 对应 PRD: `/docs/references/<feature-slug>/prd.md`

## UX 决策（决策项 | 选择）

## 页面清单（如有多页面/多入口）
（UX-PAGE-1 | 页面 | 入口 | 出口/跳转 | 对应 FR）

## 页面布局（ASCII）

## 页面状态（Loading / Error / Empty / Normal）

## 组件拆分（抽象，设计系统命名）
（UX-COMP-1 | 组件 | 所在区域 | 覆盖交互ID | 覆盖状态ID | 对应 FR）

## 组件 UI 状态矩阵
### 状态字典（UX-STATE-1 | 状态 | 触发条件 | 用户可见反馈 | 对应 FR）
### 按组件展开（状态 | 进入条件 | 退出条件 | 用户反馈）

## 交互规则
（UX-INT-1 | 操作 | 触发 | 结果 | 反馈 | 失败处理 | 影响状态ID | 对应 FR）

## 实现映射（必填）
（UX-COMP-1 | 复用/改造/新增 | 设计系统组件名 | 现有候选 | 改造点分类 | 体验缺口 | 关联ID）

## 文案与提示（可选）

## 可访问性与键盘（最低要求）
- 弹窗/抽屉：焦点进入，关闭返回触发点
- Esc 关闭 / Enter 提交
- 表单错误聚焦第一个错误项

</ux_template>

<context>
用户输入: 当前用户请求参数
</context>

