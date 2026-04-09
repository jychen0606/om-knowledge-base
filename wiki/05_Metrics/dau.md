---
page_type: metric
id: metric_dau
title: DAU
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
  - Daily Active Users
formula: pending_bi_definition
related_diagnostics:
  - diag_daily_report_priority_review
  - diag_anomaly_alert_triage
related_patterns: []
---

# DAU

## Definition / 定义

本页仅确认 `DAU` 是当前全局交付优先级中的最高优先指标之一；具体口径和计算方式仍待 BI 来源回填。

## MVP Role / 本轮 MVP 中的作用

- 日报分析优先解释 `DAU`
- 异常预警优先识别 `DAU` 方向的异常

## Backfill Needed / 待补内容

- BI 口径定义
- 使用中的 SQL 或看板来源
- 常见误读说明

