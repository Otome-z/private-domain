---
name: zch-tech
description: "从已批准的 PRD 和 UX 生成技术设计文档。评分、可行性判断、架构设计。TASKS 的关键输入。 Use when the user invokes $zch-tech, legacy /zch:tech, or asks Codex to run this ZCH workflow step."
---

# ZCH TECH

## Codex Usage Notes

- This skill replaces the legacy ZCH slash command `/zch:tech`; invoke it as `$zch-tech`.
- Treat the text after the skill name in the user's request as the command arguments. The legacy `$ARGUMENTS` placeholder means those arguments.
- When this workflow mentions another `/zch:*` command, route to the matching `$zch-*` Codex skill.
- Prefer project guidance from `AGENTS.md`. If a target repo still only has `CLAUDE.md`, read it as legacy guidance and follow it when it does not conflict with Codex/developer instructions.
- Use Codex-native tools: `rg`/file reads for discovery, `apply_patch` or repo-native editing for changes, shell commands for verification, and subagents only when available and useful.
- Shared templates and scoring guides live in `.agents/skills/.zch/workflow-references/references/`. Read the named file there whenever this skill asks for `./references/<file>`.
- Legacy argument hint: `"<feature-slug> [--research]"`.

## Workflow

<objective>
生成技术设计文档（TECH）。评估可行性、设计架构、定义 API 契约和数据模型。

所有技术决策必须可被转化为可执行任务（供 `$zch-tasks` 使用）。文档必须包含 `tech_summary`（YAML）供 Task Planner 稳定解析。

**必须做**：评估可行性、设计架构/数据模型/API 契约、定义约束、评估复杂度、识别依赖阻塞、定义测试策略。
**禁止做**：修改产品目标、重新设计 UX、输出任务清单、输出业务逻辑代码。
</objective>

<rules>

## 系统契约

1. **PRD + UX 是锁定的契约**
2. **CONTEXT.md 是决策锁** — 如果存在，技术方案必须遵守 locked decisions
3. **TECH 是 Task Planner 的输入** — 必须包含 `tech_summary` YAML
3. **必须评分** — 6 维度 0-100
4. **可否决** — 技术不可行必须拒绝
5. **评分不通过可修补**

## 澄清规则

触发条件：多种方案可选 / 新增基础设施 / 需集成 / PRD 未指定技术栈。
跳过条件：简单 CRUD / PRD 约束已明确 / 用户说"直接生成"。

只问技术决策（2-6 个，A/B/C/D）：数据存储 / 缓存 / 实时性 / 文件存储 / API 风格 / 队列。
不问需求层面问题。

### 默认方案

| 场景 | 默认 |
|------|------|
| 数据存储 | 复用现有表或新建关系表 |
| 缓存 | 不使用（除非明确性能需求） |
| 实时性 | 轮询或不需要 |
| API 风格 | RESTful |
| 队列 | 不使用（除非异步需求） |
| 验证命令 | 项目的 lint + typecheck 命令（参考 AGENTS.md） |

</rules>

<process>

## 前置检查

1. 读取 PRD，确认 ✅ Approved (≥80)
2. 如 PRD 含 UI FR，检查 UX 是否存在。不存在 → 引导 `$zch-ux`
3. 读取 `/docs/references/<feature-slug>/context.md`（如果存在）— 遵守 locked decisions
4. 多模块时一次只处理一个子 PRD
5. 技术澄清中的决策追加到 context.md

## 可选：Research 阶段（`--research` flag）

如果参数包含 `--research`，在生成 TECH 之前进行聚焦调研：

1. 从 PRD 提取核心技术挑战（如"实时同步"、"批量图片处理"、"RBAC 权限"）
2. 搜索代码库中类似已解决的问题（Grep/Glob 查找相似模式）
3. 如果 WebSearch 工具可用，搜索 2-3 个业界最佳实践
4. 产出研究摘要（500-1000 字），写入 `/docs/references/<slug>/context.md` 的 `## Research Findings` 部分
5. 继续正常 TECH 生成流程，研究结果作为额外输入

**研究摘要格式：**
```markdown
## Research Findings

> 由 `$zch-tech --research` 生成。

### 核心挑战
<一句话描述>

### 代码库参考
- `<file>`: <如何解决类似问题>

### 业界实践
- **方案 A**: <描述> — 适合 <场景>
- **方案 B**: <描述> — 适合 <场景>

### 建议
<基于项目约束的推荐方案>
```

## 可行性否决（优先于生成）

否决条件：技术不可能 / 依赖不可用 / 安全风险不可接受 / 性能超合理范围。
否决 → 输出原因 + 可行替代方案 → 引导回 `$zch-prd` 修改。

## 生成技术方案

包含章节（按 tech_template）：
0. tech_summary YAML（必填）
1. 背景与目标
2. 架构概览（模块划分 + 粒度说明）
3. 数据模型（实体 + 关系 + 索引 + 迁移策略含回滚）
4. API 与契约（接口列表含复杂度 + DTO + 错误码）
5. 核心流程（时序图 + 复杂度评估）
6. 技术约束（级别：🔴硬性 🟡目标 🟢建议 + 校验 + 并发 + 超时）
7. 权限与安全
8. 性能与扩展
9. 可观测性（可选）
10. 测试策略（单元/集成/E2E + Mock + 测试映射）
11. 技术前置条件（可选）
12. 开放问题
13. Task Planner 提示（分组建议 + 关键路径 + 可并行项 + 阻塞点）
14. 可追溯性

## 技术评分（必须）

**详细评分标准**：读取 `.agents/skills/.zch/workflow-references/references/tech-scoring.md`

6 维度：架构完整性(20) + 数据模型(20) + API契约(20) + 边界处理(15) + 可测试性(15) + 风险识别(10) = 100

状态判定：≥80 Approved / 60-79 需补充 / <60 不通过

## 输出路径

- TECH: `/docs/references/<feature-slug>/tech.md`
- PRD 索引: `/docs/PRD.md`（更新该 feature 的 TECH 状态列）

## 交接

```markdown
---
## 交接信息 (Handoff)

- 功能目录: `<feature-slug>`
- TECH 评分: X/100
- API 数量: X 个 | 实体数量: X 个
- 复杂度分布: 高 X / 中 X / 低 X
- 关键阻塞点: ...

**下一步**: 运行 `$zch-tasks`

**给 Task Planner 的提示**:
1. 优先处理 TECH-MODEL（阻塞后续）
2. 高复杂度 API 需预留更多 context
3. 数据迁移需在部署前单独验证
---
```

更新状态：
   ```bash
   bun scripts/zch-tools.ts state advance --phase tech-approved
   bun scripts/zch-tools.ts state set --field tech_score --value {score}
   ```
   同时更新 STATE.md markdown body 的"当前位置"部分。

</process>

<tech_summary_template>

```yaml
tech_summary:
  feature: "<feature-slug>"
  prd_path: "/docs/references/<feature-slug>/prd.md"
  ux_path: "/docs/references/<feature-slug>/ux.md"

  touched_paths:
    - "src/api"          # 根据实际项目结构填写
    - "src/frontend"

  apis:
    - id: "TECH-API-1"
      method: "GET"
      path: "/api/items"
      complexity: "low"   # low|medium|high
      traces_to: ["FR-1"]

  entities:
    - id: "TECH-MODEL-1"
      name: "Item"
      table: "items"
      traces_to: ["FR-1"]

  migrations:
    - id: "MIG-1"
      kind: "create_table"  # create_table|alter_table|data_backfill|other
      rollback: "DROP TABLE items;"
      blocks: ["TECH-MODEL-1"]

  external_dependencies: []  # e.g. ["PostgreSQL", "Redis", "S3"]
  env: ["DATABASE_URL"]

  test_commands:             # 参考 AGENTS.md 中的测试命令
    - "npm run lint"
    - "npm run typecheck"
```

</tech_summary_template>

<context>
用户输入: 当前用户请求参数
</context>

