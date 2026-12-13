# Discover

**A native Android app that gathers a city's cultural events in one place, fed by an automated weekly ingestion pipeline.**

[Architecture](architecture.md) · [Engineering decisions](engineering-decisions.md)

Evidence: **Verified** (checked against a primary source on the stated date) · **Documented** (stated in project records, not re-checked). Future items carry a status such as *under consideration*. They are not commitments.

## At a glance

| | |
|---|---|
| Users | People who want to find cultural events (cinema, theatre, music, comedy and similar) in one city |
| Stage | Published officially on Google Play and in validation (**Documented**, owner confirmation). Current availability is not stated. The code is at app version 2.0.0 (**Verified**, 13 December 2026). |
| My role | Developed the Android app and the ingestion service end to end. The Git history of both repositories shows no other human author (**Verified**, 13 December 2026). |
| Engineering evidence | Kotlin and Jetpack Compose app in layers, plus a scheduled TypeScript ingestion job. The job's last 14 scheduled runs succeeded, the latest on 7 December 2026 ([details](architecture.md#data-ingestion)). The app has **no meaningful automated tests**. |

## Business problem

A city's event listings are spread across venue pages and a general agenda. Someone who wants to know what is on this weekend has to visit several places and compare them. Discover puts upcoming events in one feed, lets people filter by category, keep favourites and add an event to their calendar. **Documented**

The product is deliberately small: one city, one language (Spanish), and a read-mostly experience. The interesting engineering problem is keeping the data fresh without running a server.

## Origin and evolution

The app repository starts on 10 February 2026. Two releases are tagged within two weeks (1.0.0 on 20 February and 1.0.1 on 24 February). Version 2.0.0 was prepared on 12 March, adding a bottom-navigation shell, category preferences and a "For you" feed, favourites, search, sharing, calendar and map hand-offs, a feedback form and a splash screen. A review pass on 6 September 2026 fixed a set of correctness bugs and added error handling and retry. **Verified** (Git history, 13 December 2026)

The ingestion service was created on 6 September 2026 and has run weekly since. **Verified** (CI history, 13 December 2026)

## My contribution

I built the app and the ingestion service, and I made the architecture and product decisions. I used AI-assisted development: co-author trailers in both repositories record the participation of AI tools. The next section separates this from product features. I remain responsible for correctness, security, data protection and release decisions. This section describes contributions only, not business ownership.

| Area | Where it shows |
|---|---|
| Software Engineering | Layered Android app with constructor-injected view models and reactive state ([architecture](architecture.md#android-app)) |
| Technical Leadership | Retrospective decision records, and a review pass whose fixes are documented in commit messages ([decisions](engineering-decisions.md)) |
| Business & Product | Narrow scope (one city), personalised feed, feedback and report channels, ads with a frequency cap |
| End-to-End Delivery | App releases with minification and external signing configuration, plus data ingestion that runs on a schedule without a server of my own |

**Mobile experience** is the transversal theme: native Compose UI, hand-offs to the calendar, maps and share sheet, and handling of devices that lack those apps.

## AI in this project

| | Status |
|---|---|
| **AI-assisted development**: AI used to build the product | Yes. Co-author trailers naming an AI model appear in both repositories and record the participation of those tools, without quantifying it (**Verified**, 13 December 2026). Commits without a trailer neither confirm nor rule out assistance. |
| **AI-powered product features**: AI used by the product | None. No AI SDK, API call or model dependency exists in the app or the ingestion code. Category mapping is a fixed lookup table. (**Verified**, 13 December 2026) |

## Product decisions

- **One city, hardcoded.** The scope is narrow on purpose. The identifier is fixed in code, so adding a second city is a change rather than a setting ([D-02](engineering-decisions.md#d-02-a-document-database-as-the-contract-between-ingestion-and-app)).
- **Personalised without accounts.** Preferred categories and favourites live on the device ([D-01](engineering-decisions.md#d-01-layered-android-app-with-dependency-injection)).
- **Data kept fresh by automation.** A scheduled job upserts events and removes cancelled future ones ([D-03](engineering-decisions.md#d-03-scheduled-ingestion-in-github-actions), [D-04](engineering-decisions.md#d-04-idempotent-upserts-and-stale-event-reconciliation)).
- **Ads with restraint.** The detail-screen interstitial is capped to one every three minutes, a change made during the September review. **Verified** (code and commit, 13 December 2026)

## Limitations and future items

- No automated tests beyond the two template files generated with the project, and no CI for the app ([details](architecture.md#quality-and-delivery-status)).
- No usage, revenue or rating figures are published or verified.
- The event content comes from a third-party website. An express authorisation to reuse that content is not documented in the project records.
- Push notifications are only partly wired: the client can receive them, and handling of custom message data is an empty stub.
- Offline support and pagination are *under consideration*. A second city or a second data source is a *future possibility*. The ingestion code was structured to accept more sources, but none is added. Personalised recommendations beyond category filters are an *exploratory product hypothesis*.

## Documents

| Document | Contents |
|---|---|
| [Architecture](architecture.md) | App layers, ingestion pipeline, data flow, quality status (three diagrams) |
| [Engineering decisions](engineering-decisions.md) | Five retrospective decision records |

---

The source code is private. This case study was written for public technical disclosure. It contains no proprietary code, credentials, user data or infrastructure details. Event content shown or processed by the product belongs to its original publishers.
