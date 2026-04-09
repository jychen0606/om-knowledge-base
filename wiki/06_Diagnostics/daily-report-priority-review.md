---
page_type: diagnostic
id: diag_daily_report_priority_review
title: 日报优先级复核
status: pending_review
owner: mvp_dual_review
risk_tier: medium
ventures:
  - all
channels:
  - all
functions:
  - daily_reporting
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
  - ../99_Meta/agent-knowledge-migration-checklist.md
evidence_status: partial
created_at: 2026-04-10
updated_at: 2026-04-10
last_reviewed_at: null
tags:
  - diagnostic
  - mvp
topic: daily_reporting_priority_review
trigger:
  metric: daily_report_generated
  rule: review_daily_output_in_global_priority_order
required_inputs:
  - metric_dau
  - metric_biar
  - metric_gmv
  - venture_context
  - channel_context
steps:
  - order: 1
    check: verify_data_freshness_and_report_scope
  - order: 2
    check: explain_dau_before_lower_priority_metrics
  - order: 3
    check: explain_biar_after_dau
  - order: 4
    check: explain_gmv_after_higher_priority_metrics
possible_patterns: []
priority: high
---

# 日报优先级复核

## Trigger / 触发条件

当日报生成后，需要确认输出是否按当前统一优先级解释业务结果。

## Standard Checks / 标准检查

1. 确认日报基于最新有效数据，而不是旧缓存或混乱口径。
2. 先解释 `DAU`，再判断 `BIAR`，最后才是 `GMV`。
3. 如果某个低优指标改善但高优指标受损，必须显式写出冲突。
4. 如果结论需要 venture 或 channel 解释，必须标注适用范围。

## Evidence Requirements / 证据要求

- 指标说明应链接到实际 SQL、看板或已确认口径页
- 不允许把未确认的推测写成日报结论

## Backfill Needed / 待补内容

- 当前 Agent 真实的日报输出顺序
- 运营正在使用的解释模版

