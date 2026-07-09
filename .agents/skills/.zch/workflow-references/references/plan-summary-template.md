# Per-Plan SUMMARY

每个 plan 执行完成后，orchestrator 将 executor 的输出写入 SUMMARY 文件：

**路径：** `/tasks/summaries/{feature-slug}-plan-{NN}.md`

```markdown
---
feature: <feature-slug>
plan: {NN}
wave: {N}
status: done | failed | blocked
completed: YYYY-MM-DD HH:MM
duration: {X}min
tasks_completed: {N}/{N}
test_cases_passed: {N}/{N}
---

# Plan {NN}: {name} — Summary

## 改动文件
| 操作 | 文件路径 | 行数 |
|------|---------|------|
| 新增 | {path} | {lines} |
| 修改 | {path} | +{added} -{removed} |

## 测试结果
| 维度 | 结果 |
|------|------|
| 本模块测试 | {X}/{Y} passed |
| 全量测试 | {X}/{Y} passed |
| typecheck | passed/failed |
| lint | passed/failed |

## 完成的 Tasks
| Task | Name | Commit | test_cases |
|------|------|--------|-----------|
| 1 | {name} | {hash} | {X}/{Y} passed |

## Deviations
- [R1-Bug] {description} — Task {N}, commit {hash}
或：None

## 失败详情（仅 status=failed 时）
- **失败用例**: {test case name}
- **错误信息**: {message}
- **已尝试**: {attempts}
- **疑似根因**: {analysis}

## Known Stubs
- {file}:{line} — {description}
或：None

## Key Decisions Made During Execution
- {decision description}
或：None
```

SUMMARY 用途：
- `$zch-verify` 读取 SUMMARY 了解执行历史
- `$zch-resume` 读取 SUMMARY 了解已完成的工作
- `$zch-next` 读取 SUMMARY 判断执行进度
