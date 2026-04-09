---
page_type: metric
id: metric_gmv
title: GMV
status: pending_review
owner: mvp_dual_review
risk_tier: medium
ventures:
  - all
channels:
  - all
functions:
  - daily_reporting
  - anomaly_alerting
scope_layer: global
contributor_roles:
  - optimizer
  - bi
reviewers:
  - builder_owner
  - operator_owner
approver: mvp_dual_review
evidence_sources:
  - ../../raw/intake_packets/agent-mvp-input-packet.md
evidence_status: partial
created_at: 2026-04-10
updated_at: 2026-04-10
last_reviewed_at: null
tags:
  - metric
  - mvp
aliases:
  - Gross Merchandise Value
formula: pending_bi_definition
related_diagnostics:
  - diag_daily_report_priority_review
  - diag_anomaly_alert_triage
related_patterns: []
---

# GMV

## Definition / 定义

本页确认 `GMV` 在当前全局交付优先级中位于 `DAU` 和 `BIAR` 之后；其正式口径仍待来源回填。

## MVP Role / 本轮 MVP 中的作用

- 日报分析在高优指标之后解释 `GMV`
- 异常预警在确认高优指标影响后，再评估 `GMV` 变化的意义

## Backfill Needed / 待补内容

- 正式定义
- 指标边界
- 已使用的数据来源

