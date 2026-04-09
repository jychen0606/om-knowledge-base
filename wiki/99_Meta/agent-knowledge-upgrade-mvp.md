# Agent Knowledge Upgrade MVP

## Purpose / 目标

This MVP upgrades the knowledge carrier behind an already running agent.

本轮不是新建一个 Agent，也不是做自动知识回写，而是把目前散落在 prompt 和类似 RAG 中的知识平移到 Wiki 中，让现有 Agent 在不明显退化输出质量的前提下继续运行。

## Covered Functions / 本轮覆盖范围

In scope:

- `日报分析`
- `异常预警`

Out of scope for this phase:

- `预算调整`
- `选品`
- `素材制作`
- full alerting workflow implementation
- automatic wiki write-back

## MVP Goals / 成功目标

1. Knowledge for the two covered functions can be linked through the wiki architecture.
2. The existing agent can read the MVP subset instead of depending mainly on scattered prompt/RAG fragments.
3. Dual review by the builder and operator is enough to keep high-risk content under control.
4. Agent output quality does not obviously regress after the migration.

## Operating Model / 运行方式

- The current agent reads a whitelist subset only.
- The current agent does not automatically write back to the wiki.
- New knowledge still goes through human organization first.
- High-risk pages remain `pending_review` until the builder and operator approve them.

## MVP Content Package / 本轮最小内容包

- 1 framework page:
  - `global-delivery-priorities.md`
- 2 function pages:
  - `daily-reporting.md`
  - `anomaly-alerting.md`
- 3 seed metric pages:
  - `dau.md`
  - `biar.md`
  - `gmv.md`
- 2 seed diagnostic pages:
  - `daily-report-priority-review.md`
  - `anomaly-alert-triage.md`
- 2 seed policy pages:
  - `daily-report-output-policy.md`
  - `anomaly-escalation-policy.md`
- 2 runbook skeletons:
  - `daily-reporting-runbook.md`
  - `anomaly-alerting-runbook.md`
- 4 resource pages:
  - `daily-report-sql-index.md`
  - `anomaly-monitoring-dashboard-index.md`
  - `daily-report-format-spec.md`
  - `ops-system-entry-index.md`
- 2 case candidates:
  - `historical-daily-reporting-case-candidate.md`
  - `historical-anomaly-triage-case-candidate.md`

## Review Model / 审核模型

- Reviewers:
  - builder
  - operator
- The pair reviews page placement, evidence coverage, and whether the page can be used by the current agent.
- High-risk pages do not become `active` without this dual review.

## Read Contract / 读库契约

- The agent reads only the pages listed in [Agent MVP Read Whitelist](agent-mvp-read-whitelist.md).
- The agent should prefer `active` pages.
- `pending_review` pages may be used only as explicit reference material during migration, not as authoritative truth.
- Pages without `functions`, `ventures`, `channels`, `scope_layer`, `risk_tier`, or `evidence_status` are out of contract.

## Alarm Capability / 报警机制预留

Alerting is not fully implemented in this MVP, but this package reserves the right landing zones:

- anomaly-related diagnostics
- anomaly escalation policy
- dashboard and system resource indexes
- future alert runbook expansion

## Success Criteria / 验收标准

- The two functions can be traced through function -> framework/policy -> metric/diagnostic -> runbook/resource/case.
- The agent can switch from old prompt/RAG knowledge chunks to the wiki subset without obvious quality regression.
- The builder and operator can complete review with reasonable effort.
- New migration work no longer depends mainly on ad hoc prompt maintenance.

