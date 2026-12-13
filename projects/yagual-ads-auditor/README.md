# Yagual Ads Auditor

**An agent that lets Claude query Google Ads data through a set of read-only tools, so that reviewing advertising accounts starts from the data instead of from manual navigation.**

Evidence: **Verified** (checked against a primary source on the stated date) · **Documented** (stated by the owner or in project records, not re-checked). Future items carry a status such as *under consideration*. They are not commitments.

## At a glance

| | |
|---|---|
| Users | Internal use at a digital marketing and web company. Documented as in daily use by the team. |
| Stage | Deployed as n8n workflows, last modified 31 July 2026. **Verified** on 13 December 2026 (workflow metadata only). |
| My role | Design, development, integration and testing of the agent. **Documented** |
| Engineering evidence | One MCP server workflow and **24 read-only tools, by name**, all active. **Verified** on 13 December 2026 from n8n workflow metadata (names, dates, active status). The content of the nodes was not inspected. |
| Not claimed | Usage volumes, number of accounts or clients, time saved, or campaign improvements. There are no accredited figures. |

## Business problem

Running Google Ads campaigns day to day means checking many reports (campaigns, keywords, search terms, conversions, change history) and deciding what deserves attention first. Most of that effort is gathering and comparing data before any judgement is made. The auditor addresses that preparation step: it gives an AI assistant structured access to the data so that a person can ask questions in natural language and receive a prioritised starting point for review. **Documented**

## Origin and evolution

The workflow records show the work starting on 2 June 2026 with two tools (list accounts and campaign performance). Further tools were added until 31 July 2026, growing to 24. They cover performance reports (campaigns, ad groups, ads, keywords, search terms, devices, geography, audiences, schedules, assets, Performance Max asset groups, products), conversions and conversion goals, bidding strategy and keyword bids, budgets, targeting settings, negative keywords, quality score, ad policy approval, change history and a comparison of campaign periods. **Verified** on 13 December 2026 (creation and modification dates). The owner states that colleagues gave feedback during refinement, but no feedback is attributed to any specific tool here. **Documented**

## What is AI and what is deterministic integration

| | Status |
|---|---|
| **AI-assisted development**: AI used to build the product | Not documented for this project. No claim is made. |
| **AI-powered product features**: AI used by the product | Claude acts as an MCP client and does the reasoning: interpreting the question, choosing tools, combining results and proposing recommendations. **Documented** |

The split matters for how much to trust each part:

- **Deterministic integration (n8n).** An MCP server workflow exposes tool workflows. Their names indicate read-only operations on the Google Ads API (all 24 start with `get`, `list` or `compare`). **Verified** by name on 13 December 2026: none of the tool names suggests a write operation, but node contents were not inspected, so this is not proof that writes are impossible.
- **AI reasoning (Claude).** The recommendations are model output over tool results. They are not produced by rules in n8n. The records do not show autonomous changes to accounts, and none is claimed.

```mermaid
flowchart TB
    U[Person reviewing an account] --> C[Claude as MCP client]
    C --> S[MCP server workflow in n8n]
    S --> T[Read-only tool workflows]
    T --> G[Google Ads API]
    G --> T
    T --> C
    C --> R[Recommendations and priorities]
    R --> U
```

## My contribution

I designed, built, integrated and tested the agent: the MCP server, the tool workflows and the connection with Claude and the Google Ads API. **Documented** The repository history cannot corroborate this, because the workflows are not in a version-controlled repository (see limitations). A business partner, who is also an end user, gave functional feedback and did not contribute technical design. This section describes contributions only, not business ownership.

| Area | Where it shows |
|---|---|
| Software Engineering | Separation of concerns: a thin MCP entry point, one workflow per tool, a deterministic data layer under a probabilistic reasoner |
| Technical Leadership | Read-only tool surface and human review of recommendations (see decisions) |
| Business & Product | Tools shaped around how advertising operations are reviewed: performance, bids and budgets, quality score, ad approval, conversions, change history |
| End-to-End Delivery | Active, running workflows in n8n over roughly two months of changes |

## Engineering decisions

These are retrospective summaries written in December 2026. They are not architecture decision records from the time each decision was made. Alternatives appear only where the project documented them. Nothing in this section was verified beyond tool names and dates.

**D-01. MCP over n8n instead of a custom server.** *Context:* Claude needed structured access to Google Ads data. *Decision:* implement the MCP server as an n8n workflow, with one workflow per tool. *Rationale:* not recorded beyond the choice itself; the owner uses n8n as an orchestration platform across projects. **Documented** *Alternatives:* none documented. *Trade-off:* tools are visual workflows with no version history in Git, which limits review and reproducibility. *Evidence:* the server and tool workflows exist and are active. **Verified**, 13 December 2026 (metadata).

**D-02. A read-only tool surface.** *Context:* an assistant with write access to advertising accounts can change spend. *Decision:* expose reports and comparisons only. *Rationale:* the assistant queries, analyses and recommends, and a person decides. *Alternatives:* none documented. *Trade-off:* applying a recommendation remains manual. *Evidence:* no tool name suggests a write operation. **Verified** by name only, 13 December 2026. The owner confirms that the Google Ads credentials are read-only. **Documented**

**D-03. Many narrow tools instead of one general query tool.** *Context:* the model must choose tools from their descriptions. *Decision:* one tool per report or setting type, 24 in total. *Rationale:* narrow tools make each call easier to reason about and to inspect. *Alternatives:* none documented. *Trade-off:* more workflows to maintain, and the model may pick the wrong tool. *Evidence:* tool names. **Verified** by name, 13 December 2026.

## Supervision and validation

Recommendations are model output. The owner confirms that the final decision, and the execution of any recommendation, always rest with a person, and that the system does not modify campaigns, budgets or settings. **Documented** The tool names are consistent with this, but it was not checked in the nodes. The records contain no evaluation of recommendation quality, no test suite and no logs of agent sessions, so the accuracy of the advice is not demonstrated here. Pilot or usage results are not published.

## Limitations and future items

- The workflows are not in a version-controlled repository, so there is no commit history, CI or test evidence. The case therefore rests on workflow metadata and owner statements.
- The content of the nodes was not read. Names indicate what each tool does, not how.
- There are no screenshots. The tools and the MCP server run only in the production n8n instance, and no local environment or export exists that could produce authentic output without production data. Illustrative output was not fabricated.
- Letting the agent apply changes to accounts is not part of the product. It would be an *exploratory product hypothesis* needing explicit approval controls.

## Related project

The corporate website of the same company is a separate project and is not this agent.

---

The source code is private and, for this agent, is not stored in a version-controlled repository: the logic lives in n8n workflows. This case study was written for public technical disclosure from workflow metadata, owner statements and published project records. It contains no proprietary workflow content, credentials, customer or account data, or infrastructure details. No screenshots are included, for the reason given in the limitations.
