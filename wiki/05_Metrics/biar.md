---
page_type: metric
id: metric_biar
title: BIAR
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
  - BIAR
formula: pending_bi_definition
related_diagnostics:
  - diag_daily_report_priority_review
  - diag_anomaly_alert_triage
related_patterns: []
---

# BIAR

## Definition / 定义

本页确认 `BIAR` 属于当前全局交付优先级中的第二优先级指标；具体定义与计算口径仍待回填。

## MVP Role / 本轮 MVP 中的作用

- 日报分析在 `DAU` 之后解释 `BIAR`
- 异常预警在 `DAU` 之后判断 `BIAR` 的异常风险

## Backfill Needed / 待补内容

- BIAR 的正式定义
- 对应 SQL / dashboard 入口
- 与其他指标的边界关系

