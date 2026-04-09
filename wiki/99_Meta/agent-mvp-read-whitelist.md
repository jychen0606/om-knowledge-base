# Agent MVP Read Whitelist

This file defines the subset of pages the existing agent is allowed to read during the MVP migration.

本文件是本轮 MVP 的读库白名单。现有 Agent 不应直接读全库，而应只读这里列出的页面集合。

## Rules

- Read only the pages listed below
- Prefer `active` pages when available
- `pending_review` pages are migration references, not active truth
- Ignore pages outside this whitelist unless the whitelist is explicitly updated

## Function Hubs

- [Daily Reporting](../04_Functions/daily-reporting.md)
- [Anomaly Alerting](../04_Functions/anomaly-alerting.md)

## Frameworks

- [Global Delivery Priorities](../01_Frameworks/global-delivery-priorities.md)

## Metrics

- [DAU](../05_Metrics/dau.md)
- [BIAR](../05_Metrics/biar.md)
- [GMV](../05_Metrics/gmv.md)

## Diagnostics

- [Daily Report Priority Review](../06_Diagnostics/daily-report-priority-review.md)
- [Anomaly Alert Triage](../06_Diagnostics/anomaly-alert-triage.md)

## Policies

- [Daily Report Output Policy](../08_Policies/daily-report-output-policy.md)
- [Anomaly Escalation Policy](../08_Policies/anomaly-escalation-policy.md)

## Runbooks

- [Daily Reporting Runbook](../09_Runbooks/daily-reporting-runbook.md)
- [Anomaly Alerting Runbook](../09_Runbooks/anomaly-alerting-runbook.md)

## Resources

- [Daily Report SQL Index](../10_Resources/daily-report-sql-index.md)
- [Anomaly Monitoring Dashboard Index](../10_Resources/anomaly-monitoring-dashboard-index.md)
- [Daily Report Format Spec](../10_Resources/daily-report-format-spec.md)
- [Ops System Entry Index](../10_Resources/ops-system-entry-index.md)

## Cases

- [Historical Daily Reporting Case Candidate](../11_Cases/historical-daily-reporting-case-candidate.md)
- [Historical Anomaly Triage Case Candidate](../11_Cases/historical-anomaly-triage-case-candidate.md)

## Notes

- This whitelist intentionally excludes `budget_adjustment`, `product_selection`, and `creative_production`.
- It also excludes pages that are only templates, raw intake packets, or unrelated knowledge hubs.

