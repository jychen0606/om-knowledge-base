---
page_type: diagnostic
id: diag_example
title: 示例排查路径
status: pending_review
owner: function_owner
risk_tier: medium
ventures:
  - all
channels:
  - all
functions:
  - example_function
scope_layer: execution
contributor_roles:
  - optimizer
  - bi
reviewers:
  - ops_lead
approver: function_owner
evidence_sources: []
evidence_status: partial
created_at: YYYY-MM-DD
updated_at: YYYY-MM-DD
last_reviewed_at: null
tags:
  - diagnostic
topic: example_topic
trigger:
  metric: metric_example
  rule: example_rule
required_inputs:
  - input_a
  - input_b
steps:
  - order: 1
    check: first_check
  - order: 2
    check: second_check
possible_patterns:
  - pattern_example
priority: medium
---

# 示例排查路径

## Trigger / 触发条件

说明何时调用这个 diagnostic。

## Required Inputs / 必要输入

- 

## Investigation Steps / 排查步骤

1. 
2. 

## Evidence Requirements / 证据要求

- 

## Failure Modes / 常见错误

- 

