---
page_type: policy
id: policy_daily_report_output
title: 日报输出规则
status: pending_review
owner: mvp_dual_review
risk_tier: high
ventures:
  - all
channels:
  - all
functions:
  - daily_reporting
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
  - ../../wiki/01_Frameworks/global-delivery-priorities.md
evidence_status: partial
created_at: 2026-04-10
updated_at: 2026-04-10
last_reviewed_at: null
tags:
  - policy
  - mvp
rule_type: output_policy
exceptions:
  - explicit_future_exception_after_dual_review
review_cycle: weekly_sampling
version_notes: initial_mvp_seed
---

# 日报输出规则

## Current Seed Rule / 当前种子规则

- 日报应优先围绕 `DAU -> BIAR -> GMV` 的顺序组织结论。
- 当高优指标与低优指标信号冲突时，必须先解释高优指标。
- 需要 venture 或 channel 解释时，应明确标注适用范围，不得默认全局化。

## What This Policy Is Not / 这条规则不代表什么

- 它不是最终版日报模版
- 它没有定义所有阈值
- 它不替代具体 SQL 或看板资源

## Review Notes / 审核说明

- 该页会影响 Agent 输出顺序，因此属于高风险
- 双人审核完成前不得作为 `active` 真理页使用

## Version History / 版本历史

- 2026-04-10: seeded from known MVP inputs

