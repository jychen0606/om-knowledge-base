---
page_type: diagnostic
id: diag_anomaly_alert_triage
title: 异常预警分诊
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
  - ../99_Meta/agent-knowledge-migration-checklist.md
evidence_status: partial
created_at: 2026-04-10
updated_at: 2026-04-10
last_reviewed_at: null
tags:
  - diagnostic
  - mvp
topic: anomaly_alert_triage
trigger:
  metric: priority_metric_or_supporting_signal
  rule: investigate_anomaly_before_recommending_action
required_inputs:
  - anomaly_signal
  - data_freshness_check
  - venture_context
  - channel_context
  - supporting_metrics
steps:
  - order: 1
    check: confirm_the_signal_is_real
  - order: 2
    check: identify_which_priority_metric_is_impacted
  - order: 3
    check: scope_the_issue_by_venture_and_channel
  - order: 4
    check: decide_if_escalation_or_observation_is_needed
possible_patterns: []
priority: high
---

# 异常预警分诊

## Trigger / 触发条件

当核心指标或其支撑信号出现异常时，先分诊，再决定是否升级为预警或建议动作。

## Standard Checks / 标准检查

1. 先确认是不是数据延迟、口径变化或系统问题导致的假异常。
2. 判断影响的是 `DAU`、`BIAR`、`GMV` 中的哪一类优先指标。
3. 结合 venture 与 channel 解释上下文，不直接做全局泛化。
4. 证据不足时先标记为待调查，而不是输出强结论。

## Escalation Decision / 升级判断

- 高优指标受影响且证据充分：可进入升级判断
- 证据不足：只保留观察或 `pending_review`
- 仅低优信号异常：必须显式说明为什么不升级

## Backfill Needed / 待补内容

- 当前 Agent 使用的异常信号列表
- 当前预警文案或升级动作模板

