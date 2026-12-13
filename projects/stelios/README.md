# Stelios

**Multi-tenant SaaS for personal trainers and training centres: planning, live session logging and progress tracking.**

[Architecture](architecture.md) · [Engineering decisions](engineering-decisions.md) · [Quality and delivery](quality-and-delivery.md) · [AI-assisted development](ai-assisted-development.md)

Evidence: **Verified** (checked against a primary source on the stated date) · **Documented** (stated in project records, not re-checked). Future items carry a status such as *under consideration*. They are not commitments.

## At a glance

| | |
|---|---|
| Users | Personal trainers and training centres |
| Stage | Deployed. In a free pilot since November 2026, used in real training sessions. The latest release is v1.3.0 (4 December 2026). |
| My role | Sole human developer, from product definition to operation |
| Engineering evidence | **555 tests passed** across **97 test files**. Line coverage is **96.26 %** in the backend and **96.25 %** in the frontend. **Verified** on 13 December 2026, from a single CI run ([details](quality-and-delivery.md#latest-verified-results)). |

## Business problem

Trainers often keep programmes and results in spreadsheets or notes. That works at a desk, but it is slow mid-session and makes it hard to see what a client did last time. Stelios focuses on that operational gap: today's workout, the previous session and the client's progress. It deliberately does not try to be complete gym-management software. **Documented**

## Origin and evolution

Stelios began in June 2026 as MyWorkoutBox, my final project for a Master's Degree in Development with AI. In November 2026 it was rebranded, redesigned mobile-first and opened to a free pilot. Since then it has been used in real training sessions. Feedback from the pilot has informed several product improvements, alongside proactive decisions aimed at improving the user experience. **Verified** (change history) and **Documented** This is an early pilot. It is not commercial validation or broad adoption.

## My contribution

I am the sole human developer. I am responsible for the architecture, implementation, technical decisions and code validation, and I used AI-assisted development throughout the product lifecycle. I am also responsible for product definition, UX/UI, infrastructure, deployment and technical operation.

Business partners identified the pilot centre and arranged the introduction. The pilot trainers use the product and give feedback. Neither group contributed code or technical design. This section describes contributions only, not business ownership.

The case study is organised around four areas:

| Area | Where it shows |
|---|---|
| Software Engineering | Clean Architecture enforced by tests, tenant-aware data model, documented API contract |
| Technical Leadership | Explicit engineering rules, retrospective decision records, quality and delivery controls, governance of AI agents |
| Business & Product | Problem framing, scope discipline, priorities informed by the pilot |
| End-to-End Delivery | From concept to versioned releases, deployment and operation |

Two themes run through all four: **AI-assisted development** as a disciplined working method, and **mobile experience** shaping the in-session use of the product.

## Product decisions

- **Operational focus.** Planning, live logging and history, rather than gym-management breadth.
- **Mobile-first web app.** One responsive codebase instead of a native app at this stage ([D-03](engineering-decisions.md#d-03-responsive-mobile-first-web-application)).
- **Multi-tenant from the start.** Several centres, and trainers who work for more than one centre ([D-02](engineering-decisions.md#d-02-multi-tenant-saas-on-a-shared-database)).
- **Priorities from users, plus proactive improvements.** The pilot requested routines, multi-week programmes, alternating series (A → B → C), team permissions and configurable body tracking. The onboarding tour was my own initiative to make the first run easier ([D-08](engineering-decisions.md#d-08-evolution-driven-by-pilot-feedback)).

## Product in practice

These are screens from release v1.3.0 at a mobile viewport, captured in a local environment seeded with fictitious data. All names, the centre and the figures are invented. The interface is shown in its original Spanish.

<table>
  <tr>
    <td align="center" width="25%"><img src="assets/stelios-mobile-dashboard.webp" width="180" alt="Stelios dashboard on a phone, showing sessions, sets logged, clients trained, active sessions and a 28-day activity chart for a fictitious centre"><br><sub>Centre dashboard</sub></td>
    <td align="center" width="25%"><img src="assets/stelios-mobile-training-programmes.webp" width="180" alt="Stelios programme list on a phone, showing multi-week programmes made of alternating routines A and B, with the number of clients following each"><br><sub>Training programmes (A → B)</sub></td>
    <td align="center" width="25%"><img src="assets/stelios-mobile-live-session.webp" width="180" alt="Stelios live session on a phone, showing a session with two exercises and six sets, the client's goal, and three completed pull-up sets next to the previous session's results"><br><sub>Live session logging</sub></td>
    <td align="center" width="25%"><img src="assets/stelios-mobile-progress-tracking.webp" width="180" alt="Stelios client measurements on a phone, showing weight, body fat and muscle mass with a weight trend chart towards a dated goal"><br><sub>Progress tracking</sub></td>
  </tr>
</table>

## Validation through the pilot

Trainers describe the product as simple and useful for organising their work. This is informal, qualitative feedback, not a survey or a usability study. **Documented** Usage figures are not published.

## Limitations and future items

The main limitations are no end-to-end browser tests, no offline mode, and GitHub Free protections that are only partly compensated ([details](quality-and-delivery.md#known-limitations)). No roadmap is committed. Group-session logging is *under consideration*, a native app is a *future possibility*, and AI-powered routine suggestions are an *exploratory product hypothesis*.

## Documents

| Document | Contents |
|---|---|
| [Architecture](architecture.md) | Structure, tenancy, API, authentication, deployment and trade-offs (six diagrams) |
| [Engineering decisions](engineering-decisions.md) | Eight retrospective decision records |
| [Quality and delivery](quality-and-delivery.md) | Tests, coverage, CI/CD (one diagram), releases, secret detection and controls |
| [AI-assisted development](ai-assisted-development.md) | Tools, method, governance and human accountability |

---

The source code is private. This case study was written for public technical disclosure. It contains no proprietary code, credentials, customer data or infrastructure details.
