# Agent MVP Input Packet

This intake packet summarizes the facts already established during the architecture and MVP discussions.

本 intake packet 不是业务真理页，只是把当前已确认的信息整理出来，作为后续种子页的证据来源和迁移上下文。

## Confirmed Facts

- There is an existing business agent already in use.
- The existing agent currently supports:
  - morning daily review / `日报分析`
  - same-day adjustment recommendations / `当天调整推荐`
- An alerting capability is expected to be added later.
- The current MVP migration only covers:
  - `日报分析`
  - `异常预警`
- The goal of this MVP is to migrate knowledge from prompt and RAG-like storage into this wiki without degrading agent output quality.
- The current migration mode is read-only from the wiki:
  - the agent may read wiki pages
  - the agent does not automatically write knowledge back to the wiki in this phase
- The review model for this MVP is dual review:
  - builder
  - operator
- A global delivery priority has already been stated:
  - `DAU > BIAR > GMV`

## Known Knowledge Sources To Migrate

- Existing prompt context used by the agent
- Existing RAG-like knowledge store
- Historical daily report examples
- Historical anomaly handling examples
- SQL used for reporting and analysis
- Dashboard and system entry paths
- Reporting format and operational norms

## MVP Constraints

- Do not open a new repo
- Do not expand scope to every function
- Do not treat unreviewed pages as active truth
- Do not copy full external or internal documents into wiki resource pages

## Open Backfill Items

- Paste or summarize the actual prompt fragments currently used by the agent
- List the real SQL entries currently used in daily reporting
- List the real dashboards and system links used in anomaly handling
- Provide at least one historical daily reporting example
- Provide at least one historical anomaly example

