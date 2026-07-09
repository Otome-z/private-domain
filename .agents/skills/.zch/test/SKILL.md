---
name: zch-test
description: "检测项目测试基础设施，无框架时引导搭建，生成测试方案文件 TEST.md。供 exec/verify/tasks 引用。 Use when the user invokes $zch-test, legacy /zch:test, or asks Codex to run this ZCH workflow step."
---

# ZCH Test

## Codex Usage Notes

- This skill replaces the legacy ZCH slash command `/zch:test`; invoke it as `$zch-test`.
- Treat the text after the skill name in the user's request as the command arguments. The legacy `$ARGUMENTS` placeholder means those arguments.
- When this workflow mentions another `/zch:*` command, route to the matching `$zch-*` Codex skill.
- Prefer project guidance from `AGENTS.md`. If a target repo still only has `CLAUDE.md`, read it as legacy guidance and follow it when it does not conflict with Codex/developer instructions.
- Use Codex-native tools: `rg`/file reads for discovery, `apply_patch` or repo-native editing for changes, shell commands for verification, and subagents only when available and useful.
- Shared templates and scoring guides live in `.agents/skills/.zch/workflow-references/references/`. Read the named file there whenever this skill asks for `./references/<file>`.
- Legacy argument hint: `"[--reset]"`.

## Workflow

<objective>
检测项目的测试基础设施（测试框架、lint、typecheck、构建命令），生成 `docs/TEST.md`。

这是所有验证命令的**单一事实来源**——exec/verify/tasks/quick 的验证步骤从此文件读取命令，不再硬编码。

**Flags：**
- `--reset`：忽略已有 TEST.md，重新检测

**此命令运行后：** 后续 exec/verify/quick 的验证命令将自动使用 TEST.md 中的配置。
</objective>

<process>

## Step 1：检测已有配置

如果 `docs/TEST.md` 已存在且非 `--reset`：
> TEST.md 已存在。使用 `$zch-test --reset` 重新生成，或直接编辑 `docs/TEST.md`。

## Step 2：自动检测（Auto-detect）

扫描代码库，尽可能自动推断：

```bash
# 包管理器（检查 lockfile）
ls package.json pnpm-lock.yaml yarn.lock bun.lockb 2>/dev/null
ls pyproject.toml Pipfile requirements.txt go.mod Cargo.toml 2>/dev/null

# Monorepo 检测
ls pnpm-workspace.yaml turbo.json lerna.json nx.json 2>/dev/null

# 根目录 scripts
grep -A 30 '"scripts"' package.json 2>/dev/null

# Lint / Typecheck 工具
ls .eslintrc* eslint.config.* biome.json tsconfig.json 2>/dev/null
ls ruff.toml .flake8 .golangci.yml 2>/dev/null

# AGENTS.md 中的命令
cat AGENTS.md 2>/dev/null | head -80
```

### Monorepo 深度扫描（仅 monorepo 项目）

如果检测到 monorepo，**逐包扫描**：

```bash
# 读取 workspace 配置，获取所有包路径
# pnpm: pnpm-workspace.yaml → packages 字段
# turbo/lerna/nx: 从对应配置读取

# 逐包检测（对每个 package 目录）
for pkg in {每个包路径}; do
  # 包名和路径
  jq -r '.name' "$pkg/package.json"

  # 该包的 scripts（test/lint/typecheck/build）
  jq '.scripts | {test, lint, typecheck, build}' "$pkg/package.json"

  # 该包的测试框架（从 devDependencies 推断）
  grep -o "vitest\|jest\|mocha\|@testing-library" "$pkg/package.json"

  # 该包的测试配置文件
  ls "$pkg"/vitest.config.* "$pkg"/jest.config.* 2>/dev/null

  # 该包的测试文件数量
  find "$pkg" -maxdepth 3 \( -name "*.test.*" -o -name "*.spec.*" \) | wc -l
done

# Turbo pipeline 检测（如有 turbo.json）
jq '.tasks // .pipeline' turbo.json 2>/dev/null
```

从扫描结果构建 detection report（内部使用），monorepo 需包含：
- **编排工具**：turbo / nx / lerna / pnpm script
- **逐包清单**：包名、路径、是否有测试、框架、scripts
- **根级命令**：是否有统一的 `turbo run test` / `pnpm -r test` 等

## Step 3：无测试框架时 → 引导搭建

如果 Step 2 检测到**没有任何测试框架**（无 vitest/jest/pytest/go_test 等），**不要跳过**，而是主动引导用户搭建：

### 3a. 展示现状 + 推荐

根据项目技术栈给出推荐方案，格式：

```
📋 检测结果：项目尚未配置测试框架。

已检测到：
- 包管理器: {pm}
- 语言/框架: {lang/framework}
- Lint: {有/无}
- TypeCheck: {有/无}

🔧 推荐测试方案：

  A) **{推荐框架}**（推荐）— {一句话理由}
     安装: `{install_cmd}`
     配置: 自动生成 {config_file}
  B) **{备选框架}** — {一句话理由}
  C) 暂不设置测试框架（TEST.md 仅配置 lint/typecheck）
  D) 其他（请指定）

选择 [A/B/C/D]：
```

推荐逻辑：
- **Nuxt/Vue/Vite 项目** → 推荐 Vitest，备选 Jest
- **React/Next.js 项目** → 推荐 Vitest，备选 Jest
- **Node.js 项目** → 推荐 Vitest，备选 Jest
- **Python 项目** → 推荐 pytest，备选 unittest
- **Go 项目** → 推荐 go test（内置）
- **Rust 项目** → 推荐 cargo test（内置）

### 3b. 用户选择 A 或 B → 执行搭建

1. **安装依赖**：运行安装命令（如 `pnpm add -Dw vitest`）
2. **生成配置文件**：创建最小可用配置（如 `vitest.config.ts`），遵循项目现有约定
3. **添加 npm script**：在 `package.json` 中添加 `"test"` script
4. **创建示例测试**（可选）：如果用户同意，创建一个 `__tests__/example.test.ts` 示例文件
5. **验证**：运行一次测试命令确认配置生效

monorepo 项目额外确认：
- 在根目录配置还是各子包分别配置？
- 推荐统一根目录配置 + workspace 模式

### 3c. 用户选择 C → 跳过

TEST.md 中 `test_framework: "none"`，`test_runner: "none"`，Quality Gates 中不包含测试命令。

## Step 4：补充提问（0-3 个问题）

仅针对**仍无法确定**的配置项提问（测试框架已在 Step 3 解决）：

- **多个 lint 工具时**：主要使用哪个
- **monorepo 各子包配置确认**
- **mock 策略**：框架默认 / 全局 mock / 外部服务（MSW 等）
- **测试文件位置**：colocated / `__tests__/` / `tests/`

如果全部能自动检测到，展示检测结果让用户确认即可。
格式：A/B/C/D 选项，标记 [必答] / [可选]。

## Step 5：生成 docs/TEST.md

根据 `monorepo` 是否为 true，生成**不同格式**的 TEST.md。

### 非 Monorepo 格式

```markdown
---
package_manager: "{pm}"
monorepo: false
test_framework: "{framework}"    # vitest|jest|pytest|go_test|cargo_test|none
test_runner: "{cmd}"             # 测试命令，无则 "none"
typecheck: "{cmd}"               # 类型检查命令，无则 "none"
lint: "{cmd}"                    # lint 命令，无则 "none"
build: "{cmd}"                   # 构建命令，无则 "none"
test_file_pattern: "{pattern}"   # 测试文件 glob
test_dir: "{dir}"                # colocated|__tests__|tests
mock_strategy: "{strategy}"      # framework|msw|manual|none
---
# Test Configuration

> 由 `$zch-test` 生成。供 exec/verify/tasks/quick 引用。
> 重新生成：`$zch-test --reset`

## Commands

| 用途 | 命令 | 超时 |
|------|------|------|
| 类型检查 | `{typecheck}` | 60s |
| Lint | `{lint}` | 60s |
| 全量测试 | `{test_runner}` | 120s |
| 构建 | `{build}` | 180s |

## Test File Conventions

- **命名**: {test_file_pattern}
- **位置**: {test_dir}
- **Mock**: {mock_strategy}

## Quality Gates

### Per-Task Gate（每个 task commit 前）
\`\`\`bash
{typecheck} 2>&1 | tail -20
\`\`\`

### Per-Wave Gate（每个 wave 完成后）
\`\`\`bash
{typecheck} 2>&1 | tail -30
{lint} 2>&1 | tail -30
{test_runner} 2>&1 | tail -30
\`\`\`

### Final Integration Gate（全部 wave 完成后）
\`\`\`bash
{typecheck}
{lint}
{build} 2>&1 | tail -30
{test_runner}
\`\`\`
```

### Monorepo 格式

```markdown
---
package_manager: "{pm}"
monorepo: true
orchestrator: "{turbo|nx|lerna|pnpm-scripts}"  # 编排工具
test_file_pattern: "{pattern}"
test_dir: "{dir}"
mock_strategy: "{strategy}"
---
# Test Configuration

> 由 `$zch-test` 生成。供 exec/verify/tasks/quick 引用。
> 重新生成：`$zch-test --reset`

## Modules

| 模块 | 路径 | 测试框架 | test | typecheck | lint | build |
|------|------|---------|------|-----------|------|-------|
| {name} | `{path}` | {fw} | `{cmd}` | `{cmd}` | `{cmd}` | `{cmd}` |

说明：
- 命令列填写**在该模块目录下执行的命令**（如 `pnpm test`）
- 无对应能力的填 `-`
- 仅列出有实际代码的模块（跳过纯配置包）

## Global Commands

全局命令通过编排工具运行，覆盖所有模块：

| 用途 | 命令 | 超时 |
|------|------|------|
| 全量测试 | `{turbo run test}` | 180s |
| 类型检查 | `{turbo run typecheck}` | 120s |
| Lint | `{turbo run lint}` | 120s |
| 构建 | `{turbo run build}` | 300s |

## Scoped Commands

按模块范围执行（exec/tasks 修改特定模块时使用）：

| 场景 | 命令模板 |
|------|---------|
| 单模块测试 | `{turbo run test --filter={module}}` |
| 单模块类型检查 | `{turbo run typecheck --filter={module}}` |
| 模块及其依赖 | `{turbo run test --filter={module}...}` |
| 受影响的模块 | `{turbo run test --filter=...[HEAD~1]}` |

说明：
- `{module}` 替换为 Modules 表中的模块名
- 命令模板根据实际编排工具调整（turbo/nx/pnpm --filter）

## Test File Conventions

- **命名**: {test_file_pattern}
- **位置**: {test_dir}
- **Mock**: {mock_strategy}

## Quality Gates

### Per-Task Gate（每个 task commit 前，仅检查受影响模块）
\`\`\`bash
{scoped_typecheck} 2>&1 | tail -20
\`\`\`

### Per-Wave Gate（每个 wave 完成后，检查受影响模块及依赖）
\`\`\`bash
{scoped_typecheck_with_deps} 2>&1 | tail -30
{scoped_lint_with_deps} 2>&1 | tail -30
{scoped_test_with_deps} 2>&1 | tail -30
\`\`\`

### Final Integration Gate（全部 wave 完成后，全局检查）
\`\`\`bash
{global_typecheck}
{global_lint}
{global_build} 2>&1 | tail -30
{global_test}
\`\`\`
```

注意（两种格式通用）：
- `{cmd}` 为 `none` 或 `-` 的行不写入 Quality Gates
- 所有命令必须从 Step 2 的检测结果或用户回答推导，不可凭空编造
- Monorepo Scoped Commands 中的模板需与实际编排工具语法一致

## Step 6：Git commit

```bash
# 如果 Step 3 搭建了测试框架，包含所有新增文件
git add docs/TEST.md
# 如有新增: vitest.config.ts / package.json 变更 / 示例测试文件等
git commit -m "chore: generate test configuration (TEST.md)"
# 如果同时搭建了框架: git commit -m "chore: setup test framework and generate TEST.md"
```

## Step 7：输出

非 monorepo：

```markdown
## 测试方案已生成

**文件:** `docs/TEST.md`

### 检测结果
- **包管理器:** {pm}
- **测试框架:** {framework}

### 验证命令
| 类型检查 | `{typecheck}` |
| Lint | `{lint}` |
| 测试 | `{test_runner}` |
| 构建 | `{build}` |
```

Monorepo：

```markdown
## 测试方案已生成

**文件:** `docs/TEST.md`

### 检测结果
- **包管理器:** {pm}
- **编排工具:** {orchestrator}
- **模块数:** {n} 个（{m} 个有测试）

### 模块概览
| 模块 | 测试 | Lint | TypeCheck |
|------|------|------|-----------|
| {name} | ✅ | ✅ | ✅ |
| {name} | ❌ | ✅ | ✅ |

### 全局命令
| 全量测试 | `{global_test}` |
| 单模块测试 | `{scoped_test_template}` |
```

通用结尾：

```markdown
### 下一步
- 后续 `$zch-exec`、`$zch-verify`、`$zch-quick --verify` 将自动使用此配置
- 修改配置：直接编辑 `docs/TEST.md`
- 重新检测：`$zch-test --reset`
```

</process>

<context>
用户输入: 当前用户请求参数
</context>

