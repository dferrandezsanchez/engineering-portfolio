![Banner: Daniel Ferrández Sánchez. Turning Ideas into Reality. Engineering, Product and Technical Leadership. danielferrandez.dev](assets/banner.svg)

# Engineering Portfolio

Engineering case studies, architecture decisions and technical evidence from real digital products.

> **Status: work in progress.** This repository is being prepared and is not yet published. Case studies are added one at a time, and each one shows its own review status.

## Purpose

[danielferrandez.dev](https://danielferrandez.dev) presents the products. This repository documents the engineering behind them:

- How the systems are structured and why.
- Which technical decisions were made, with their context and trade-offs.
- How quality, security and delivery are controlled.
- How AI is used, both inside products and in the development process.

## Case studies

| Project | Focus | Status |
|---|---|---|
| [Stelios](projects/stelios/README.md) | Multi-tenant SaaS for trainers: Clean Architecture, tenant isolation, quality gates and gated releases | Completed |

More case studies will be added later.

## Evidence standards

Every claim in this repository is labelled with its evidence level:

| Label | Meaning |
|---|---|
| **Verified** | Checked against a primary source on the date given, such as CI runs, repository settings, deployed behaviour or logs. |
| **Documented** | Stated in the project's own documentation or decision records, but not independently re-checked for this portfolio. |

Future items are described with a non-committal status, such as *under consideration*, *future possibility* or *exploratory hypothesis*. They are not a roadmap.

Additional rules:

- Evidence is dated and points to its source. Private sources are described, not linked or copied.
- No metrics are invented. A figure appears only when it can be traced to a source.
- **Integrated AI** (AI features inside a product) and **AI-assisted development** (AI used to build the product) are always described separately.
- No proprietary code, credentials, personal data, commercial information or sensitive infrastructure details are published.

## Repository structure

```text
engineering-portfolio/
├── README.md
├── assets/                  Shared visual assets
└── projects/
    └── <project>/
        ├── README.md                    Overview and context
        ├── architecture.md              System structure and diagrams
        ├── engineering-decisions.md     Decision records
        ├── quality-and-delivery.md      Testing, CI/CD and controls
        ├── ai-assisted-development.md   AI in the product and in the process
        └── assets/                      Project-specific diagrams and images
```

## Contact

[Website](https://danielferrandez.dev) · [LinkedIn](https://www.linkedin.com/in/danielferrandezsanchez/)
