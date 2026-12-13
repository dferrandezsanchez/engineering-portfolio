# Quality and delivery

[Overview](README.md) · [Engineering decisions](engineering-decisions.md) · **Quality and delivery**

This document states what the test suite is designed to show and what the evidence does and does not establish. The project has **no continuous integration**: **Verified** on 13 December 2026, the repository contains no workflow definitions and the hosting platform reports no workflows and no runs. There is therefore no single verified run to quote, and no test result in this case study is a 13 December 2026 result. Tests were not executed for this case study.

## Test strategy

**Verified** 13 December 2026, from the repository tree.

| Layer | Files | What it covers |
|---|---|---|
| Unit | 18 | Pure domain: transitions, queue order, time intervals, capacity, signature path validation, security primitives, cache policy |
| Integration | 44 | Services against a real PostgreSQL database: concurrency, transitions, timers, tenancy and branch scope, metrics, notifications, appointments, parts, backups and tenant export scripts |
| End to end | 22 | Browser flows by role, mobile viewports, real-time updates, wall-display mode, offline behaviour, security headers, accessibility audit, visual consistency |

The tree also holds shared helpers and fixtures. The counts cover files named as tests. A static count of test declarations gives about 620 in the unit and integration layers and 126 in the end-to-end layer. These are declarations in source, not passing results.

What the strategy emphasises, and why it fits this product:

- **Concurrency is tested as a business rule.** Tests fire simultaneous "take" and mixed operations, including a randomised stress test, and an end-to-end test uses two browsers pressing at once. **Documented**
- **A state-by-action matrix** exercises every action from every state, including cancel, and a consistency check verifies the invariants on resulting data. **Documented** (the reference records 72 cases)
- **Negative isolation tests:** manipulated identifiers, another tenant's branch, another tenant's push or event stream. See the tenant-isolation matrix and authorisation test files. **Verified** as files, **Documented** as results.
- **Time-dependent behaviour:** daylight-saving days of 23 and 25 hours, split shifts, and midnight-crossing blocks have integration tests for the capacity model.
- **Requirement-to-test matrix** maintained by hand, with explicit gaps listed. **Verified** it exists.

## Parallel-safe test infrastructure

Each test run can use its own database and server port, and guardrails refuse to run against any database other than the test ones. A single owner handles schema and migrations. This allowed several agents and sessions to run suites at the same time without touching the development database. **Documented** (D-23, D-43), guardrail code in the Playwright configuration **Verified** 13 December 2026.

```mermaid
flowchart TB
    A[Unit tests: pure domain] --> B[Integration tests: real database]
    B --> C[End-to-end tests: production build]
    C --> D[Browser matrix: desktop and emulated mobile]
    D --> E[Manual device checklist: not yet run]
```

## Browser and device validation

The end-to-end suite runs in a production build and can be pointed at five browser profiles: desktop Chromium, Firefox, WebKit, an emulated Android phone and an emulated iPhone. Three viewports (1440, 768 and 390 pixels wide) and television sizes are used for layout. WebKit runs through a small local proxy because it rejects secure cookies over plain HTTP. **Verified** 13 December 2026 (Playwright configuration).

Historical matrix result, **Documented** (the project's test strategy, one run per project, one worker, no retries, 114 tests per project, taken during an earlier iteration):

| Profile | Passed | Failed | Skipped |
|---|---|---|---|
| Chromium | 109 | 1 | 4 |
| Firefox | 103 | 2 | 9 |
| WebKit | 84 | 9 | 21 |
| Emulated Android | 96 | 3 | 15 |
| Emulated iPhone | 82 | 10 | 22 |

The records classify these failures as test fragility or timeouts on a loaded machine, not product defects, and the Chromium failure passed on a repeat. That classification is the project's own and was not re-checked. The matrix was not re-run in full on the final code of the private-beta wave.

## Historical results

Single reference, **Documented**, from the project's private-beta readiness report dated 22 October 2026, before the adaptations of 11 December 2026:

| Check | Result |
|---|---|
| Type checking | No errors |
| Unit and integration | 624 passed, 12 skipped (they need an opt-in flag), 54 files |
| Browser tests, Chromium, isolated database | 167 of 167 passed |
| Accessibility scan, WCAG 2.1 and 2.2 AA, about 25 screens | No serious or critical findings |

Coverage and these results do not prove correct behaviour, and a clean accessibility scan does not mean the interface is accessible to every user. Read them with the limits below. The later adaptations added tests, but no recorded run totals exist for them.

## Controls and their status

| Control | Status |
|---|---|
| Database invariants (partial indexes, checks, composite keys) | Configured; exercised by integration tests, results **Documented** |
| Request-origin checks, security headers and content security policy | Configured; tested in end-to-end security specs, results **Documented** |
| Blocked demo seeding outside development | Configured; negative test file exists (**Verified** as a file) |
| Legal acceptance gate (operation blocked until accepted, also on the server) | Configured; tests **Documented** |
| Container build, update and rollback scripts | Exercised locally per October 2026 records. Production exercise not verified |
| Encrypted backups and restore rehearsal | Exercised locally only. Off-server copy untested |
| Tenant export and purge scripts | Tested against fictitious data only. Not run against production |

None of these controls make an unverified deployment impossible. They reduce the risk of one and make deviations visible.

## Delivery

A deployment package exists: a multi-stage container image, a production compose file with an internal database network, a reverse proxy configuration, preflight, update and rollback scripts, and encrypted scheduled backups with a restore rehearsal. **Verified** as files on 13 December 2026. The project's October 2026 records document their exercise as local only; production use was not verified. The repository has no tags, no releases and no CI. **Verified**.

## Known limitations

- No CI, so no automatic gate on changes, and no verified run for the latest code.
- Mobile and television behaviour was tested only through emulation. The project states that no physical iPhone, Android device or television was tested.
- The end-to-end browser matrix is slower and less stable on WebKit and mobile profiles than on Chromium, according to the project's records.
- The October 2026 records list legal review, a hardened server with HTTPS and a restore rehearsal there as pending for real-data use. Their current status was not re-checked.
- Metrics performance was measured on synthetic data; a failure at several thousand orders in one period was addressed by batched loading (**Documented**, D-37).
- Dependency audit findings were accepted for build-time tools only, per the project's records. This does not mean the dependency tree has no vulnerabilities.
- Secret scanning of this case study reflects the scanner's rules and is not a guarantee.
