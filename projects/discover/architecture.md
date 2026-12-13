# Discover: architecture

[Overview](README.md) · **Architecture** · [Engineering decisions](engineering-decisions.md)

All statements were checked against the code, Git history and CI records on 13 December 2026 (**Verified**) unless marked **Documented**.

## System overview

Two separate repositories share one document database. A scheduled job writes events into it. The Android app reads them. There is no application server of my own between the two.

```mermaid
flowchart TB
    S["Public events source<br/>(calendar feed and detail pages)"]
    J["Scheduled ingestion job<br/>(CI scheduler, weekly)"]
    D[("Document database<br/>events, reports, feedback")]
    A["Android app"]
    S --> J
    J -->|"upsert and remove stale"| D
    D -->|"read upcoming events"| A
    A -->|"write report or feedback"| D
```

The app also sends analytics and crash reports and requests ads from third-party SDKs. Those paths are omitted from the diagram.

## Android app

A single `:app` module, written in Kotlin with Jetpack Compose. Minimum SDK 29, target SDK 36, Kotlin 2.3 and Android Gradle Plugin 9. The main source set is 44 Kotlin files and about 3,200 lines (**Verified**).

```mermaid
flowchart TB
    UI["UI: Compose screens and view models"]
    DOM["Domain: models and repository interfaces"]
    DATA["Data: remote repository, local preferences, analytics"]
    DI["Dependency injection: one module"]
    UI --> DOM
    DATA --> DOM
    DI -.-> UI
    DI -.-> DATA
```

- **Domain** holds plain models (`Event`, `EventCategory`, `EventReport`) and repository interfaces. Analytics event names live in one contract file.
- **Data** implements those interfaces. One repository talks to the document database and maps remote objects to domain models. A second wraps the platform's key-value preference store for two pieces of local state: selected categories and favourite event identifiers. A third wraps the analytics SDK.
- **UI** has one package per screen (events, detail, "For you", favourites, feedback). Each has a view model and a Compose screen, and a UI-state type where the screen has asynchronous state. Navigation uses a sealed route type and a bottom bar that is hidden on the detail screen.
- **Dependency injection** uses a single module. The event, preference and tracking repositories are bound as interfaces, and view models receive them through constructors.

The layer boundary is kept by convention, not by a test. One domain model references a database SDK type for a timestamp, so the separation is not complete.

### Reactive state

Screens combine a raw load state with local state, such as favourites, the search text and the selected category, into the state that Compose renders. The preference store exposes its values as flows, so changing a favourite updates every screen that shows it. The events list and the "For you" feed use the same shape.

### Data access and resilience

- The events query asks for events that start after the current time, ordered by start time. Records that fail to parse are skipped and logged, so one malformed document does not blank the list.
- Pull-to-refresh keeps what is already on screen if a refresh fails. A full-screen error with a retry button appears only when nothing was loaded.
- Favourite identifiers that no longer resolve to an event (cancelled, removed or expired) are pruned from local storage.
- Calendar and map hand-offs fall back to another app, or show a message, if no handler exists. Previously they could crash.
- Reports and feedback are written directly to two write-only collections. Reports carry the event's real document identifier. An earlier version stored the title instead.

The last four points come from the review pass of 6 September 2026, as described in the commit messages (**Documented** for the intent, **Verified** that the code is present).

### Platform and product plumbing

- **Ads.** Test ad units are used in debug builds and production units in release builds. The interstitial on the detail screen is limited to one every three minutes.
- **Observability.** Analytics events cover feed opens, detail opens, filter use and fetch failures. Crash reporting was enabled during the review pass.
- **Notifications.** The permission is requested once. The messaging service is a stub: it logs a new token and does not handle custom message data.
- **Language.** User-facing text is in Spanish, in a single resource file. The review pass moved remaining hard-coded strings into it. Dates use an explicit locale.
- **Release build.** Minification and resource shrinking are enabled. Signing credentials are read from a file kept outside version control, and a template is committed.

## Data ingestion

A TypeScript job runs on GitHub Actions every Monday and can also be started manually. **Checked through CI**: the scheduled runs are 14 successes out of 14 (the first on 7 September 2026, the latest on 7 December 2026). Across all 16 recorded runs there is one failed manual run, on the day the job was created. Its log reports a missing database index. A few minutes later a commit whose message says it avoids a composite index was made, and the next manual run succeeded. The runs cover the job's whole life, so this is a short history, not a long record.

```mermaid
sequenceDiagram
    participant W as Scheduled job
    participant S as Public events source
    participant D as Document database
    W->>S: Download calendar feed
    loop each event
        W->>S: Fetch detail page for venue name
        Note over W: Map category, clean description, build summary
    end
    W->>D: Upsert events by stable identifier
    W->>D: List future events from this source
    Note over W: Compare stored identifiers with this run
    W->>D: Delete future events no longer published
    Note over D: Past events are not touched
```

- **Source.** A public cultural-events website that publishes a calendar feed. The job reads the feed, then one detail page per event to obtain the venue name, with a short delay between requests.
- **Transformation.** Events are skipped, with a warning, when required fields are missing. Showtime lines at the top of cinema descriptions are stripped. A summary is cut at a word boundary. The source's category label is mapped to the app's category set through a lookup table, and unknown labels fall back to "Other".
- **Write path.** Documents are keyed by the last segment of the event URL and written with merge semantics, so a corrected event overwrites its document and does not duplicate. Each event carries its source and a sync timestamp.
- **Secrets.** The database credential is a repository secret passed to the step as an environment variable. Dry-run and preview commands exist for local use without writing.
- **Source terms.** An express authorisation to reuse the source's content is not documented in the project records. Event content belongs to its original publishers.

The job has no tests. The category lookup exists twice, once in the job and once as normalisation logic in the app, linked by a code comment and not by a shared contract.

## Quality and delivery status

| Control | State |
|---|---|
| App unit and instrumented tests | Two files exist: the templates generated with the project. They assert that 2 + 2 is 4 and that the package name is correct. No meaningful tests exist. |
| CI for the app | None configured |
| CI for the ingestion job | The scheduled workflow is **Checked through CI**. It is a runtime job, not a test suite. |
| Lint and formatting | Platform defaults only |
| Release signing | **Configured**: external file, template committed. Not exercised in this review. |
| Review pass of 6 September 2026 | Described in two commit messages as bug fixes and robustness changes. One message states that a debug build succeeded (**Documented**). |

I did not build or run the app, an emulator or the job for this case study.

### Known limitations

- Database security rules are not in either repository, so access control for the app's read and write paths could not be verified.
- The ingestion job writes events in one batch and then removes what disappeared. It has no safeguard against a source that returns an empty or partial feed.
- Favourites are fetched with an identifier-list query and no chunking, and the events query has no pagination. Both are manageable at the current data size and would need revisiting as it grows.
- There is no explicit offline handling.
