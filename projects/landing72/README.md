# Landing72

**A commercial pipeline for selling landing pages to small businesses: lead capture, a paid ordering funnel, and an AI-assisted demo generator built on a deterministic layout engine.**

[Architecture](architecture.md) · [Engineering decisions](engineering-decisions.md)

Evidence: **Verified** (checked against a primary source on the stated date) · **Documented** (stated in project records, not re-checked). Future items carry a status such as *under consideration*. They are not commitments.

## At a glance

| | |
|---|---|
| Users | Small businesses and sole traders who need a landing page; the Landing72 team that receives their requests |
| Stage | Operational. The public commercial site has had three tagged production releases (November 2026), and capture of real requests is confirmed by the owner. Sales are not evidenced in the records, so this case claims none. **Documented** |
| My role | Sole human developer of all three code bases, and designer of the business process and the n8n automations |
| Engineering evidence | Three private repositories with CI/CD workflows, a versioned layout engine with 24 test files, and a blocking diagnostic gate in front of demo deployment. **Verified** on 13 December 2026 ([details](architecture.md)) |

## Business problem

A small business that asks for a website usually waits for a proposal and then a mock-up before it can judge whether the supplier understands its trade. For the supplier, each enquiry costs manual qualification and design time before any revenue is certain.

Landing72 treats this as a process-design problem. The commercial site asks a few questions in a conversational form and routes the answer to a paid order or a custom quote. A separate pipeline can turn a lead into a ready-to-view demo for that specific business with no manual step in between. **Verified** (13 December 2026)

## Origin and evolution

The work spans three code bases. **Verified** (commit history, 13 December 2026)

1. **A multi-client site factory** (from May 2026): one Astro code base renders many sites from per-client configuration.
2. **A reusable layout engine** (from July 2026), extracted as a versioned private package.
3. **A new commercial site** (from October 2026): a static Next.js export with a paid ordering flow and tagged deployments.

The generator is an implemented and tested capability. Its last CI run was in October 2026. As of 13 December 2026 the automatic trigger from lead capture to the demo pipeline is disabled; lead capture into the CRM database remains active, with an internal notification. **Verified** (13 December 2026, n8n workflow definition)

## My contribution

I am the sole human developer of the three repositories, and I designed the commercial process they implement. The history shows my commits and a few from an automation account used by the pipeline. Co-author trailers in the commits show that AI tools took part, without quantifying it. The factory also includes third-party design skills from a public open-source project. **Verified** (13 December 2026)

I remain responsible for correctness, security, data protection and release decisions. This section describes contributions only, not business ownership.

| Area | Where it shows |
|---|---|
| Software Engineering | Variant registry and a deterministic, explainable planner, tested in the engine |
| Technical Leadership | Instruction files per repository, written decision logs, a gate in front of deployment |
| Business & Product | Qualification funnel, paid-versus-quote routing, rules against invented proof |
| End-to-End Delivery | Tag-driven site deployment with post-deploy checks, package publishing, automated demo delivery |

## AI-assisted development and AI in the product

| | Status |
|---|---|
| **AI-assisted development**: AI used to build the product | Yes. Instruction files, co-author trailers and written briefs for a second coding agent. **Verified** (13 December 2026) |
| **AI-powered product features**: AI used by the product | Yes, in one place: the demo-generation scripts call a hosted language model API to research a business and write its copy. The engine, the commercial site and the order flow contain none. **Verified** (13 December 2026) |

The ordering funnel is conventional automation with no AI. The AI sits in the demo generator. [Architecture](architecture.md#where-ai-sits-and-what-checks-it) shows where it sits and what checks it.

## Product decisions

- **Decide and write separately.** A deterministic planner chooses composition; the model proposes copy and a hint the planner may ignore ([ED-01](engineering-decisions.md#ed-01-deterministic-planner-with-ai-as-an-advisory-input)).
- **Block before shipping.** A missing contact route stops a demo before commit and deployment ([ED-02](engineering-decisions.md#ed-02-a-blocking-diagnostic-gate-before-commit-and-deploy)).
- **No fabricated proof** in generated copy ([ED-03](engineering-decisions.md#ed-03-copy-rules-that-refuse-fabricated-proof)).
- **Orders outside the front end.** The site holds no payment keys ([ED-04](engineering-decisions.md#ed-04-static-site-with-n8n-as-the-order-backend)).

## Product in practice

Two views of the public commercial site, taken from the author's portfolio website. They are captures of the live public page, in their original Spanish, with no client data.

<table>
  <tr>
    <td align="center"><img src="assets/landing72-commercial-site-desktop-hero.webp" width="420" alt="Landing72 commercial site on desktop: header navigation, a headline offering a professional landing page with a fixed price, a list of what is included and two calls to action"><br><sub>Commercial site, desktop</sub></td>
    <td align="center"><img src="assets/landing72-commercial-site-mobile-hero.webp" width="180" alt="Landing72 commercial site on a phone: menu button, the same headline and price, a short list of inclusions and two calls to action"><br><sub>Commercial site, mobile</sub></td>
  </tr>
</table>

## Limitations

- No workflow runs tests or lint in the factory; the engine's publishing workflow does not run its tests; the commercial site has no tests. **Verified** (13 December 2026)
- Older client configurations were not migrated after engine upgrades. **Documented**

## Documents

| Document | Contents |
|---|---|
| [Architecture](architecture.md) | Code bases, lead-to-demo pipeline, engine boundary, AI placement and controls |
| [Engineering decisions](engineering-decisions.md) | Four retrospective decisions |

The source code is private. This case study was written for public technical disclosure. It omits client names, lead and usage figures, credentials, hosts and internal identifiers, and it does not reproduce client work.
