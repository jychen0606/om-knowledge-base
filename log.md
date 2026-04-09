# Governance Log

This file is append-only and records only high-signal governance events.

本文件不记录日常执行流水，只记录高信号的结构调整、规则变更、审核决定与冲突处理。

## Entry Format

```md
## [YYYY-MM-DD] action | short title
- actor:
- risk_tier:
- target_pages:
- review_state:
- summary:
- notes:
```

## [2026-04-10] bootstrap | initial wiki skeleton
- actor: codex
- risk_tier: medium
- target_pages: repository
- review_state: completed
- summary: created the first Obsidian-compatible wiki skeleton and template set
- notes: initial version before the function-centric v2 refactor

## [2026-04-10] restructure | function-centric architecture v2
- actor: codex
- risk_tier: high
- target_pages: AGENTS.md, index.md, wiki/, log.md
- review_state: pending_review
- summary: restructured the wiki around functions, scope layers, resource indexing, and governance gates
- notes: this entry records the architecture refactor, not business-rule approval

## [2026-04-10] mvp_seed | agent knowledge upgrade pilot package
- actor: codex
- risk_tier: medium
- target_pages: wiki/99_Meta/, wiki/01_Frameworks/, wiki/04_Functions/, wiki/05_Metrics/, wiki/06_Diagnostics/, wiki/08_Policies/, wiki/09_Runbooks/, wiki/10_Resources/, wiki/11_Cases/
- review_state: pending_review
- summary: added the MVP control docs, whitelist, migration checklist, and first-pass seed pages for daily reporting and anomaly alerting
- notes: business details remain partial until the builder and operator complete the dual review
