---
page_type: framework
id: framework_global_delivery_priorities
title: 全局交付优先级
status: pending_review
owner: mvp_dual_review
risk_tier: high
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
  - framework
  - mvp
objective_type: delivery_priority
precedence_order:
  - dau
  - biar
  - gmv
related_metrics:
  - metric_dau
  - metric_biar
  - metric_gmv
---

# 全局交付优先级

## Current Confirmed Rule / 当前已确认规则

在跨渠道的统一交付目标中，绝对值优先级按以下顺序判断：

1. `DAU`
2. `BIAR`
3. `GMV`

## Why This Page Exists / 为什么先有这一页

这条优先级已经被明确提到，并且会直接影响：

- 日报的叙事顺序
- 异常预警的优先级排序
- 后续 Agent 在冲突信号之间如何做解释

## MVP Use / 本轮 MVP 用法

- `日报分析` 必须先按这个顺序组织结论
- `异常预警` 必须先判断高优指标是否受到影响
- 若出现提升低优指标但伤害高优指标的建议，必须显式标注冲突

## Evidence and Review / 证据与审核

- 当前证据来自架构讨论与 MVP 输入包
- 该页为高风险规则，双人审核前不得视为 `active`

## Version History / 版本历史

- 2026-04-10: first seeded from architecture discussion

