---
page_type: policy
id: policy_anomaly_escalation
title: 异常升级规则
status: pending_review
owner: mvp_dual_review
risk_tier: high
ventures:
  - all
channels:
  - all
functions:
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
  - ../../wiki/06_Diagnostics/anomaly-alert-triage.md
evidence_status: partial
created_at: 2026-04-10
updated_at: 2026-04-10
last_reviewed_at: null
tags:
  - policy
  - mvp
rule_type: escalation_policy
exceptions:
  - suspected_data_issue_blocks_strong_escalation
review_cycle: weekly_sampling
version_notes: initial_mvp_seed
---

# 异常升级规则

## Current Seed Rule / 当前种子规则

- 异常升级前必须先完成分诊，不得把未确认信号直接升级为确定性问题。
- 涉及高优指标时，升级判断优先于低优指标异常。
- 证据不足时，应保留“待调查”状态，而不是给出过强的动作结论。

## Practical Meaning / 实际含义

- 先证伪假异常
- 再确认影响对象
- 再决定是否升级

## Review Notes / 审核说明

- 该页会直接影响 Agent 是否触发异常判断，因此属于高风险规则
- 真正的预警阈值和动作规范仍需从现有 prompt / RAG 中回填

## Version History / 版本历史

- 2026-04-10: seeded for MVP migration

