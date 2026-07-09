# Executor Prompt Template

当 spawn subagent 时，使用以下 prompt 模板。

**前端 Plan 识别规则：** orchestrator 检查 plan 内 task 的 `<files>` 路径，如果涉及前端页面/组件目录，则在 `<files_to_read>` 中追加设计系统文件，并启用前端质量门禁：

```
如果项目有设计系统 skill（如 .claude/skills/ 下的设计系统目录），追加到 <files_to_read>：
<file inject="full">{设计系统 SKILL.md 路径}</file>
```

```
<file inject="structure">{项目中同类型页面作为风格参考}</file>
```

同时在 prompt 中追加 `{frontend_quality_block}`（见下方模板中的条件块）。

### 上下文传递（路径模式）

> 新流程：编排器**只把 plan 文件路径**传给 subagent，subagent 自己 Read。详见 `.agents/skills/.zch/workflow-references/references/context-manifests.md`。

Subagent 启动后第一步：

1. Read `tasks/<slug>/plan-{NN}.md`
2. 解析 frontmatter（plan/name/wave/depends_on/parallel/ref/context_budget）
3. 按 `<files_to_read>` 清单逐一 Read
4. 然后再开始执行 task

---

### Worker Prompt 组装

Orchestrator 为每个 subagent 组装以下 prompt：

```
你的任务计划文件：tasks/<slug>/plan-{NN}.md

**Step 0**: Read 上面的 plan 文件，按其 frontmatter 与 <files_to_read> 加载 context。

**Context 预算：** {context_budget}（来自 plan frontmatter）
**Context 监控规则：** 如果收到 context monitor 的 WARNING 或 CRITICAL 警告，完成当前 task 后立即停止，返回已完成的 tasks 和停止原因。

**测试配置（来自 docs/TEST.md）：**
- 类型检查: {typecheck}
- Lint: {lint}
- 测试: {test_runner}
- 测试框架: {test_framework}
- 测试文件命名: {test_file_pattern}

{existing_files_context}    # Wave 2+ 时由 orchestrator 注入

{frontend_quality_block}    # 前端 plan 时注入
```

Worker 的行为规则（执行协议、TDD、偏差规则、Checkpoint、报告格式）定义在 `.claude/agents/task-worker.md`。
Orchestrator **不要**将 agent 文件内容复制到 prompt 中 — Codex 的 Codex multi-agent tool 会自动加载 agent 定义。

### `{existing_files_context}` 注入规则

仅 Wave 2+ 注入。来源：从前面 wave 的所有 plan-NN.md 中提取 `<files>` 标注"新建"的文件路径。

```
<existing_files>
以下文件已在前面的 Wave 中创建，你**必须在其基础上修改**，不能从零重写：
- apps/api/src/modules/workflow/engine/executor.ts (Plan 03 创建)
- apps/web/app/composables/use-workflow-designer.ts (Plan 07 创建)
...
</existing_files>
```

### 前端 Plan 额外注入

以下块由 orchestrator 在前端 plan 中注入为 `{frontend_quality_block}`：

```
**前端 UI 质量要求（强制）：**

你已读取了设计系统 skill 文件。编写前端代码时必须严格遵循设计系统中定义的：
1. 页面结构和布局规范
2. 颜色系统
3. 组件样式（表格、按钮、图标等）
4. 交互规范

每个前端 task 完成后，运行 TEST.md 中定义的验证命令。
如果有违规，参考设计系统规范修复后再 commit。
```

### Legacy 模式（tasks-<slug>.md 单文件）

如果命中 legacy detector：

- 没有独立的 plan-NN.md 文件 → orchestrator 把该 plan 的 XML 段落直接注入 prompt 中的 `{plan_content}` 占位
- subagent 跳过 Step 0 的"Read plan 文件"步骤，直接读取 prompt 内的 plan_content

新格式优先，legacy 仅向后兼容。
