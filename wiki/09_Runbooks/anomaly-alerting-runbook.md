---
page_type: runbook
id: runbook_anomaly_alerting
title: 异常预警执行骨架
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
  - ../../wiki/06_Diagnostics/anomaly-alert-triage.md
evidence_status: partial
created_at: 2026-04-10
updated_at: 2026-04-10
last_reviewed_at: null
tags:
  - runbook
  - mvp
trigger: anomaly_signal_detected
prerequisites:
  - alert_signal_available
  - supporting_metrics_available
systems_used:
  - resource_anomaly_monitoring_dashboard_index
  - resource_ops_system_entry_index
success_checks:
  - signal_validated
  - escalation_state_explicit
---

# 异常预警执行骨架

## Preconditions / 前置条件

- 异常信号存在
- 支撑数据和上下文可访问

## Steps / 操作步骤

1. 确认异常信号是否真实存在，而非数据问题。
2. 判断受影响的是哪类高优或低优指标。
3. 结合 venture 与 channel 上下文判断影响范围。
4. 根据证据决定：升级、继续观察、还是标记待调查。

## Output Checks / 输出检查

- 是否把证据不足的内容降级处理
- 是否显式说明升级状态
- 是否引用了正确资源入口

## Backfill Needed / 待补内容

- 当前 Agent 的异常输入格式
- 当前预警触发条件与动作模板

