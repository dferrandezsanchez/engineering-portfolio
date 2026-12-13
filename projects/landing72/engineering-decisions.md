# Engineering decisions

[Overview](README.md) · [Architecture](architecture.md) · **Engineering decisions**

These are retrospective summaries written in December 2026. They are not architecture decision records from the time each decision was made. Alternatives appear only where the project documented them.

| ID | Decision | Status |
|---|---|---|
| [ED-01](#ed-01-deterministic-planner-with-ai-as-an-advisory-input) | Deterministic planner with AI as an advisory input | In force |
| [ED-02](#ed-02-a-blocking-diagnostic-gate-before-commit-and-deploy) | A blocking diagnostic gate before commit and deploy | In force |
| [ED-03](#ed-03-copy-rules-that-refuse-fabricated-proof) | Copy rules that refuse fabricated proof | In force |
| [ED-04](#ed-04-static-site-with-n8n-as-the-order-backend) | Static site with n8n as the order backend | In force |

## ED-01: Deterministic planner with AI as an advisory input

**Context.** The first generator picked a layout per sector from fixed rules, and a separate step asked a model to refine it. The engine briefs record that this duplicated what the engine's own orchestrator already did, with an older catalogue.

**Decision.** Move composition into the engine's planner. The model writes copy and may suggest one variant per section family; the planner decides.

**Rationale.** A planner with hard filters and reason codes can explain each choice and can be tested. A model suggestion is accepted only if the variant is active and not rejected by a hard filter.

**Alternatives.** A model-driven composition step existed earlier and was replaced; no other alternative is documented.

**Trade-offs.** Suggestions can be ignored silently, so a repeated variant may come from the model or from a rejected hint. The pipeline therefore saves the raw suggestion with the artefact for later audit.

**Evidence.** Hint logic and its tests in the engine; hint saved in the generation script; the older helper is no longer imported. **Verified** (13 December 2026)

## ED-02: A blocking diagnostic gate before commit and deploy

**Context.** An early brief recorded that the pipeline committed and deployed regardless of outcome, with no reference to diagnostics.

**Decision.** The planner reports severities and leaves publication to the consumer. The workflow runs a gate step that fails on any `blocking` diagnostic, before the index update, commit, build and deploy. A lead with no email, or with neither phone nor WhatsApp, is blocked.

**Rationale.** The engine's documentation says the consumer must stop on blocking diagnostics. Putting the check ahead of the commit keeps an unusable demo out of the repository as well as out of production.

**Alternatives.** None documented.

**Trade-offs.** Blocking rules are narrow (contact data, configuration validity, mock data and legal identity in production mode). The gate does not judge copy quality or whether a photo suits the business. The failing path is covered by a unit test, but I have not seen it fail in CI.

**Evidence.** Gate script, workflow step order, unit test and latest CI run. **Verified** (13 December 2026)

## ED-03: Copy rules that refuse fabricated proof

**Context.** A demo is meant to make a business feel understood. Invented testimonials or facts would make that impression false.

**Decision.** The copy prompt does not generate testimonials, and the research step is told not to invent or guess any fact. Review excerpts are kept only when they read as real finds, and are passed to the copy step as tone references, not as named quotes. The engine's variant selection discards variants that need proof assets the business has not supplied.

**Rationale.** Stated in the script headers: fabricated social proof is not a demo.

**Alternatives.** None documented.

**Trade-offs.** The rules are instructions to a model plus structural limits, not a verifier. Nothing in the repositories measures how often the output respects them.

**Evidence.** Script headers and prompt text; engine documentation on the absence-of-data policy. **Verified** (13 December 2026)

## ED-04: Static site with n8n as the order backend

**Context.** The new commercial site needed ordering and payment without running a server of its own.

**Decision.** Export the site as static files. The form posts to n8n webhooks, which create the brief and the checkout session; the site stores no payment keys and reads the payment result from the return URL.

**Rationale.** The site's instructions state there is no Node process or mail service on the server. The webhook addresses can be overridden at build time for testing.

**Alternatives.** None documented.

**Trade-offs.** The order logic lives in n8n and is not versioned in the site repository; only its metadata was inspected for this case. The public webhook endpoints take requests from the browser, so their protection depends on the n8n side, which I did not verify.

**Evidence.** Site source and instructions. **Verified**. The n8n workflows are **Documented** from metadata (13 December 2026).
