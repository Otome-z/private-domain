# Context Manifests

> 定义每个 subagent 需要加载的文件清单。`$zch-tasks` 阶段为每个 plan 在 `plan-NN.md` 的 frontmatter 后写入 `<files_to_read>`，`$zch-exec` subagent 启动时按清单 Read。
>
> 编排器（`$zch-exec`）**不读** plan 内容，仅读 `tasks/<slug>/index.md`。

## 核心原则

1. **编排器极简** — 编排器只保留 ~5% context（`tasks/<slug>/index.md` + 进度跟踪 + 锁状态）
2. **路径传递** — 编排器把 `tasks/<slug>/plan-NN.md` 路径传给 subagent，由 subagent 自行 Read
3. **最小加载** — 每个 subagent 只读与其 plan 直接相关的文件
4. **预算标注** — `tasks.md` 阶段为每个 plan 标注 `context_budget`

---

## Exec Subagent（Plan 执行器）

### 必读（所有 plan）

| 文件 | 说明 |
|------|------|
| `tasks/<slug>/plan-{NN}.md` | 任务计划（subagent 启动后第一步 Read） |
| `./AGENTS.md` | 项目约定、代码规范、技术栈 |

### 条件读取（按 plan 类型）

| Plan 类型 | 额外文件 |
|-----------|----------|
| 后端 API | `/docs/references/<slug>/tech.md`（API 合约 + 数据模型章节） |
| 前端页面 | `/docs/references/<slug>/ux.md` + tech.md（仅 API 合约章节） |
| 全栈 | tech.md + ux.md |
| 共享包/Schema | tech.md（tech_summary + 数据模型章节） |

### 可选读取

| 文件 | 条件 |
|------|------|
| `/docs/references/<slug>/context.md` | 存在时必读（包含 Locked Decisions） |

### 禁止加载

| 文件 | 原因 |
|------|------|
| `tasks/<slug>/index.md` | 编排器专用，subagent 看到状态表反而干扰判断 |
| 其他 `tasks/<slug>/plan-*.md` | 同 feature 内别的 plan 不应进入当前 subagent context |
| `docs/STATE.md` | 编排器专用，subagent 不需要全局状态 |
| `.zch/<slug>/state.md` | 执行历史，subagent 不需要 |
| `docs/PROJECT.md` | 过于笼统，AGENTS.md 已包含项目关键信息 |
| PRD 全文 | tech.md 已蒸馏了必要需求；加载 PRD 浪费 context |
| 其他 feature 的文档 | 隔离 feature 间 context |

---

## Verify Subagent（验证器）

### 必读

| 文件 | 说明 |
|------|------|
| `/docs/references/<slug>/prd.md` | FR 列表 + 验收标准（目标来源） |
| `/docs/references/<slug>/tech.md` | tech_summary 部分（测试命令 + 关键约束） |
| `tasks/<slug>/index.md` | Plans 表（验证哪些已 done） |

### 条件读取

| 文件 | 条件 |
|------|------|
| `tasks/<slug>/plan-{NN}.md` | 逐 plan 校验 `<done>` 条件时按需读 |
| `tasks/summaries/<slug>-plan-{NN}.md` | 了解执行偏差和 Known Stubs |
| `/docs/references/<slug>/context.md` | Locked Decisions 合规检查 |

### 禁止加载

| 文件 | 原因 |
|------|------|
| 完整 tech.md（所有章节） | 只需 tech_summary，完整文档浪费 context |
| `.zch/<slug>/state.md` | 验证基于代码和测试，不基于 agent 自述 |

---

## Context Budget 指南

| Plan 复杂度 | 最大文件数 | 目标 context % | 适用场景 |
|------------|--------:|------------:|---------|
| 简单 (CRUD) | 3-4 | ~20% | 单表增删改查、简单页面 |
| 中等 (业务逻辑) | 5-7 | ~35% | 跨表查询、表单验证、状态机 |
| 复杂 (认证/支付) | 3-4 (聚焦) | ~40% | 需要深度理解安全/并发的模块 |

### 预算超标处理

如果一个 plan 的 `<files_to_read>` 超过 7 个文件：
1. 检查是否可以拆分为 2 个 plan（每个 plan 一个文件，按 plan-NN.md 切）
2. 检查是否有文件可以只读取特定章节（如 tech.md 只取 API 合约部分）
3. 仍然超标则标记为 `context_budget: ~50%` 并确保 plan 内 task 数 ≤2

---

## tasks.md 生成 plan-NN.md 的 `<files_to_read>` 规则

每个 `plan-NN.md` 在 frontmatter 后必须有 `<files_to_read>` 块：

```markdown
---
plan: 01
name: 共享层
wave: 1
depends_on: []
parallel: yes
ref: TECH-MODEL-1
context_budget: ~30%
---

## 目标
...

<files_to_read>
./AGENTS.md
/docs/references/<slug>/context.md
/docs/references/<slug>/tech.md
</files_to_read>

<task type="auto" ref="TECH-API-1">
...
</task>
```

**生成逻辑：**
1. 所有 plan 都加 `./AGENTS.md`
2. 有 `context.md` 则加入
3. 看 plan 内 task 的 `<files>` 路径：
   - 涉及 `apps/api/` → 加 `tech.md`
   - 涉及 `apps/web/` → 加 `ux.md` + `tech.md`（API 部分）
   - 涉及 `packages/` → 加 `tech.md`（数据模型部分）
4. 计算 context_budget 并标注

**不要**在 `<files_to_read>` 里加 `tasks/<slug>/index.md` 或 `tasks/<slug>/plan-*.md` —— subagent 已经被告知去 Read 自己的 plan-NN.md，不需要看其他 plan。
