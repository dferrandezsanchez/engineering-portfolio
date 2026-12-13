# Stelios: engineering decisions

[Overview](README.md) · [Architecture](architecture.md) · **Engineering decisions** · [Quality and delivery](quality-and-delivery.md) · [AI-assisted development](ai-assisted-development.md)

> These are **retrospective summaries** written in December 2026. They are not architecture decision records from the time each decision was made. Alternatives appear only where the project documented them. Statuses were checked on 13 December 2026.

| ID | Decision | Status |
|---|---|---|
| [D-01](#d-01-clean-architecture-in-the-backend) | Clean Architecture in the backend | In force |
| [D-02](#d-02-multi-tenant-saas-on-a-shared-database) | Multi-tenant SaaS on a shared database | In force |
| [D-03](#d-03-responsive-mobile-first-web-application) | Responsive, mobile-first web application | In force |
| [D-04](#d-04-api-first-with-a-maintained-openapi-contract) | API-first, with a maintained OpenAPI contract | In force |
| [D-05](#d-05-automated-quality-gates) | Automated quality gates | In force |
| [D-06](#d-06-versioned-releases-as-the-path-to-production) | Versioned releases as the path to production | In force |
| [D-07](#d-07-human-oversight-of-ai-assisted-development) | Human oversight of AI-assisted development | In force |
| [D-08](#d-08-evolution-driven-by-pilot-feedback) | Evolution driven by pilot feedback | Ongoing |

## D-01: Clean Architecture in the backend

- **Context:** the core value of the product lies in its rules: who may change what, how a series advances, and what counts as a personal best. A single developer had to keep those rules correct while persistence, authentication and the HTTP layer kept changing.
- **Decision:** layered Clean Architecture with inward dependencies and one class per use case ([structure](architecture.md#backend)).
- **Rationale:** the rules can be tested without a database or a server, and infrastructure can change without touching them.
- **Alternatives:** none documented.
- **Trade-offs:** more files and wiring than a conventional Express application, and simple operations still cross several layers.
- **Evidence:** the engineering rules define the layers (**Documented**). An architecture test enforces them, and it passed on 13 December 2026 (**Verified**).

## D-02: Multi-tenant SaaS on a shared database

- **Context:** the product is designed for centres, not for individuals. Each centre's data must stay separate, and one trainer may work for several centres.
- **Decision:** centres are tenants. Users are global accounts, and memberships carry roles and permissions. All centres share one schema, with tenant-tagged data ([model](architecture.md#multi-tenancy-and-tenant-isolation)).
- **Rationale:** one deployment and one migration path serve every centre. A trainer keeps a single account.
- **Alternatives (documented):** the project started on SQLite and moved to MariaDB/MySQL for production. The rules now keep SQLite only for explicit migration scripts. A database per tenant and row-level security were not documented as evaluated options.
- **Trade-offs:** isolation relies on consistent scoping in the application layer, and operational tasks such as backups apply to all centres together.
- **Evidence:** the data model, token-based tenant scoping and selected cross-tenant tests (**Verified**, 13 December 2026). The database migration (**Documented**).

## D-03: Responsive, mobile-first web application

- **Context:** trainers log sets standing next to a client with a phone in hand, while administrators often work at a desk. My experience in native mobile development shaped the in-session ergonomics.
- **Decision:** one responsive web app, designed for a small phone first, installable from the browser.
- **Rationale:**
  - It reaches every device with one codebase and one release process.
  - The pilot needs no app-store distribution.
  - It brings native-app ergonomics, such as bottom navigation and large touch targets, to the web.
- **Alternatives (documented):** a native app is recorded as a future possibility. It was not chosen for this stage.
- **Trade-offs:** no offline mode, so a lost connection during a session is a known limitation.
- **Evidence:** the design-system rules (**Documented**). The manifest and the responsive layouts (**Verified**).

## D-04: API-first, with a maintained OpenAPI contract

- **Context:** the web app is the first client, but the engineering rules anticipate others, such as a future mobile app.
- **Decision:** stable endpoints that are not tied to individual screens. An OpenAPI contract is maintained with the code and updated whenever endpoints, DTOs, errors, authentication, roles or tenant context change.
- **Rationale:** the API can outlive the current interface, and new clients can start from the contract.
- **Alternatives:** none documented.
- **Trade-offs:** the contract is written by hand, and the test detects only some kinds of drift ([scope](architecture.md#api-first-design)). The API has no version prefix.
- **Evidence:** the rules (**Documented**). The contract and its integration test (**Verified**, 13 December 2026).

## D-05: Automated quality gates

- **Context:** changes are frequent, they are made by one person and many are AI-assisted. Quality cannot depend on memory.
- **Decision:** one CI job runs on every pull request and every push to main. It covers linting, tests against a real database, a coverage threshold, builds, a dependency audit, a secret scan and the Docker build ([details](quality-and-delivery.md#quality-gates)).
- **Rationale:** manual and AI-assisted changes face the same objective checks.
- **Alternatives:** none documented.
- **Trade-offs:**
  - Only function coverage is enforced.
  - There are no end-to-end browser tests.
  - The audit covers production dependencies only.
  - On the current plan, the platform does not enforce merge protection. The gates are therefore backed by contribution rules, detective controls and the release workflow, which is the main safeguard before deployment ([controls](quality-and-delivery.md#controls-by-type)). This reduces the risk of deploying an unverified commit. It does not rule it out.
- **Evidence:** the CI configuration and the CI run on main of 13 December 2026 (**Verified**).

## D-06: Versioned releases as the path to production

- **Context:** a live pilot needs every deployment to be traceable to a known commit and to be reversible.
- **Decision:** deploy only from semantic-version tags, through a release workflow and a protected deployment environment ([releases](quality-and-delivery.md#releases)).
- **Rationale:** each deployed version should map to a known commit that has passed the quality gates, and ordinary branches should not reach the deployment environment.
- **Alternatives:** none documented.
- **Trade-offs:** releases are created by hand, and there are no published release notes.
- **Evidence:**
  - Releases up to v1.3.0 (4 December 2026) were deployed through the release workflow as it stood at the time (**Verified**).
  - A negative test on 13 December 2026 confirmed that the deployment environment rejects a non-release branch (**Verified**).
  - The tag checks and the release secret scan added on 13 December 2026 are configured, but have not yet run on a real release.

## D-07: Human oversight of AI-assisted development

- **Context:** AI assistants and coding agents took part in most phases of the work ([details](ai-assisted-development.md)).
- **Decision:**
  - One versioned instruction file holds the architecture rules, the validation commands and the review procedures.
  - Changes go through pull requests and CI.
  - The developer remains accountable.
- **Rationale:** AI output meets the same standards as any other code, and a person stays responsible for it.
- **Alternatives:** none documented.
- **Trade-offs:** the review procedures are documented practice, not automated enforcement.
- **Evidence:** the instruction file, the contribution guide and the pull request template (**Verified**, 13 December 2026).

## D-08: Evolution driven by pilot feedback

- **Context:** real sessions showed how trainers actually plan their work. For example, some clients follow four-week plans.
- **Decision:** prioritise observed user needs, while leaving room for proactive product improvements.
- **Rationale:** a small product should invest in what users need during their work.
- **Alternatives:** none documented.
- **Trade-offs:** a small, early pilot may not represent the wider market.
- **Evidence (Documented in the project's change records and notes):**

| Change | Origin |
|---|---|
| Routines, multi-week programmes, alternating series (A → B → C), team permissions, "last time" pre-fill | Requested by the pilot centre |
| Configurable body measurements | Motivated by pilot feedback |
| Wider per-trainer permissions and client-profile actions | Later product improvements, not attributed to the pilot |
| Onboarding tour | Proactive initiative to improve the first run |
| Group-session logging | Raised during the pilot. Status: *under consideration* |
