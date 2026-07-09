# Task XML 格式 + plan-NN.md 文件结构

## 单个 plan-NN.md 文件结构

每个 plan 是一个独立的 markdown 文件，路径 `tasks/<slug>/plan-NN.md`，硬上限 **150 行**。

```markdown
---
plan: 01
name: 共享层
wave: 1
depends_on: []
parallel: yes
ref: TECH-MODEL-1 | FR-1, FR-2
context_budget: ~20%
---

## 目标
一句话说明该 plan 的产出。

## Context
> 从 TECH 提取的关键约束（精简，3-5 行）

<files_to_read>
./AGENTS.md
/docs/references/<slug>/context.md
/docs/references/<slug>/tech.md
</files_to_read>

<task type="auto" ref="TECH-MODEL-1">
  ...完整 task XML...
</task>

<task type="auto" ref="TECH-MODEL-2">
  ...
</task>
```

### Frontmatter 字段

| 字段 | 类型 | 说明 |
|------|------|------|
| `plan` | string | 两位数字编号，"01" 起 |
| `name` | string | 简短名称（中英文均可） |
| `wave` | number | wave 编号 |
| `depends_on` | array | 依赖的 plan 编号数组，如 `[01, 02]` |
| `parallel` | yes \| no | 同 wave 内是否可与其他 plan worktree 并行 |
| `ref` | string | TECH/FR/UX ID 引用，多个用逗号 |
| `context_budget` | string | 预估 context 占比，如 `~30%` |

---

## Task XML 字段

每个 task 有 **5+1 个字段**（4 个核心 + test_cases + ref）：

```xml
<task type="auto" ref="TECH-API-1, FR-1">
  <name>实现列表查询接口</name>
  <files>
    src/routes/items.ts (新建)
    src/services/item.service.ts (新建)
  </files>
  <action>
    创建 GET /api/items 端点：
    1. 定义请求参数 schema（page, pageSize, search）
    2. 实现 service 层查询逻辑，支持分页和搜索
    3. 注册路由并挂载中间件

    约束：分页默认 page=1, pageSize=20, 最大 100。
    参考 AGENTS.md 中的项目规范和现有代码模式。
  </action>
  <test_cases>
    <case type="positive">有效分页参数 → 返回分页数据，total 正确</case>
    <case type="positive">search="keyword" → 返回匹配项，不匹配返回空数组</case>
    <case type="negative">pageSize=999 → 被截断为 100，不报错</case>
    <case type="negative">page=-1 → 返回 ValidationError，DB 无查询</case>
  </test_cases>
  <verify>npm test -- --filter="items" && npm run typecheck</verify>
  <done>
    - 有效请求返回分页数据
    - 无数据返回空数组
    - 类型检查通过
    - 所有 test_cases 通过
  </done>
</task>
```

| 字段 | 要求 | 反例 |
|------|------|------|
| `ref` | TECH/FR/UX ID | 无引用 |
| `<files>` | 精确路径 + 操作 | "相关文件" |
| `<action>` | 具体步骤 + 约束 | "实现XX管理" |
| `<test_cases>` | 正向 + 反向用例，覆盖业务规则和边界 | 无测试 |
| `<verify>` | 可自动执行，< 60秒 | "看起来没问题" |
| `<done>` | 可测量的完成标准 | "功能完成" |

### test_cases 编写规则

- **每个 task 至少 2 个 case**（1 正向 + 1 反向），复杂业务逻辑 4-6 个
- **正向（positive）**：`前置条件 → 返回值 + 副作用`（如 DB 变更、日志创建）
- **反向（negative）**：`非法输入/非法状态 → 异常类型 + DB 无变更`
- **命名格式**：`[前置条件] → [预期结果]`，一句话描述
- **覆盖优先级**：状态转移分支 > 业务规则 > 边界值 > 权限校验
- 纯 UI task 也必须有 test_cases：组件事件 emit、状态变化、边界条件等均可用 @vue/test-utils 测试

Task 类型：`auto`（默认）/ `checkpoint`（需用户确认）/ `tdd="true"`（RED→GREEN→REFACTOR）

---

## index.md 文件结构

`tasks/<slug>/index.md` 是 feature 的任务入口，编排器（`$zch-exec`）只读这一个文件来决定 wave 编排。

```markdown
---
feature: <feature-slug>
phase: tasks-ready | exec-running | exec-done
plans_total: 3
waves_total: 2
created_at: 2026-05-09
---

# Tasks: <feature-slug>

## Plans

| Plan | Name | Wave | Deps | Parallel | Status | Commits |
|------|------|------|------|----------|--------|---------|
| 01 | 共享层 | 1 | - | yes | pending | - |
| 02 | 后端 API | 1 | - | yes | pending | - |
| 03 | 前端页面 | 2 | 01,02 | no | pending | - |

## Wave 编排

- **Wave 1**: Plan 01, 02（worktree 并行）
- **Wave 2**: Plan 03（顺序）

## 可追溯性

| Plan | TECH | FR |
|------|------|-----|
| 01 | TECH-MODEL-1 | FR-1, FR-2 |
| 02 | TECH-API-1, TECH-API-2 | FR-1, FR-3 |
| 03 | TECH-UI-1 | FR-2, FR-3 |

## 文件
- [plan-01.md](./plan-01.md) — 共享层
- [plan-02.md](./plan-02.md) — 后端 API
- [plan-03.md](./plan-03.md) — 前端页面
```

### Status 状态机

```
pending → running → done
       ↘ checkpoint → running（恢复后）
       ↘ blocked （需要人工介入）
```

`$zch-exec` 编排器在 spawn subagent 前把 status 置 `running`，subagent 完成后置 `done`，遇到 R4/checkpoint 置 `checkpoint`，超过 3 次自动修复仍失败置 `blocked`。

### Parallel 字段判定

`parallel: yes` 的充分条件：
- 与同 wave 其他 plan 的 `<files>` 完全不相交
- 不修改任何"汇总型"文件（路由注册、navigation.ts、schema.zmodel、AGENTS.md）
- 不依赖同 wave 其他 plan 新建的文件

只要任一条件不满足 → `parallel: no`。
