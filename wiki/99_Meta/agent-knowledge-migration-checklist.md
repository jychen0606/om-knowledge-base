# Agent Knowledge Migration Checklist

This document tracks how existing prompt and RAG-like knowledge should map into the wiki.

本文件是迁移台账，不是业务规则页。它的作用是把旧知识来源逐条映射到目标 Wiki 页面，避免迁移过程中丢知识或重复写。

| Current knowledge source | Knowledge type | Target function | Target page type | Target page | Current status |
| --- | --- | --- | --- | --- | --- |
| Existing global priority statement (`DAU > BIAR > GMV`) | global decision rule | daily_reporting, anomaly_alerting | framework | `wiki/01_Frameworks/global-delivery-priorities.md` | seeded |
| Existing daily report output logic in prompt | output rule | daily_reporting | policy | `wiki/08_Policies/daily-report-output-policy.md` | pending extraction |
| Existing anomaly escalation logic in prompt | escalation rule | anomaly_alerting | policy | `wiki/08_Policies/anomaly-escalation-policy.md` | pending extraction |
| Existing daily report metric explanations | metric definition | daily_reporting | metric | `wiki/05_Metrics/dau.md`, `biar.md`, `gmv.md` | pending manual fill |
| Existing anomaly triage sequence | diagnostic path | anomaly_alerting | diagnostic | `wiki/06_Diagnostics/anomaly-alert-triage.md` | pending extraction |
| Existing daily review sequence | diagnostic path | daily_reporting | diagnostic | `wiki/06_Diagnostics/daily-report-priority-review.md` | pending extraction |
| Existing daily report SQL set | SQL resource | daily_reporting | resource | `wiki/10_Resources/daily-report-sql-index.md` | pending source links |
| Existing anomaly monitoring dashboards | dashboard resource | anomaly_alerting | resource | `wiki/10_Resources/anomaly-monitoring-dashboard-index.md` | pending source links |
| Existing report output format | report spec | daily_reporting | resource | `wiki/10_Resources/daily-report-format-spec.md` | pending source links |
| Existing internal system paths used by the agent or operator | system resource | anomaly_alerting, daily_reporting | resource | `wiki/10_Resources/ops-system-entry-index.md` | pending source links |
| Historical daily report example | reusable example | daily_reporting | case | `wiki/11_Cases/historical-daily-reporting-case-candidate.md` | awaiting validated sample |
| Historical anomaly example | reusable example | anomaly_alerting | case | `wiki/11_Cases/historical-anomaly-triage-case-candidate.md` | awaiting validated sample |
| Same-day adjustment recommendation logic | future adjacent function logic | budget_adjustment | runbook/policy | not in current MVP | deferred |
| Future alerting mechanism details | future expansion | anomaly_alerting | runbook/resource/policy | not in current MVP | deferred |

## Migration Notes

- `seeded` means the target page exists but still needs review or content backfill.
- `pending extraction` means the source exists in prompt/RAG but has not been rewritten into structured wiki language yet.
- `awaiting validated sample` means the page should not be promoted until a real historical case is provided and checked.
- `deferred` means the knowledge is intentionally left out of this MVP.

