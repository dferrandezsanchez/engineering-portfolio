# KLENOS

**A native iPhone training app that recommends the day's session from transparent rules, guides it set by set and keeps all data on the device.**

[Architecture](architecture.md) · [Engineering decisions](engineering-decisions.md) · [AI-assisted development](ai-assisted-development.md)

Evidence: **Verified** (checked against a primary source on the stated date) · **Documented** (stated in project records, not re-checked). Future items carry a status such as *under consideration*. They are not commitments.

## At a glance

| | |
|---|---|
| Users | People who train on their own with an iPhone |
| Stage | In development. Not published on the App Store and not distributed through TestFlight. No external users are documented. **Verified** on 13 December 2026 (project records and Git history). |
| My role | Sole human developer, working with AI agents: definition, design, architecture, implementation and validation |
| AI in the product | **None.** The recommendation engine is deterministic. The app was built with AI assistance (see [below](#ai-in-the-product-and-ai-in-the-development)). |
| Engineering evidence | **342 automated test functions** in 31 files, a **static count** on 13 December 2026, not executed here. The project log records a run with no failures on 1 December 2026 (**Documented**, [details](architecture.md#quality-and-verification)). |

## Business problem

A person who trains alone has to decide what to do today, adapt it to how they feel, and remember what they lifted last time. A fixed plan ignores recovery and history, and a notes app does not guide a session. KLENOS aims at that gap: a session proposed for the day, guidance through each set, and a record that informs the next recommendation. **Documented** (owner's description).

## Origin and evolution

KLENOS is a personal product built from scratch. Git history runs from 28 November to 1 December 2026 (64 commits on one branch), from a contracts-and-skeleton commit to a working app with a recommendation engine, exercise catalogue, guided session flow, history, progress, export and optional Apple Health writing. **Verified** on 13 December 2026.

## My contribution

I am the sole human developer. The Git history has a single human author. I am responsible for the product definition, design, architecture, implementation, technical decisions and validation, and I used AI-assisted development throughout ([details](ai-assisted-development.md)). This section describes contributions only, not business ownership.

| Area | Where it shows |
|---|---|
| Software Engineering | A pure Swift package for engine, catalogue and export; versioned storage schema; tests at package, app and interface level |
| Technical Leadership | A 22-entry decision log, versioned agent instructions, a documented multi-agent plan |
| Business & Product | Scope discipline: no backend, accounts, analytics or remote AI; training guidance, not medical advice |
| End-to-End Delivery | Partial. Signing, distribution and physical-device testing are pending |

## Product decisions

- **Deterministic engine, not a model** ([D-02](engineering-decisions.md#d-02-deterministic-versioned-engine-with-frozen-history)).
- **Pure core in a local package** ([D-01](engineering-decisions.md#d-01-pure-core-in-a-local-swift-package)).
- **Local-first and minimal**, with optional write-only Apple Health ([D-03](engineering-decisions.md#d-03-local-first-with-minimal-privilege)).
- **One-tap set logging** ([D-04](engineering-decisions.md#d-04-one-tap-set-logging-and-effort-rated-per-exercise)).
- **Offline, owner-reviewed exercise images** ([D-05](engineering-decisions.md#d-05-bundled-exercise-images-generated-and-reviewed-by-the-owner)).

## AI in the product and AI in the development

| | Status |
|---|---|
| **AI-assisted development**: AI used to build the product | Used. Co-author trailers in the Git history show the participation of AI tools (**Verified**, 13 December 2026). |
| **Implemented recommendation engine** | A deterministic rule set. No model calls, network code or AI frameworks were found in the source on 13 December 2026 (**Verified**). This case study does not present runtime AI inference as evidence. |
| **AI-generated illustrations** | The bundled exercise images were generated with an AI image tool and reviewed by the owner (**Documented**). They are static assets. |

The public product page describes KLENOS as an app in which AI proposes routines adapted to each user (**Documented**). This case study keeps that framing apart from what the source implements: the engine above.

## Product in practice

Real screens from the app in the iOS Simulator, captured for the owner's personal website, with an empty store (no training history). The interface is in its original Spanish. The exercise illustrations are AI-generated images ([D-05](engineering-decisions.md#d-05-bundled-exercise-images-generated-and-reviewed-by-the-owner)). These are not device mock-ups.

<table>
  <tr>
    <td align="center" width="25%"><img src="assets/klenos-mobile-today.webp" width="180" alt="KLENOS Today screen with a 44-minute full-body session, a Start button and a check-in prompt"><br><sub>Today: recommended session</sub></td>
    <td align="center" width="25%"><img src="assets/klenos-mobile-session-exercises.webp" width="180" alt="KLENOS list of the day's exercises grouped into warm-up, main block and accessories"><br><sub>Exercises of the session</sub></td>
    <td align="center" width="25%"><img src="assets/klenos-mobile-guided-session.webp" width="180" alt="KLENOS guided session with a repetitions stepper and Set done, Replace and Skip buttons"><br><sub>Guided session, set by set</sub></td>
    <td align="center" width="25%"><img src="assets/klenos-mobile-exercise-sheet.webp" width="180" alt="KLENOS goblet squat sheet with illustration, numbered steps and technique cues"><br><sub>Exercise sheet with steps and cues</sub></td>
  </tr>
</table>

## Validation, limitations and future items

Validation is technical, not through users: recorded test runs, an unsigned Release build and an independent agent review (**Documented**). There is no continuous integration, no physical-device testing and no recorded use by real people. Signing and distribution are not yet done. See [Quality and verification](architecture.md#quality-and-verification). No roadmap is committed. Widgets, a watch app and optional iCloud backup are *future possibilities*. AI-powered training suggestions would be an *exploratory product hypothesis*, currently out of scope in the project records.

## Documents

| Document | Contents |
|---|---|
| [Architecture](architecture.md) | Modules, data flow, storage, privacy, quality and verification (two diagrams) |
| [Engineering decisions](engineering-decisions.md) | Five retrospective decision records |
| [AI-assisted development](ai-assisted-development.md) | Method, multi-agent coordination, governance and accountability (one diagram) |

---

The source code is private. This case study was written for public technical disclosure. It contains no proprietary code, credentials, personal data or signing details.
