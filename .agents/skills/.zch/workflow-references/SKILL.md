---
name: zch-workflow-references
description: "Shared templates, scoring guides, XML task format, context manifests, and prompt references for the ZCH Codex workflow skills. Use when a ZCH skill tells Codex to read a shared reference file."
---

# ZCH Workflow References

Use this skill as the shared resource bundle for the ZCH Codex workflow skills.

- Command skills live in sibling folders named `zch-*`.
- Reference files live in `references/` in this skill folder.
- When a command skill asks for `./references/<file>`, read `.agents/skills/.zch/workflow-references/references/<file>` from the project root.
- The files were adapted from legacy Claude command references: `/zch:*` became `$zch-*`, Claude wording became Codex wording, and `CLAUDE.md` became `AGENTS.md`.

## Available References

- `context-manifests.md`
- `context-template.md`
- `executor-prompt.md`
- `plan-summary-template.md`
- `prd-scoring.md`
- `prd-split-rules.md`
- `prd-template.md`
- `task-xml-format.md`
- `tech-scoring.md`
- `tech-summary-template.md`
- `ux-page-template.md`
- `ux-template.md`
