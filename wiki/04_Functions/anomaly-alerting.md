---
page_type: function
id: function_anomaly_alerting
title: 异常预警
status: pending_review
owner: mvp_dual_review
risk_tier: medium
ventures:
  - all
channels:
  - all
functions:
  - anomaly_alerting
scope_layer: execution
contributor_roles:
  - optimizer
  - bi
reviewers:
  - builder_owner
  - operator_owner
approver: mvp_dual_review
evidence_sources:
  - ../../raw/intake_packets/agent-mvp-input-packet.md
  - ../99_Meta/agent-knowledge-upgrade-mvp.md
evidence_status: not_applicable
created_at: 2026-04-10
updated_at: 2026-04-10
last_reviewed_at: null
tags:
  - function
function_type: business_action
primary_goal: detect_and_triage_priority_anomalies_early
related_frameworks:
  - framework_global_priorities
---

# 异常预警

## Use This Hub When / 何时从这里开始

当团队需要定义预警阈值、解释异常、或者决定是否升级处理时，从这里进入。

## What This Hub Should Eventually Connect / 最终应连接什么

- global success priority
- venture and channel anomaly context
- metrics and alert definitions
- diagnostics for triage
- policies for escalation
- resources for dashboards and SQL

## Current Links / 当前入口

- [Global Delivery Priorities](../01_Frameworks/global-delivery-priorities.md)
- [DAU](../05_Metrics/dau.md)
- [BIAR](../05_Metrics/biar.md)
- [GMV](../05_Metrics/gmv.md)
- [Anomaly Alert Triage](../06_Diagnostics/anomaly-alert-triage.md)
- [Anomaly Escalation Policy](../08_Policies/anomaly-escalation-policy.md)
- [Anomaly Alerting Runbook](../09_Runbooks/anomaly-alerting-runbook.md)
- [Anomaly Monitoring Dashboard Index](../10_Resources/anomaly-monitoring-dashboard-index.md)
- [Ops System Entry Index](../10_Resources/ops-system-entry-index.md)
- [Historical Anomaly Triage Case Candidate](../11_Cases/historical-anomaly-triage-case-candidate.md)
