# KLENOS: architecture

[Overview](README.md) · **Architecture** · [Engineering decisions](engineering-decisions.md) · [AI-assisted development](ai-assisted-development.md)

Statuses were checked against the source and Git history on 13 December 2026 unless marked **Documented**. The case study describes the structure, not the code.

## Shape of the system

KLENOS is a single native iOS application. It has no server, no account system and no network code (**Verified**: the source imports only Apple frameworks, and no third-party packages are declared). The app targets iOS 18 or later and is iPhone-only in portrait (**Documented**). The user interface is SwiftUI, storage is SwiftData, and charts use Swift Charts.

The logic that can be tested without a screen or a database lives in a local Swift package, `KlenosCore`, with four modules.

| Module | Responsibility |
|---|---|
| Domain | Shared contracts: profile, check-in, engine input, session plan, completed session, exercise, export bundle |
| Engine | Recommends the day's session, ranks substitute exercises and lists eligible exercises |
| Catalogue | The exercise catalogue: 80 exercises with Spanish and English text (**Verified** by a static count of definitions) |
| Export | Deterministic JSON and CSV output |

```mermaid
flowchart TB
    subgraph Core["KlenosCore package: no UI, storage or Health imports"]
        Domain[Domain contracts]
        Engine[Engine] --> Domain
        Catalogue[Catalogue] --> Domain
        Export[Export] --> Domain
    end
    subgraph App[iOS app]
        UI[SwiftUI screens]
        Repo[Repository]
        Reco[Recommendation service]
        Store[(Local store)]
        Health[Health service]
    end
    UI -->|all writes| Repo
    UI -->|reads| Store
    UI --> Reco
    Reco --> Engine
    Reco --> Catalogue
    Repo --> Store
    UI --> Export
    Health -->|write-only| AppleHealth[(Apple Health)]
    UI --> Health
```

The dependency rules are written in the project instruction file and the architecture document (**Documented**). No source file in the package imports SwiftUI, SwiftData, UIKit or HealthKit (**Verified** by a search of the package sources). That boundary is a project rule checked by inspection, not by an architecture test. The rule that the interface writes only through the repository is likewise a convention. The package also builds for macOS, which is what lets its tests run without a simulator.

## From profile to history

```mermaid
sequenceDiagram
    participant P as Person
    participant UI as App
    participant R as Repository
    participant E as Engine
    P->>UI: Profile and optional check-in
    UI->>R: Save profile and check-in
    UI->>R: Read profile and history
    UI->>E: Recommend(profile, history, check-in, date, calendar)
    Note over E: Pure function, no clock or randomness
    E-->>UI: Session plan with explanation codes
    P->>UI: Start session
    UI->>R: Freeze plan with algorithm version
    loop Each set
        UI->>R: Log set, substitution or skip
    end
    UI->>R: Finish with outcome and notes
    opt Health enabled and authorised
        UI->>R: Store the Health workout reference
    end
```

## The engine

The engine is a deterministic rule set (**Verified** in the source and its documentation).

- **Inputs:** profile (goal, level, equipment, days per week, minutes per session, restricted regions), session history, an optional recovery check-in, the date and the calendar. The date and calendar are injected. The engine does not read the clock or use randomness.
- **Steps:** input validation, derived signals such as recent pain or fatigue, exercise eligibility, choice of the session focus, session building to a target duration, prescription of sets, repetitions, effort and rest, and load progression by double progression.
- **Outputs:** a session plan, plus *rationale*, *adjustment* and *warning* entries identified by stable codes rather than by text. A fingerprint of the input and the algorithm version is attached to each plan.
- **Safety stance:** per the engine documentation it adds a not-medical note to each plan, and a high pain level returns an empty plan.
- **Versioning:** any change to a rule changes the algorithm version. The version is stored on every plan and every completed session. The project's rule is that frozen history is not rewritten. A test pins the fingerprint of a reference input, so a change in serialisation fails visibly (**Verified**: the test exists; it was not run for this case study).

The engine is a set of transparent rules. It is not a learning system, and the project documentation says so.

## Data and persistence

- **Versioned schema.** SwiftData is used with explicit schema versions and a migration plan. The project is on its second schema version, reached by a lightweight migration (**Verified**: the version declarations exist; **Documented**: the migration tests passed).
- **Frozen plan.** When a session starts, the plan is serialised into the session record together with the algorithm version, so later changes to the engine or the catalogue do not alter past sessions.
- **Resilient enumerations.** Enumerations are stored as raw strings with defaults, so adding a case does not break reading older data.
- **Recovery view.** If the local store cannot be opened, the app shows a recovery screen instead of discarding data (**Verified**: the view exists).
- **Export and deletion.** The person can export JSON and CSV through the system share sheet and delete all local data from Settings (**Documented**).
- **Apple Health.** Optional and off by default. The app only writes completed or partial sessions as workouts after consent, and does not read Health data. The writing is idempotent through a stored identifier (**Documented**).

## Privacy and security posture

- **Reduced surface.** No server, accounts, analytics, advertising or third-party SDKs (**Verified** in the imports and package declarations).
- **Data in transit out of the device.** Only through an export the person starts and through the optional Health write (**Documented**).
- **Privacy manifest.** A manifest with no tracking and no collected data types exists, and the project log records that it passed a lint check (**Documented**).
- **Threat model.** A short threat model exists in the project documents. It lists residual risks, including a pending decision on a stronger file-protection class (**Documented**).
- **Not external review.** This is the author's own analysis and an agent review. It is not an external security audit.

## Quality and verification

### Static test inventory

Counted from the source on 13 December 2026. **The tests were not run for this case study**, so this is an inventory, not a result.

| Layer | Framework | Test functions |
|---|---|---|
| Engine | Swift Testing | 146 |
| Catalogue | Swift Testing | 39 |
| Export | Swift Testing | 24 |
| App (repository, migrations, integration, Health with a test double) | Swift Testing | 116 |
| Interface | XCTest UI tests | 17 |
| **Total** | | **342** |

The engine tests include determinism, a pinned fingerprint, material, restriction and impact filters, progression and pain handling. The catalogue tests check unique, stable identifiers and valid references. The interface tests run against an in-memory store with sample data that exists only for tests and previews.

### Last recorded run

The project log records one full run on 1 December 2026 with Xcode 27.2 and an iPhone 17 Pro simulator: package tests 209 (24 + 146 + 39), app tests 116 and interface tests 17, with no failures, plus a Release build without signing (**Documented**). The counts match the static inventory above. There is no continuous integration, so there is no independent run to cite.

### Controls

| Control | Status |
|---|---|
| Unit, integration and interface tests | Configured; last recorded local run documented |
| Determinism and pinned fingerprint | Configured |
| Schema migration tests | Configured; documented as passing |
| Release build without signing | Documented as successful on 1 December 2026 |
| Accessibility audit, Dynamic Type at the largest sizes, VoiceOver on a device | Pending; recorded as not done |
| Health integration on a physical device | Pending; recorded as not done |
| Performance with a large history | Pending; recorded as not done |

Coverage was not measured, and passing tests do not prove correct behaviour.

### Limitations

- No continuous integration and no release process yet.
- No physical-device testing is recorded. Simulator builds without signing lack the Health entitlement, so the real Health path has not been exercised.
- Signing, archiving and TestFlight have not been done (**Documented**).
- Some project documents lag behind the code, for example counts and dates in older sections. The source and the dated test log were used as the reference here.
