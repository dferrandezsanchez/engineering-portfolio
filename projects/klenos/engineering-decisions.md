# KLENOS: engineering decisions

[Overview](README.md) · [Architecture](architecture.md) · **Engineering decisions** · [AI-assisted development](ai-assisted-development.md)

> These are **retrospective summaries** written in December 2026. They are not architecture decision records from the time each decision was made. Alternatives appear only where the project documented them. Statuses were checked on 13 December 2026. The project keeps its own decision log of 22 entries; these five are selected from it and from the engine documentation.

| ID | Decision | Status |
|---|---|---|
| [D-01](#d-01-pure-core-in-a-local-swift-package) | Pure core in a local Swift package | In force |
| [D-02](#d-02-deterministic-versioned-engine-with-frozen-history) | Deterministic, versioned engine with frozen history | In force |
| [D-03](#d-03-local-first-with-minimal-privilege) | Local-first with minimal privilege | In force |
| [D-04](#d-04-one-tap-set-logging-and-effort-rated-per-exercise) | One-tap set logging and effort rated per exercise | In force |
| [D-05](#d-05-bundled-exercise-images-generated-and-reviewed-by-the-owner) | Bundled exercise images, generated and reviewed by the owner | In force |

## D-01: Pure core in a local Swift package

- **Context:** the engine, the catalogue and the export had to be testable quickly and developed in parallel without overwriting each other's files.
- **Decision:** a local package with four modules (domain contracts, engine, catalogue, export). It has no dependency on the interface, storage or Health frameworks. The app links it.
- **Rationale:** the package tests run on macOS without a simulator. The shared contracts sit in one module, and changing them requires coordination and an entry in the decision log.
- **Alternatives:** none documented.
- **Trade-offs:** a public API boundary to maintain, and conversion code between package types and storage records.
- **Evidence:** the decision record and the package manifest (**Documented**, **Verified** on 13 December 2026). No file in the package imports the interface, storage or Health frameworks (**Verified**).

## D-02: Deterministic, versioned engine with frozen history

- **Context:** the value of the product lies in recommending and adjusting sessions, and a person should be able to understand why a session looks the way it does. Training history must not change retroactively when rules evolve.
- **Decision:** the engine is a pure rule set. It receives the date and calendar as input, uses no randomness, and returns explanation codes. Every rule change raises the algorithm version. Each session stores its plan and version when it starts, and storage uses explicit schema versions.
- **Rationale:** the same input gives the same plan, which makes the rules testable and the history reproducible. The project describes the engine as transparent rules, not an AI system or a medical plan.
- **Alternatives:** remote AI and generative models, and non-deterministic recommendations, are recorded as out of scope. No comparison of models is documented.
- **Trade-offs:** the rules are hand-written and hand-tuned, so adapting to a person is limited to the signals the rules encode. Every rule change needs a version bump and test updates, including the pinned fingerprint.
- **Evidence:** the engine documentation lists the rules and the changelog (**Documented**). A search of the engine source on 13 December 2026 found no current-date call outside a comment that forbids it, and no random-number calls (**Verified**). A determinism test suite with a pinned fingerprint exists (**Verified**; not run for this case study). Two later rule revisions changed progression and pain handling (**Documented**).

## D-03: Local-first with minimal privilege

- **Context:** the app stores wellbeing data such as restricted body regions, recovery check-ins and pain notes.
- **Decision:** no backend, accounts, analytics, advertising or third-party SDKs. Data stays in the local store. Apple Health is optional, off by default and write-only. Sample data exists only for previews and tests.
- **Rationale:** it reduces the data the product holds and the surface to secure. The project states it as a design principle.
- **Alternatives:** optional iCloud backup and reading Health data are listed as future candidates, each with its own consent and policy update. Neither is built.
- **Trade-offs:** no synchronisation between devices, and data is lost if the app or phone is lost without an export or device backup. There is no remote analytics to observe real use.
- **Evidence:** the source imports only Apple frameworks and declares no third-party packages (**Verified** on 13 December 2026). The privacy policy and the threat model describe the posture (**Documented**).

## D-04: One-tap set logging and effort rated per exercise

- **Context:** per-set effort entry and a completed-set toggle broke the rhythm of a workout, and the end of the session asked for effort again.
- **Decision:** one prominent button logs a set with the values shown, with undo, including during rest. Effort is rated once per exercise at the end, and skipped exercises are recorded. Overall effort and rating are no longer requested, while existing fields stay readable for history. The engine uses the per-exercise rating and falls back to older data. A missing rating is treated as missing data, not as zero.
- **Rationale:** the stated aim is to keep the interface out of the way between sets. The decision record gives the context but does not cite user feedback, so this case study does not attribute the change to users. It is a product decision.
- **Alternatives:** none documented beyond the previous flow.
- **Trade-offs:** coarser effort data than per set. This needed a second storage schema version and a bump in the engine version.
- **Evidence:** the decision record and the engine changelog (**Documented**). Interface tests for the session flow exist and the log records them passing on 1 December 2026 (**Documented**).

## D-05: Bundled exercise images, generated and reviewed by the owner

- **Context:** the app needs reference images for exercises, offline. Drawing them in code gave poor quality.
- **Decision:** the owner generated images with an AI image tool from prompts derived from the catalogue, reviewed each one, and bundled them in the app. If an image is missing, the screen shows the first technique cue instead.
- **Rationale:** own, offline assets with a consistent style. The project records that, under the tool provider's terms, rights to the output belong to the person who generates it.
- **Alternatives:** images drawn in code were tried and judged poor in quality (**Documented**).
- **Trade-offs:** about 9.5 MB added to the app bundle. Accuracy of body position depends on manual review, and the content has not had an expert review (listed as a next step). Licence terms of the generator are the provider's, not independently assessed here.
- **Evidence:** the decision record and the image provenance document (**Documented**). Images exist for all catalogue exercises according to the project log (**Documented**). The bundled images appear in the screens of the [overview](README.md#product-in-practice).
