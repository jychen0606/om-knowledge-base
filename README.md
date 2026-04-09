# Operations Knowledge Hub

This repository is a function-centric knowledge hub for an outbound growth and advertising team.

本仓库不是按角色、系统或文档类型归档的资料库，而是一个面向业务动作的知识中枢：同一套内容既服务人类阅读，也服务后续 Agent 检索与执行。

## What This Repository Optimizes For

- Humans can quickly find the right knowledge by business function
- Agents can retrieve stable, structured context from the same pages
- Global rules, venture traits, channel traits, and execution resources stay separated but connected
- High-risk content cannot silently become team truth

## Core Model

- Function-first navigation
- Single source, dual view: one page serves both humans and agents
- Four scope layers: `global`, `venture`, `channel`, `execution`
- Optional cross-scope applicability through `ventures + channels`
- Governance gates for `low`, `medium`, and `high` risk content

## Start Here

- Open [index.md](index.md) for the main entry page
- Read [AGENTS.md](AGENTS.md) before adding or promoting any content
- Use templates under [wiki/99_Meta/templates/templates-home.md](wiki/99_Meta/templates/templates-home.md)
- Read [Agent Knowledge Upgrade MVP](wiki/99_Meta/agent-knowledge-upgrade-mvp.md) for the current pilot scope
- Record high-signal changes in [log.md](log.md)

## Repository Shape

```text
.
├── AGENTS.md
├── README.md
├── index.md
├── log.md
├── raw/
├── traces/
├── tools/
└── wiki/
    ├── 00_Overview/
    ├── 01_Frameworks/
    ├── 02_Ventures/
    ├── 03_Channels/
    ├── 04_Functions/
    ├── 05_Metrics/
    ├── 06_Diagnostics/
    ├── 07_Patterns/
    ├── 08_Policies/
    ├── 09_Runbooks/
    ├── 10_Resources/
    ├── 11_Cases/
    ├── 12_Glossary/
    └── 99_Meta/
```

## Content Principles

- Do not store personal execution fragments as canonical knowledge
- Keep resource pages as indexed summaries, not duplicated source systems
- Treat `case` pages as reusable, validated few-shot memory
- Keep `pending_review` content non-authoritative until approved
- Prefer stable pages with version history over repeated duplicate pages
