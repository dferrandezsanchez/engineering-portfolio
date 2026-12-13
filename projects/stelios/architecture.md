# Stelios: architecture

> **Template.** This document has not been written yet. Replace every placeholder in square brackets before publishing.

Status labels: **Verified** · **Documented** · **Planned**. See [evidence standards](../../README.md#evidence-standards).

## System overview

[Describe the main components and how they interact, at a level that reveals no sensitive infrastructure.]

```mermaid
flowchart LR
    client["[Client apps]"] --> api["[Application / API]"]
    api --> db[("[Data store]")]
```

[Replace the placeholder diagram. Use Mermaid only where it clarifies the design.]

## Components

| Component | Responsibility | Technology | Status |
|---|---|---|---|
| [component] | [responsibility] | [technology] | [Verified / Documented / Planned] |

## Multi-tenancy

[How tenants are isolated: data model, access control and configuration.]

## Security and privacy by design

[Principles and controls, described without exposing secrets, hosts or exploitable details.]

## Constraints and trade-offs

[Known limitations and the reasons behind them.]
