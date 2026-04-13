# Operations Knowledge Hub

这是一个面向投放与增长团队的知识中枢仓库。

它不是传统的资料归档仓库，也不是只给 Agent 使用的知识库，而是一套同时服务业务同学和 Agent 的结构化知识系统。它的目标，是把散落在经验、SQL、看板、后台系统、历史文档和 prompt 中的高价值信息，逐步沉淀成可查找、可复用、可审核的团队知识。

## 为什么要做这件事

在投放业务里，知识往往分散在很多地方：

- 有些在人的经验里
- 有些在日报和复盘里
- 有些在 SQL、看板和后台系统里
- 有些在历史文档、PRD 或 prompt 里

这些信息本身很有价值，但通常不容易稳定复用。结果就是：

- 新同学不知道去哪里找
- 同一个问题会被重复解释很多次
- 局部经验容易被误当成通用规则
- Agent 很难稳定接业务，只能长期依赖零散 prompt

这个仓库的目的，不是把所有资料搬进来，而是把真正值得长期复用的内容，沉淀为一套结构清晰、边界明确的知识层。

## 核心设计思路

这套知识库有三个核心原则：

### 1. 按业务动作组织，而不是按角色或文档类型组织

这里的主入口不是“优化师 / 产品 / 工程 / BI”，也不是“PRD / SQL / SOP / 技术方案”，而是具体的业务动作，也就是 `function`。

例如：

- `daily_reporting`
- `anomaly_alerting`
- `budget_adjustment`
- `product_selection`
- `creative_production`

因为对业务同学来说，最自然的问题不是“我要找一份什么类型的文档”，而是“我现在要做什么事”。

### 2. 同一套内容同时服务人和 Agent

这套库不是分成两套：

- 一套给人看
- 一套给 Agent 读

我们的设计是单源双视图。也就是说，同一页内容既要让人读得懂，也要让 Agent 能按结构稳定解析。这样可以减少知识分裂，也能降低维护成本。

### 3. 知识必须分层

投放业务里的知识不是一个层级的。这里会明确区分：

- `global`：全局规则和统一优先级
- `venture`：venture 特性
- `channel`：渠道特性
- `execution`：执行流程和资源支持
- `cross_scope`：只在特定 `venture + channel` 组合下成立的知识

这样做是为了避免把局部经验误写成团队真理。

## 仓库结构怎么理解

这个仓库主要分成四层：

- `raw/`：原始输入层，放会议纪要、prompt 片段、历史资料、SQL 说明等
- `wiki/`：主知识层，放结构化知识和导航页
- `traces/`：高价值审核、验证和调试痕迹
- `tools/`：未来自动化工具的占位层

其中 `wiki/` 是核心，主要包括：

- `01_Frameworks/`：全局框架和顶层规则
- `04_Functions/`：主入口，按业务动作组织
- `05_Metrics/` 到 `11_Cases/`：指标、排查、规则、流程、资源、案例
- `99_Meta/`：模板、协议和维护文档

## 人和 Agent 分别怎么使用这套库

### 对人来说

最简单的用法是：

1. 从 `index.md` 或 function 页进入
2. 找到自己现在要做的业务动作
3. 顺着页面去看对应的：
   - framework
   - metric
   - diagnostic
   - policy
   - runbook
   - resource
   - case

### 对 Agent 来说

Agent 不需要“学会这个仓库”，而是按协议读取它。

理想路径是：

1. 先确定当前 function
2. 读取对应 function hub
3. 再读相关 `framework` 和 `policy`
4. 再补充 `metric`、`diagnostic`、`case`
5. 最后再读 `runbook` 和 `resource`

这比长期依赖零散 prompt 更稳定，也更容易审核和维护。

## 内容如何进入知识库

MVP 阶段不采用“让模型直接写 wiki”的方式，而是走这条路径：

`raw -> 结构化抽取 -> 草稿 -> 人工审核 -> wiki`

也就是说：

- 原始资料先进入 `raw/`
- Agent 负责按 schema 做结构化整理
- 生成 `intake packet` 或 `draft page`
- 人工审核后，再决定是否进入正式知识层

核心原则是：

**Agent 可以帮忙整理，但不能自己决定真理。**

高风险内容，例如：

- `framework`
- `policy`
- `pattern`

必须经过人工审核后，才能被视为生效规则。

## 当前 MVP

当前试点只覆盖两个 function：

- `日报分析`
- `异常预警`

这轮 MVP 的目标不是把整套知识库一次性补齐，而是先验证一件事：

能不能把现有 Agent 背后的知识，从 prompt / RAG 平移到这套 wiki 中，同时尽量不影响它当前的输出质量。

## 建议阅读顺序

如果你第一次接触这个仓库，建议按下面顺序看：

1. `index.md`
2. `wiki/04_Functions/functions-home.md`
3. `wiki/04_Functions/daily-reporting.md`
4. `wiki/04_Functions/anomaly-alerting.md`
5. `AGENTS.md`

如果你要参与补内容，再继续看：

6. `wiki/99_Meta/templates/templates-home.md`
7. `log.md`

## 一句话总结

这不是一个单纯“存文档”的仓库，而是一套围绕业务动作组织、同时服务人和 Agent、并且带审核机制的团队知识系统。
