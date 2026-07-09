---
name: zch-spec
description: "中型任务单步规格。PRD + UX + TECH 三合一，一个 session 完成，直接进入 $zch-tasks。 Use when the user invokes $zch-spec, legacy /zch:spec, or asks Codex to run this ZCH workflow step."
---

# ZCH Spec

## Codex Usage Notes

- This skill replaces the legacy ZCH slash command `/zch:spec`; invoke it as `$zch-spec`.
- Treat the text after the skill name in the user's request as the command arguments. The legacy `$ARGUMENTS` placeholder means those arguments.
- When this workflow mentions another `/zch:*` command, route to the matching `$zch-*` Codex skill.
- Prefer project guidance from `AGENTS.md`. If a target repo still only has `CLAUDE.md`, read it as legacy guidance and follow it when it does not conflict with Codex/developer instructions.
- Use Codex-native tools: `rg`/file reads for discovery, `apply_patch` or repo-native editing for changes, shell commands for verification, and subagents only when available and useful.
- Shared templates and scoring guides live in `.agents/skills/.zch/workflow-references/references/`. Read the named file there whenever this skill asks for `./references/<file>`.
- Legacy argument hint: `"<需求描述>"`.

## Workflow

<objective>
中型任务的高效通道。将 PRD（需求）+ UX（体验）+ TECH（技术）三个阶段合并为一步完成。

输出与完整 pipeline 相同的文件结构（prd.md + ux.md + tech.md），下游 `$zch-tasks` 和 `$zch-exec` 零改动。

**适用范围**：新模块 / 2-5 个新实体 / 4-8 个 API / 需要 schema 迁移，但不涉及全新领域或复杂状态机。

**禁止做**：输出代码、生成任务清单（那是 `$zch-tasks` 的事）。
</objective>

<rules>

## 系统契约

1. **一轮澄清** — 需求 + UX + 技术问题合并问完，不分阶段
2. **检查清单代替评分** — 布尔检查，不打百分制分数
3. **三文档输出** — prd.md + ux.md（如有 UI）+ tech.md，格式与完整 pipeline 一致
4. **复杂度守门** — 太简单引导 quick/fast，太复杂引导完整 pipeline

## 输出边界

与 `$zch-prd`、`$zch-ux`、`$zch-tech` 相同的输出边界约束：
- PRD 部分：不涉及技术实现方案
- UX 部分：不输出代码，不提及框架
- TECH 部分：不修改产品目标，不重新设计 UX

## 拆分规则

如果需求包含多个独立目标/模块，默认拆分为多次 `$zch-spec` 调用。本次只处理一个。

</rules>

<process>

## Step 0：复杂度判定

评估用户输入，判定适用通道：

| 信号 | 判定 |
|------|------|
| ≤3 文件，无 schema 变更 | → 引导 `$zch-fast` |
| 已有类似模式，≤1 新实体，≤3 API | → 引导 `$zch-quick` |
| 新模块 / 2-5 新实体 / 4-8 API / 需要 schema 迁移（≥2 条满足） | → **本命令适用** |
| 新领域 / 复杂状态机 / 多模块协调 / 需要深度 UX 设计与多轮澄清 | → 引导完整 pipeline `$zch-prd` |

如果不确定，默认走本命令。用户可以随时说"走完整流程"切换。

## Step 1：综合澄清（一轮完成）

合并三个层面的问题，一次问完：

**需求层面**（缺什么问什么）：
- feature-slug（kebab-case）
- 目标（1 个主目标 + 成功定义）
- 目标用户 / 使用场景
- In Scope / Non-Goals
- 可拆解的 FR（含验收口径）

**UX 层面**（仅当含 UI 时问）：
- 信息载体：表格 / 卡片 / 看板？
- 编辑方式：跳转 / 弹窗 / 抽屉 / 行内编辑？
- 关键交互模式

**技术层面**（有歧义时问）：
- 数据存储方案（复用已有表 vs 新建）
- 是否需要实时性 / 缓存 / 队列
- 外部集成依赖

规则：
- **4-10 个问题**，缺什么问什么
- 优先用 **A/B/C/D** 选项
- 标记 **[必答]** / **[重要]** / **[可选]**
- 回复格式提示：`请回复如：1A, 2B, 3C 或直接说明`

### 追问（视情况）

根据第一轮答案最多追问 2-4 个问题。跳过条件：答案足够清晰 / 功能简单 / 用户说"够了"。

## Step 2：质量检查清单

澄清完成后，内部检查（不向用户展示中间过程）：

```markdown
## 质量检查
- [ ] 有明确的主目标和成功定义
- [ ] 有 FR 列表，每条可测试（含 Given/When/Then）
- [ ] 有 In Scope / Non-Goals 边界
- [ ] 无模糊词（等等/之类的/尽量/最好）
- [ ] 有数据模型（实体 + 关系 + 关键字段）
- [ ] 有 API 列表（路径 + 方法 + 复杂度）
- [ ] 有 tech_summary YAML
- [ ] UX 组件拆分完整（如有 UI）
- [ ] UX 交互规则和状态矩阵完整（如有 UI）
```

全部通过 → 生成文档。有未通过项 → 向用户补充提问，不生成文档。

## Step 3：生成三份文档

### 内部执行约束

1. 先生成 prd.md 草稿
2. 基于 prd.md 的 FR 生成 ux.md（如有 UI）
3. 基于 prd.md + ux.md 生成 tech.md（含 tech_summary YAML）
4. 交叉检查：tech.md 的 API 和实体是否覆盖所有 FR
5. 检查 UX 组件是否都能在 tech.md 中找到对应
6. 通过检查清单 → 输出

### 3A：prd.md（精简版）

**模板**：读取 `.agents/skills/.zch/workflow-references/references/prd-template.md`

精简规则（与完整 PRD 的区别）：
- 省略"成功指标"表格（中型任务不需要量化指标）
- 省略"数据范围"章节（由 tech.md 覆盖）
- 省略"变更历史"（单次生成）
- 保留所有 FR 的完整 Given/When/Then

### 3B：ux.md（完整 UX 规格，仅当含 UI 时生成）

**模板**：读取 `.agents/skills/.zch/workflow-references/references/ux-template.md`

必须包含的章节：
- UX 决策
- 页面布局（ASCII）
- 页面状态（Loading / Error / Empty / Normal）
- 组件拆分（UX-COMP-ID | 组件 | 区域 | 交互 | 状态 | FR）
- 组件 UI 状态矩阵
- 交互规则（UX-INT-ID | 操作 | 触发 | 结果 | 反馈 | 失败处理 | FR）
- 实现映射（复用/改造/新增）

UX 默认方案：
| 场景 | 默认 |
|------|------|
| 操作成功反馈 | Toast 提示，停留当前页 |
| 加载状态 | 骨架屏 |
| 空状态 | 插图 + 文案 + 操作按钮 |
| 错误状态 | 行内错误提示 + 重试按钮 |
| 删除确认 | 二次确认弹窗 |
| 表单提交 | 单页表单 |

### 3C：tech.md（标准格式）

**tech_summary 模板**：读取 `.agents/skills/.zch/workflow-references/references/tech-summary-template.md`

必须包含的章节：
1. tech_summary YAML（必填，兼容 `$zch-tasks`）
2. 背景与目标（一段话）
3. 架构概览
4. 数据模型（实体 + 关系 + 索引 + 迁移策略含回滚）
5. API 与契约（接口列表含复杂度 + DTO + 错误码）
6. 核心流程
7. 权限与安全
8. 测试策略
9. Task Planner 提示（分组建议 + 关键路径 + 可并行项）
10. 可追溯性（FR → TECH-API/TECH-MODEL 映射）

技术默认方案：
| 场景 | 默认 |
|------|------|
| 数据存储 | 复用现有表或新建关系表 |
| 缓存 | 不使用（除非明确性能需求） |
| 实时性 | 轮询或不需要 |
| API 风格 | RESTful |
| 队列 | 不使用（除非异步需求） |

### 3D：context.md（如有重要决策）

**模板**：读取 `.agents/skills/.zch/workflow-references/references/context-template.md`

如果澄清过程中用户做了明确选择（方案 A/B/C），记录到 context.md 的 Locked Decisions。

## Step 4：输出 + 更新索引

1. 写入文件：
   - `/docs/references/<slug>/prd.md`
   - `/docs/references/<slug>/ux.md`（如有 UI）
   - `/docs/references/<slug>/tech.md`
   - `/docs/references/<slug>/context.md`（如有决策）

2. 更新 `/docs/PRD.md` 索引（追加/更新该 feature 条目）

3. 更新 `/docs/STATE.md`：
   ```markdown
   ---
   feature: "<slug>"
   phase: "tech-approved"
   prd_score: 0
   tech_score: 0
   ---

   ## 当前位置
   - Feature: `<slug>`
   - Phase: tech-approved
   - 生成方式: $zch-spec（三合一）
   - 包含 UI: 是/否
   - 下一步: $zch-tasks
   ```

## Step 5：交接

```markdown
---
## 交接信息 (Handoff)

- 功能目录: `<slug>`
- 文档: prd.md + ux.md + tech.md
- API 数量: X 个 | 实体数量: X 个
- 组件数: X（复用/新增/改造：X/X/X）（如有 UI）

**质量检查**: 全部 ✅

**下一步**: 运行 `$zch-tasks`
---
```

</process>

<context>
用户输入: 当前用户请求参数
</context>

