# AGENTS.md

This file defines how humans and agents should maintain this knowledge hub.

本文件是整个知识系统的协议中心，负责定义页面 schema、治理门禁、升级条件、查询顺序与审核制度。

## 1. Purpose / 目标

- Organize team knowledge around business functions, not role silos or document types
- Keep one source of truth that is readable by humans and parsable by agents
- Separate scope layers so local heuristics do not overwrite global priorities
- Prevent unsupported claims from becoming active team truth

## 2. Navigation Model / 导航模型

The primary navigation entry is the business function.

一级导航按业务动作组织，例如预算调整、异常预警、选品、素材制作、日报分析。

All knowledge should be understood through two orthogonal axes:

- **Function axis**: what job or decision this page supports
- **Scope axis**: where the rule or knowledge applies

Supported scope layers:

- `global`
- `venture`
- `channel`
- `execution`
- `cross_scope`

`cross_scope` is used when the page only makes sense under a specific `venture + channel` combination.

## 3. Repository Layout / 仓库结构

### `raw/`

Source inputs and manually prepared intake packets.

- `chat_ingests/`
- `meeting_notes/`
- `sql_exports/`
- `external_docs/`
- `assets/`
- `intake_packets/`

Rules:

- Raw content is not canonical knowledge
- Do not rewrite the meaning of original source material
- Intake packets may be structured, but they still require review before entering the wiki

### `wiki/`

Curated knowledge and navigation artifacts.

- `01_Frameworks/` for global frameworks and decision hierarchies
- `02_Ventures/` for venture profile hubs and venture-specific context
- `03_Channels/` for channel profile hubs and channel-specific context
- `04_Functions/` for function hubs and primary retrieval entry points
- `05_Metrics/` for metric definitions
- `06_Diagnostics/` for repeatable investigation paths
- `07_Patterns/` for recurring interpretations
- `08_Policies/` for explicit team rules and exceptions
- `09_Runbooks/` for operational procedures
- `10_Resources/` for indexed summaries of SQL, dashboards, APIs, SOPs, PRDs, and technical notes
- `11_Cases/` for validated reusable cases
- `12_Glossary/` for normalized terms
- `99_Meta/` for templates and maintenance docs

### `traces/`

High-signal governance and validation traces only.

- `governance_reviews/`
- `debug_runs/`
- `validation/`

Rules:

- No personal execution logs
- No routine activity dumps
- Keep only review artifacts, high-value debugging context, and validation evidence

### `tools/`

Future automation helpers for ingest, retrieval, lint, and checks.

In this phase, tools remain placeholders and must not be treated as production logic.

## 4. Governance Roles / 治理角色

Roles are governance metadata, not directory boundaries.

Supported contributor role labels:

- `optimizer`
- `pm`
- `engineer`
- `bi`

Operational governance roles:

- `contributor`: provides content or structured drafts
- `reviewer`: checks evidence, scope, and placement
- `approver`: decides whether content can become team truth

Approval rule:

- Final approval belongs to the `function owner`
- Cross-functional pages may involve many reviewers, but they still need one accountable approver
- Do not treat multi-reviewer participation as implicit approval

## 5. Canonical Page Types / 核心页面类型

Core page types:

- `framework`
- `function`
- `resource`
- `runbook`
- `metric`
- `diagnostic`
- `pattern`
- `policy`
- `case`
- `glossary`

Support page types:

- `overview`
- `meta`

## 6. Base Frontmatter Contract / 通用结构化字段

Every core page must include:

```yaml
page_type:
id:
title:
status:
owner:
risk_tier:
ventures: []
channels: []
functions: []
scope_layer:
contributor_roles: []
reviewers: []
approver:
evidence_sources: []
evidence_status:
created_at:
updated_at:
last_reviewed_at:
tags: []
```

Supported values:

- `status`: `draft`, `pending_review`, `active`, `deprecated`, `archived`
- `risk_tier`: `low`, `medium`, `high`
- `scope_layer`: `global`, `venture`, `channel`, `execution`, `cross_scope`
- `evidence_status`: `not_applicable`, `missing`, `partial`, `sufficient`

Applicability rules:

- Use `ventures: [all]` if the page applies to every venture
- Use `channels: [all]` if the page applies to every channel
- Use explicit venture or channel slugs when the scope is narrower
- Use both `ventures` and `channels` to represent cross-scope knowledge

## 7. Type-Specific Required Fields / 各页面类型补充字段

- `framework`: `objective_type`, `precedence_order`, `related_metrics`
- `function`: `function_type`, `primary_goal`, `related_frameworks`
- `resource`: `resource_type`, `source_link`, `summary_scope`, `validation_status`
- `runbook`: `trigger`, `prerequisites`, `systems_used`, `success_checks`
- `metric`: `aliases`, `formula`, `related_diagnostics`, `related_patterns`
- `diagnostic`: `topic`, `trigger`, `required_inputs`, `steps`, `possible_patterns`, `priority`
- `pattern`: `signals`, `anti_signals`, `recommended_actions`, `promotion_requirements`
- `policy`: `rule_type`, `exceptions`, `review_cycle`, `version_notes`
- `case`: `related_metrics`, `related_diagnostics`, `matched_patterns`, `validation_status`, `case_outcome`
- `glossary`: `aliases`, `definition_scope`, `related_terms`

`case` pages are reusable, validated few-shot memory. They are not personal logs and not a substitute for raw history.

## 8. Intake Flow / 入库流程

The default intake flow is:

1. Human organizes source material offline
2. Human or agent submits a structured draft
3. Reviewer checks placement, evidence, and scope
4. Approver decides whether the page can enter the canonical layer

Rules:

- Do not feed raw material directly into active pages
- Do not auto-promote any high-risk content
- Use intake packets when humans want to pre-structure complex source material

## 9. Risk Gates / 风险门禁

### `low`

Examples:

- Resource indexes
- Dashboard paths
- API or system entry references
- Lightweight source summaries

Allowed behavior:

- May be auto-drafted
- Reviewed by sampling

### `medium`

Examples:

- Runbooks
- Cases
- Diagnostic drafts

Allowed behavior:

- Model may draft
- Reviewer must approve before the page becomes canonical

### `high`

Examples:

- Framework changes
- Policy creation or promotion
- Pattern promotion
- Threshold or priority changes

Allowed behavior:

- Must not auto-activate
- Requires explicit human approval

## 10. Anti-Hallucination Gates / 反幻觉机制

Do not rely on a prompt like "do not hallucinate." Enforce gates.

The review chain must check:

1. Does the page cite evidence?
2. Does the evidence support the claim?
3. Is the scope correctly bounded?
4. Is the page placed in the right layer and page type?

Downgrade rules when evidence is weak:

- Do not turn a weak claim into `active`
- Downgrade unsupported rules to `pending_review`
- Downgrade unsupported generalizations to `case`, `resource`, or intake material
- A single case must not become a pattern or policy

## 11. Resource Handling / 资源页规则

Resource pages are not mirrors of source systems.

They should contain:

- What the source is
- When to use it
- How to access it
- Why it matters to a function
- Known limits or freshness risks

They should not contain:

- Full copied PRDs
- Full copied technical solutions
- Full copied SQL output
- Entire dashboard documentation copied verbatim

Preferred model:

- indexed summary + original link + usage context

## 12. Versioning / 版本策略

- Keep one stable page per durable knowledge object
- Record change history inside the page instead of opening a new page for every update
- High-risk edits must explain the reason, scope, reviewer path, and change date

## 13. Query Priority / 检索优先级

When an agent or human works on a function, read in this order:

1. Target `function` page
2. Active `framework` and active global `policy`
3. Relevant venture hubs or venture-scoped pages
4. Relevant channel hubs or channel-scoped pages
5. Relevant `venture + channel` cross-scope pages
6. Related `metric`, `diagnostic`, and `pattern`
7. Validated `case`
8. `runbook` and `resource`

## 14. Logging and Trace Rules / 日志与轨迹规则

- `log.md` is a governance log, not an activity stream
- Record only high-signal changes, approvals, conflicts, and review decisions
- Keep debug or validation traces only when they teach something reusable or explain a governance decision

## 15. Lint Expectations / 未来 lint 目标

Future lint and validation checks should flag:

- Missing base fields
- Missing type-specific fields
- Invalid `scope_layer`, `risk_tier`, `status`, or `evidence_status`
- High-risk pages without reviewers or approver
- `active` pages with `evidence_status: missing`
- Cases without validation state
- Broken links to functions, resources, or source paths
- Resources with stale or missing source links

## 16. Current MVP Rollout / 当前 MVP 读库范围

The current rollout is a controlled migration for an existing agent. It is not a full-hub rollout.

当前仅对一个已运行 Agent 做受控迁移，不代表整个知识库已开放给所有 Agent 使用。

Current MVP rules:

- Covered functions: `daily_reporting`, `anomaly_alerting`
- Out of scope for this phase: `budget_adjustment`, `product_selection`, `creative_production`
- The existing agent reads a whitelist subset only
- No automatic wiki write-back in this phase
- Dual human review is required before high-risk pages become `active`

Reference docs:

- [Agent Knowledge Upgrade MVP](wiki/99_Meta/agent-knowledge-upgrade-mvp.md)
- [Agent MVP Read Whitelist](wiki/99_Meta/agent-mvp-read-whitelist.md)
- [Agent Knowledge Migration Checklist](wiki/99_Meta/agent-knowledge-migration-checklist.md)
