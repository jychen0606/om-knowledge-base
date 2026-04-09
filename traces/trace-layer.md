# Trace Layer

`traces/` stores high-signal review, validation, and debug artifacts.

`traces/` 不是日常流水日志区，而是少量保留高价值治理痕迹和调试证据的边层。

## Folders

- `governance_reviews/`
- `debug_runs/`
- `validation/`

## Allowed

- Review records for high-risk changes
- Validation evidence for promotion decisions
- Debug context that explains why an agent or rule failed

## Not Allowed

- Routine operator actions
- Per-click or per-adjustment logs
- Raw source archives duplicated from `raw/`

## Retention Rule

If a trace does not help explain a review decision, a validation result, or a reusable failure pattern, it should not live here.

