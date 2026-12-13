# Architecture

[Overview](README.md) · **Architecture** · [Engineering decisions](engineering-decisions.md)

Evidence labels follow the [overview](README.md). Verification date: 13 December 2026.

## Three code bases

| Code base | Role | Stack | Delivery |
|---|---|---|---|
| Site factory | Renders many client demo sites from configuration; holds the lead-to-demo scripts | Astro, Node scripts | GitHub Actions workflows for demo generation and manual deployment **Verified** |
| Layout engine | Section components, variant registry, orchestrator and planner, published as a versioned private package | Astro, TypeScript, Vitest | Publishing workflow on version tags **Verified** |
| Commercial site | Public site with the ordering form, legal pages and tracking | Next.js static export | Tag-driven deployment with lint, type check and post-deploy checks **Verified** |

The factory consumes the engine as a dependency. Its instruction file treats the engine as a black box and says which paths still use older helper scripts. **Verified**

## The commercial funnel

The site is fully static. A conversational form asks about the business and the need. Depending on the answer it either starts a paid order or records a request for a custom quote. In both cases the browser talks to n8n webhooks, and the front end holds no payment keys. **Verified** (site source)

```mermaid
flowchart TB
    A[Visitor answers the conversational form] --> B{Need}
    B -->|Standard landing page| C[Webhook: create brief and checkout session]
    B -->|Anything else| D[Webhook: record quote request]
    C --> H[Brief stored with payment pending]
    C --> E[Hosted payment page]
    E --> F[Confirmation page with optional extra details form]
    E -.->|payment confirmed| I[Brief marked as paid, team notified]
    D --> G[Thank-you page]
```

The n8n side is **Documented** from workflow metadata only, and I did not read the workflows' contents. They create the brief in Notion with payment pending, create a Stripe Checkout session, mark the brief as paid after confirmation, and add optional details afterwards. Analytics events are sent only after cookie consent. **Verified** (site README and source)

## The lead-to-demo pipeline

This pipeline was triggered from n8n by a repository dispatch and ran unattended. Its last successful CI run was in October 2026. As of 13 December 2026 the automatic trigger from lead capture is disabled, while lead capture into the CRM database continues. **Verified** (CI history and n8n workflow definition)

```mermaid
flowchart TB
    L[Lead from n8n] --> R[Research the business on the public web: AI]
    R --> C[Write copy and composition hint: AI]
    C --> I[Fetch stock photos]
    I --> B[Build structured brief]
    B --> P[Deterministic planner builds the site configuration]
    P --> G{Blocking diagnostics?}
    G -->|Yes| X[Job fails: nothing is committed or deployed]
    G -->|No| D[Commit, build, deploy demo]
    D --> N[Notify n8n with the demo link]
```

In the latest run, the workflow steps were generate, gate, update index, commit and push, build, deploy and notify, in that order, and all succeeded. **Verified** (CI run history)

## Where AI sits and what checks it

| Step | AI involved | What it does | Control after it |
|---|---|---|---|
| Business research | Yes. A hosted model with a web search tool; the default model is set in code and can be overridden by an environment variable; extended reasoning is disabled | Extracts public facts (description, hours, services, review excerpts) into a fixed shape | It is written not to throw: on any failure the pipeline continues with the lead's own text. The prompt forbids guessing and asks for empty values when nothing is found |
| Copy and composition hint | Yes. Same API and default-model arrangement | Returns JSON for headlines, sections, FAQ, palette, font pairing and a suggested variant per section family | Icon names and font pairings are restricted to lists in the prompt; unparsable output raises an error and stops the job; the planner checks every hint |
| Planner | No | Scores variants against hard filters and falls back deterministically | Produces diagnostics, some with `blocking` severity |
| Gate | No | Fails the job on any blocking diagnostic | Runs before the index update, commit, build and deploy |

All of this is **Verified** in the scripts and the workflow. An older composition helper that calls a smaller model is not imported by any current script, so it is not part of the live path. **Verified**

What the AI does not do: it does not choose which variants appear. It proposes a hint, and the planner applies it only if the variant is still active and no hard filter rejected it; otherwise the hint is ignored. An engine test file covers this behaviour for each hinted section family. **Verified**

What is not evidenced: the quality of the generated copy. No evaluation of it exists in the repositories.

## The engine boundary

```mermaid
flowchart TB
    A[Structured brief] --> B[Normalise and check mode]
    B --> C[Hard filters and weighted scoring per section family]
    C --> D[Reconcile choices across the page]
    D --> E[Allocate images without repeating them]
    E --> F[Compile and validate site configuration]
    F --> G[Diagnostics: decisions, assumptions, warnings, blocks]
```

The planner is a function of the brief and a safe base configuration. It runs in `draft`, `mock` or `production` mode; production blocks mock data and incomplete legal identity. It records decisions and assumptions with reason codes, so a chosen variant can be explained. Missing data leads to a variant being discarded, not invented: the engine documentation states that missing data is not a licence to make it up. The planner does not publish and does not remove warnings; the consumer must stop on a blocking one, which is what the gate does. **Verified** (engine code and documentation)

The engine's documentation names known limits: some scoring factors stay neutral because the questionnaire cannot supply them, and field-level validation is hand-written rather than schema-based. **Verified**

## Quality and delivery

| Control | State |
|---|---|
| Pipeline tests in the factory: payload mapping, three sector samples that must plan without blocks, one case that must be blocked, first-image directory creation | Configured. One file, not run in CI. The progress notes report 6 of 6 passing, **Documented** |
| Engine tests: 24 files, about 110 cases, covering registry, orchestrator, planner and configuration | Configured. The publishing workflow does not run them. The progress notes report 107 of 107 passing at the v1.0.0 release, **Documented** |
| Diagnostic gate before commit and deploy | Checked through CI in the latest run. Its blocking path is exercised by a unit test, not by a CI run |
| Site deployment: lint, build, type check, version file and post-deploy page checks | Checked through CI. The three tagged releases deployed successfully |
| Dry run, and rollback by re-running an earlier tag | Configured; described in the site's instructions |

These controls reduce the risk of an unverified deployment and make deviations visible. They do not make an unverified deployment impossible. Several earlier runs of the demo workflow failed, at dependency install or at generation, and did not reach deployment. **Verified**

## Known limitations

- The factory keeps a second, hand-maintained registry that must match the Astro one. **Verified**
- Older client configurations fail type checks after engine upgrades and have not been migrated. **Documented**
- Demo deployment uses SSH from the workflow. Details are omitted here on purpose.
