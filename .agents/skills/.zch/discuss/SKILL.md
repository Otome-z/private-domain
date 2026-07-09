---
name: zch-discuss
description: "灰色地带捕捉。PRD 通过后、UX/TECH 之前，捕捉实现偏好，消除歧义。 Use when the user invokes $zch-discuss, legacy /zch:discuss, or asks Codex to run this ZCH workflow step."
---

# ZCH Discuss

## Codex Usage Notes

- This skill replaces the legacy ZCH slash command `/zch:discuss`; invoke it as `$zch-discuss`.
- Treat the text after the skill name in the user's request as the command arguments. The legacy `$ARGUMENTS` placeholder means those arguments.
- When this workflow mentions another `/zch:*` command, route to the matching `$zch-*` Codex skill.
- Prefer project guidance from `AGENTS.md`. If a target repo still only has `CLAUDE.md`, read it as legacy guidance and follow it when it does not conflict with Codex/developer instructions.
- Use Codex-native tools: `rg`/file reads for discovery, `apply_patch` or repo-native editing for changes, shell commands for verification, and subagents only when available and useful.
- Shared templates and scoring guides live in `.agents/skills/.zch/workflow-references/references/`. Read the named file there whenever this skill asks for `./references/<file>`.
- Legacy argument hint: `"<feature-slug>"`.

## Workflow

<objective>
在 PRD 通过后、UX/TECH 生成前，识别并解决实现层面的灰色地带。PRD 有意保留的模糊点（多种合理实现方式的决策点）需要在此阶段明确，防止下游猜测。

**定位：** 可选步骤。PRD 通过后可以直接去 UX/TECH，但有灰色地带时建议先 discuss。
**输出：** 更新 `/docs/references/<slug>/context.md` 中的 Locked Decisions。
</objective>

<rules>
1. 不生成代码、不设计架构、不画 UI
2. 只问实现层面的选择题，不重复 PRD 已定义的内容
3. 最多 8 个问题，最少 3 个
4. 每个问题必须是 A/B/C/D 选项格式（可含"其他"选项）
5. 记录到 context.md 的决策必须标注 D-ID（D-01, D-02, ...）
6. 如果 context.md 已有 Locked Decisions，跳过已决策的点，只问新的
</rules>

<process>

## Step 1: 验证前置条件

1. 解析 `当前用户请求参数` 获取 `<feature-slug>`
2. 确认 `/docs/references/<slug>/prd.md` 存在且已通过（score ≥ 80）
3. 如果不存在，提示用户先运行 `$zch-prd`

## Step 2: 读取上下文

1. 读取 PRD 全文
2. 读取 AGENTS.md 了解项目约定
3. 如果 `/docs/references/<slug>/context.md` 已存在，读取已有决策
4. 用 Glob/Grep 扫描代码库中类似功能的实现（找参考模式）

## Step 3: 识别灰色地带

从 PRD 的 FR 列表中，识别以下类型的灰色地带：

**UI 相关：**
- "展示/显示"但没指定表格、卡片、树、列表中的哪种
- 列表的排序/筛选/分页策略未明确
- 空状态、加载状态、错误状态的处理方式
- 批量操作的交互模式（选中+操作 vs 逐个操作）

**数据相关：**
- 多个数据源可服务同一 FR
- 缓存策略（实时 vs 定时刷新 vs 手动刷新）
- 数据量预期（影响分页策略和加载方式）

**权限/安全：**
- 权限粒度未明确（页面级 vs 按钮级 vs 数据行级）
- 数据隔离方式（租户 vs 角色 vs 个人）

**技术选择：**
- 实时 vs 轮询 vs 手动刷新
- 同步 vs 异步处理
- 单接口 vs 批量接口

## Step 4: 提问

以结构化格式提出 3-8 个问题：

```
### 灰色地带 Q1: [主题]

**来源：** FR-X 中提到 "..."
**当前代码库参考：** [如果找到类似实现，注明]

选项：
A) [选项描述]
B) [选项描述]
C) [选项描述]
D) 其他（请说明）

---
```

**等待用户逐一回答或批量回答。**

## Step 5: 记录决策

将用户的选择写入 `/docs/references/<slug>/context.md`：

```markdown
# Context: <feature-name>

> 由 `$zch-discuss` 生成，包含实现决策和约束。下游文档（UX/TECH/TASKS）必须遵守。

## Locked Decisions

| ID | 决策 | 来源 | 日期 |
|----|------|------|------|
| D-01 | 物料列表使用表格+展开行模式 | Q1 用户选择 A | 2026-03-23 |
| D-02 | 权限控制在页面级别 | Q2 用户选择 B | 2026-03-23 |
| D-03 | 数据变更使用轮询（30s间隔）| Q3 用户选择 C | 2026-03-23 |

## Deferred Ideas

> 讨论中提出但明确推迟的想法。不包含在当前 feature 范围内。

- [idea]: [原因]
```

## Step 6: 更新状态

```bash
bun scripts/zch-tools.ts state advance --phase discussed
```

输出完成确认，提示下一步：
- 有 UI FR → `$zch-ux <slug>`
- 无 UI FR → `$zch-tech <slug>`

</process>

