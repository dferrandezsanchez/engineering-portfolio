# Stelios: quality and delivery

> **Template.** This document has not been written yet. Replace every placeholder in square brackets before publishing.

Status labels: **Verified** · **Documented** · **Planned**. See [evidence standards](../../README.md#evidence-standards).

## Quality strategy

[Testing levels, coverage policy and code quality rules.]

## Continuous integration

[Checks that run on each change and what they block.]

## Release and deployment

[How a release is produced and deployed, without hosts, keys or internal paths.]

```mermaid
flowchart LR
    pr["[Pull request]"] --> ci["[CI checks]"] --> main["[Main branch]"] --> release["[Release tag]"] --> deploy["[Deployment]"]
```

## Security controls

[Supply-chain, secret scanning and access controls, described at policy level.]

## Evidence

| Date | Control | Result | Status | Source |
|---|---|---|---|---|
| [YYYY-MM-DD] | [control] | [result] | [Verified / Documented / Planned] | [description of the source] |
