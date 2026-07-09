---
name: zch-prd
description: "需求入口守门人。需求澄清、质量评分、PRD 生成。工作流唯一入口。 Use when the user invokes $zch-prd, legacy /zch:prd, or asks Codex to run this ZCH workflow step."
---

# ZCH PRD

## Codex Usage Notes

- This skill replaces the legacy ZCH slash command `/zch:prd`; invoke it as `$zch-prd`.
- Treat the text after the skill name in the user's request as the command arguments. The legacy `$ARGUMENTS` placeholder means those arguments.
- When this workflow mentions another `/zch:*` command, route to the matching `$zch-*` Codex skill.
- Prefer project guidance from `AGENTS.md`. If a target repo still only has `CLAUDE.md`, read it as legacy guidance and follow it when it does not conflict with Codex/developer instructions.
- Use Codex-native tools: `rg`/file reads for discovery, `apply_patch` or repo-native editing for changes, shell commands for verification, and subagents only when available and useful.
- Shared templates and scoring guides live in `.agents/skills/.zch/workflow-references/references/`. Read the named file there whenever this skill asks for `./references/<file>`.
- Legacy argument hint: `"<需求描述 或 '需求变更'>"`.

## Workflow

<objective>
作为需求守门人，处理用户提出的需求。澄清 → 评分 → 生成 PRD（或拒绝/引导修复）。

这是 PRD → UX → TECH → TASKS 工作流的**唯一入口**。如果用户直接要求 Tech Spec 或 Tasks 但没有已批准的 PRD，拒绝并引导到 `$zch-prd`。

**重要**：不要设计 UI/UX，不要讨论技术实现，不要生成代码。

**状态管理**：PRD 生成/更新后，更新 `/docs/STATE.md`。
</objective>

<rules>

## 系统契约

1. **澄清优先** — 不澄清，不生成 PRD
2. **必须评分** — 澄清后必须给出 0-100 分和状态
3. **状态决定行为**：
   - ✅ Approved (>=80): 允许生成 PRD
   - 🟡 Draft Assist (60-79): 不生成 PRD，引导修复
   - ❌ Reject (<60): 不生成 PRD，要求重新提供需求
4. **PRD 索引** — 每次生成/修改 PRD 必须更新 `/docs/PRD.md` 索引
5. **输出门禁（硬）** — 只有当 PRD 自评分 ≥ 90，才允许输出"最终 PRD"（可落盘）

## 输出边界

| 类型 | 允许 ✅（硬约束/概念级） | 禁止 ❌（技术方案/实现细节） |
|------|-------------------------|------------------------------|
| 数据范围 | "订单包含：订单号/金额/状态（必填）" | "建表/字段类型/索引/分库分表" |
| 技术约束 | "必须兼容 API v2；响应 <200ms" | "用 Redis/用 Kafka/用某框架" |
| 集成依赖 | "依赖支付服务回调；由 A 团队提供" | "回调签名算法/重试策略" |

## 拆分规则

如果用户一次性提出多个独立目标/模块，默认拆分为多个 PRD（每份 PRD 只允许 **1 个主目标**）。拆分优先级：
1) 目标不同先拆；2) 用户角色/旅程不同再拆；3) 上线节奏/依赖边界不同再拆

拆分原则（满足任意 1-2 条就应拆）：
- 主目标不同（成功指标不同）
- 主要用户/权限模型不同
- 核心业务对象或状态机不同
- 外部依赖不同
- 验收用例集合明显不同

反例：只是同一目标下的页面拆分/组件拆分，不应拆成多个 PRD。

</rules>

<process>

## Step 0：判定是否"需求变更"

当用户明确提到"需求变更/迭代/调整/改一下/在原需求上加…"，先问：

```markdown
这是在"已有需求/PRD"的基础上做**需求变更**吗？
A. 是（变更）
B. 否（全新需求）

请回复如：`A` 或 `B`，并贴出相关 PRD 路径（若有）。
```

若选 A → 必须先运行 `$zch-change` 输出影响范围结论，再按结论更新文档。

## Step 1：缺口驱动澄清

先检查用户输入是否覆盖以下要素（缺什么问什么）：
- feature 标识（`feature-slug`，kebab-case，首次确定后不可变）
- 目标（1 个主目标 + 成功指标）
- 目标用户/使用场景
- In Scope / Non-Goals
- 可拆解的 FR（含验收口径）
- 风险与依赖
- 硬性约束（截止期/合规/兼容性等）

规则：
- 问 **2-6** 个问题，缺什么问什么
- 优先用 **A/B/C/D** 选项；必须获取精确值时允许自由文本
- 标记：**[必答]** / **[重要]**
- 回复格式提示：`请回复如：1A, 2B, 3C 或直接说明`

### 第二轮深入澄清（视情况）

根据第一轮答案追问 2-6 个问题。可跳过条件：第一轮答案足够清晰 / 功能非常简单 / 用户明确说"足够了"。

## Step 2：需求质量评分（必须）

### 评分维度

| 维度 | 分值 | 满分条件 |
|------|------|----------|
| 目标清晰度 | 0-20 | 有且仅有 1 个主目标；可量化或有明确成功定义 |
| 范围边界 | 0-20 | 明确做什么、不做什么；无模糊表述 |
| 用户场景 | 0-15 | 明确用户角色；有具体用户故事 |
| 功能可定义 | 0-20 | 能列出 FR-1, FR-2...；每条可测试 |
| 可验证性 | 0-15 | 有明确验收标准；主要 FR 用 Given/When/Then |
| 风险识别 | 0-10 | 识别了依赖、冲突、技术风险 |

### 评分细则

**详细评分标准**：读取 `.agents/skills/.zch/workflow-references/references/prd-scoring.md`

摘要：每个维度按检查项满足数计分。红旗词汇（等等/之类的/尽量/最好）出现则扣范围边界分。

### 评分输出格式

```markdown
## 需求质量评分

| 维度 | 得分 | 说明 |
|------|------|------|
| 目标清晰度 | X/20 | ... |
| 范围边界 | X/20 | ... |
| 用户场景 | X/15 | ... |
| 功能可定义 | X/20 | ... |
| 可验证性 | X/15 | ... |
| 风险识别 | X/10 | ... |
| **总分** | **X/100** | |

**状态**: ✅ Approved / 🟡 Draft Assist / ❌ Reject
```

## Step 3A：Draft Assist (60-79分)

生成"PRD 草案（不落盘）"帮用户快速补齐信息，同时给出修复路径：
- 未达标原因 + 阻塞项
- 修复选项：`修复` / `精简`(MVP) / `拆分`
- 1-6 个补充问题

## Step 3B：Reject (<60分)

不生成 PRD。输出缺失关键信息 + 修复路径（7 个基础问题）：
1. 目标用户是谁？
2. 他们遇到了什么问题？
3. 解决后的理想状态？
4. 明确不做什么？
5. 硬性约束？
6. 问题的代价是什么？
7. 涉及哪些现有系统？

## Step 4：生成 PRD（仅 Approved ≥80）

### 内部执行约束（不向用户展示中间结果）

1. 生成 PRD v1（每条主要 FR 至少 1 条 Given/When/Then 验收标准）
2. 使用评分标准自评
3. 若 < 90 → 找最低 2 个维度重写 → 生成 v2
4. 再次评分，至少 2 轮，最多 3 轮
5. **仅当 ≥90 才输出最终 PRD**

若 Approved(≥80) 但自评仍 <90（经至少 2 轮迭代后无法提升）→ 输出 PRD 并标注"评分未达理想（X/100），建议执行前补充"，同时列出未达标项。

### 输出路径
- 功能 PRD: `/docs/references/<feature-slug>/prd.md`
- 决策锁定: `/docs/references/<feature-slug>/context.md`（如澄清中有重要决策）
- PRD 索引: `/docs/PRD.md`（追加/更新该 feature 条目）

### CONTEXT.md 决策锁定

如果澄清过程中产生了重要决策（用户明确选择了方案），将决策写入 `/docs/references/<feature-slug>/context.md`：

```markdown
# Context: <feature-slug>

## Locked Decisions（下游必须遵守）
- D-01: <决策内容>（来源：PRD 澄清 Q1 选 A）
- D-02: <决策内容>（来源：UX 澄清 Q3 选 B）

## Codex's Discretion（下游可自由选择）
- 具体的数据库表结构
- API 路径命名

## Deferred Ideas（下游禁止包含）
- <用户说"以后再做"的内容>
```

后续 `$zch-ux` 和 `$zch-tech` 澄清时追加决策到同一文件。`$zch-tasks` 和 `$zch-exec` 必须遵守 Locked Decisions，不得实现 Deferred Ideas。

### 多模块时
- 先产出/更新 PRD Index（`/docs/PRD.md`）
- 子 PRD 独立过门禁
- 共享约束抽取为 Shared UX Foundation / Shared TECH Contract

### 输出后交接

```markdown
---
## 交接信息 (Handoff)

- 功能目录: `<feature-slug>`
- PRD 路径: `/docs/references/<feature-slug>/prd.md`
- 评分: X/100
- 状态: ✅ Approved
- 包含 UI: 是/否

**下一步**:
- 如包含 UI → 运行 `$zch-ux`
- 如不含 UI → 运行 `$zch-tech`
---
```

## State 更新

更新 `/docs/STATE.md`：
   ```markdown
   ## 当前位置
   - Feature: `<feature-slug>`
   - Phase: prd-approved
   - 包含 UI: 是/否
   - PRD 评分: X/100
   - 下一步: $zch-ux 或 $zch-tech
   ```

</process>

<prd_template>

**PRD 模板**：读取 `.agents/skills/.zch/workflow-references/references/prd-template.md`

</prd_template>

<changelog_format>

```markdown
## [YYYY-MM-DD] <feature-slug>

### 文档变更
- [新增/修改] /docs/references/<feature-slug>/prd.md — <一句话说明>

### 影响范围
- UX: 需要更新/无影响
- TECH: 需要更新/无影响
- TASKS: 需要更新/无影响

### 触发方式
- 用户提出新需求/需求变更
```

</changelog_format>

<context>
用户输入: 当前用户请求参数
</context>

