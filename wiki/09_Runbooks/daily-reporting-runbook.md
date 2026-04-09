---
page_type: runbook
id: runbook_daily_reporting
title: 日报分析执行骨架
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
  - ../../wiki/99_Meta/agent-knowledge-upgrade-mvp.md
evidence_status: partial
created_at: 2026-04-10
updated_at: 2026-04-10
last_reviewed_at: null
tags:
  - runbook
  - mvp
trigger: morning_daily_review
prerequisites:
  - daily_data_ready
  - reporting_resources_available
systems_used:
  - resource_daily_report_sql_index
  - resource_daily_report_format_spec
success_checks:
  - output_follows_global_priority_order
  - claims_link_back_to_sources
---

# 日报分析执行骨架

## Preconditions / 前置条件

- 数据源已刷新
- 使用中的 SQL、看板或报表规范已可访问

## Steps / 操作步骤

1. 先收集日报输入所需的数据与资源。
2. 按 `DAU -> BIAR -> GMV` 的顺序组织核心结论。
3. 对重要变化补充 venture 或 channel 解释。
4. 对证据不足的推测显式降级，不写成确定性结论。

## Output Checks / 输出检查

- 是否遵守全局优先级
- 是否引用了正确资源
- 是否混入了非 MVP 白名单内容

## Backfill Needed / 待补内容

- 现有 Agent 真正的日报输入格式
- 现有输出模版

