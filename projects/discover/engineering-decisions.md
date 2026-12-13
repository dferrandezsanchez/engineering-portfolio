# Discover: engineering decisions

[Overview](README.md) · [Architecture](architecture.md) · **Engineering decisions**

> These are **retrospective summaries** written in December 2026. They are not architecture decision records from the time each decision was made. Alternatives appear only where the project documented them. Statuses were checked on 13 December 2026.

| ID | Decision | Status |
|---|---|---|
| [D-01](#d-01-layered-android-app-with-dependency-injection) | Layered Android app with dependency injection | In force |
| [D-02](#d-02-a-document-database-as-the-contract-between-ingestion-and-app) | A document database as the contract between ingestion and app | In force |
| [D-03](#d-03-scheduled-ingestion-in-github-actions) | Scheduled ingestion in GitHub Actions | In force |
| [D-04](#d-04-idempotent-upserts-and-stale-event-reconciliation) | Idempotent upserts and stale-event reconciliation | In force |
| [D-05](#d-05-reactive-state-and-a-review-pass-for-resilience) | Reactive state and a review pass for resilience | Ongoing |

## D-01: Layered Android app with dependency injection

- **Context:** a first app by one developer, with a data source that was expected to change and a UI that was expected to evolve quickly.
- **Decision:** domain, data and UI packages in a single module, with repository interfaces in the domain and a single dependency-injection module ([structure](architecture.md#android-app)).
- **Rationale:** screens depend on interfaces, so the data source can change without touching view models. One module keeps the build simple for one developer.
- **Alternatives:** none documented.
- **Trade-offs:** the layering is a convention with no test to enforce it, and one domain model already references a database SDK type. A single injection module means every new binding goes into one growing file.
- **Evidence:** package structure, interface bindings and view-model constructors (**Verified**, 13 December 2026). The architecture was set up in the first commits of 10 February 2026 (**Verified**).

## D-02: A document database as the contract between ingestion and app

- **Context:** the app needed event data, and I did not want to operate an API server for a small product.
- **Decision:** the ingestion job and the app share one managed document database. The job writes the events collection with an admin credential. The app reads events directly and writes reports and feedback to two separate collections.
- **Rationale:** no server of my own to run or secure for a small product. This is my retrospective reading, not a documented record.
- **Alternatives:** none documented.
- **Trade-offs:** the document shape is an implicit contract between two repositories, with no schema file and no shared test. The collection name and city are hard-coded in both. Access control depends on database rules that are not versioned in either repository, so they could not be checked. The events query has no pagination.
- **Evidence:** the repository implementation and the job's write code (**Verified**, 13 December 2026). Rules: not verifiable from the repositories.

## D-03: Scheduled ingestion in GitHub Actions

- **Context:** event programmes change continuously, and a stale feed would undermine the product.
- **Decision:** a weekly scheduled workflow, with manual dispatch, runs the ingestion as a short-lived job.
- **Rationale:** the design needs no always-on server and the run history is visible in the repository. The README documents the schedule and the manual trigger. It does not state why a weekly cadence was chosen.
- **Alternatives:** none documented.
- **Trade-offs:** data can be up to a week behind the source. Failures are only visible if someone looks at the workflow history, because the workflow file configures no notification step. The job's whole history is about three months long.
- **Evidence:** the workflow file and 14 successful scheduled runs out of 14, the latest on 7 December 2026 (**Checked through CI**, 13 December 2026).

## D-04: Idempotent upserts and stale-event reconciliation

- **Context:** the source can correct an event or withdraw it before it happens, and the job runs repeatedly against the same data.
- **Decision:** documents are keyed by a stable identifier derived from the event URL and written with merge semantics. After each run, future events from this source that are no longer published are removed. Past events are left alone.
- **Rationale:** a rerun overwrites the same documents instead of adding new ones, and withdrawn events stop appearing in the app. Leaving past events untouched is explained in the code comments: the app already filters them by date.
- **Alternatives:** the first reconciliation query needed a composite database index. A later commit filters by date in memory instead of creating the index (**Verified**, commit history).
- **Trade-offs:** the in-memory filter reads every document from this source on each run. There is no safeguard against a source that returns an empty or partial feed, which, from reading the code, would lead the job to remove future events. This case is not covered by tests.
- **Evidence:** the write and reconciliation code and the failed-then-fixed first runs (**Verified**, 13 December 2026).

## D-05: Reactive state and a review pass for resilience

- **Context:** the app combines remote data with local, changing state: favourites, search text and category preferences.
- **Decision:** view models expose a single UI state built by combining flows. The review pass on 6 September 2026 then addressed bugs and error handling found when the code was reviewed. These included crashes on devices without a maps or calendar app, a wrongly stored report identifier and a notification-permission prompt on every start.
- **Rationale:** a combined flow avoids hand-synchronised mutable state. The review fixes are described in the commit messages as correctness and robustness work.
- **Alternatives:** none documented.
- **Trade-offs:** the fixes have no automated regression tests, so each depends on manual checking. The review was done with AI assistance (both commits carry a co-author trailer), and I remain responsible for the changes.
- **Evidence:** view models and two commit messages (**Verified**, 13 December 2026). The statement that a debug build succeeded is **Documented**.
