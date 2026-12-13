# Engineering decisions

[Overview](README.md) · **Engineering decisions** · [Quality and delivery](quality-and-delivery.md)

These are retrospective summaries written in December 2026. They are not architecture decision records from the time each decision was made. Alternatives appear only where the project documented them. The project keeps 55 decisions in its own log; these six show the judgement most specific to this product. General multi-tenancy, which Stelios also had to solve, is described in [the Stelios case](../stelios/architecture.md) and is only touched on here where Alpha Taller differs.

| ID | Decision | Status |
|---|---|---|
| D-01 | One order, one status, enforced in the database | In force |
| D-02 | Row locking, partial unique indexes and idempotent outcomes | In force |
| D-03 | Server-held time with a single source of truth | In force |
| D-04 | Pull queue with levels and reservations | In force |
| D-05 | Branch-aware capacity and time zones | In force |
| D-06 | Tenant isolation in services and composite keys; row-level security studied, not enabled | Ongoing |

## Order lifecycle

The transition table below is the code's transition map, reduced to its shape (**Verified** 13 December 2026, domain constants). A matrix test of state by action covers it (see [Quality and delivery](quality-and-delivery.md)).

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> InRepair: take
    InRepair --> Paused: pause with reason
    InRepair --> Blocked: block with cause
    Paused --> InRepair: resume
    Blocked --> InRepair: resume
    Paused --> Pending: release to queue
    Blocked --> Pending: release to queue
    InRepair --> Review: finish, review enabled
    InRepair --> Delivery: finish, no review
    Review --> Delivery: approve
    Review --> Paused: reject with reason
    Delivery --> Delivered: hand over
    Delivered --> [*]
    Pending --> Cancelled: cancel
    InRepair --> Cancelled: cancel
    Delivery --> Cancelled: cancel
    Cancelled --> [*]
```

For readability the diagram groups the transitional "finished" state into the finish step, and omits cancellation from Paused, Blocked and Review. All three cancel in the code.

## D-01 One order, one status, enforced in the database

**Context.** A repair order can be waiting, being worked on, stopped for different reasons, under review, ready to hand over, delivered or cancelled. Several screens, the queue, the Kanban board and the metrics all reason about that state.

**Decision.** Each order has a single `status` column. Cancellation is a terminal status in the same enumeration, not a separate flag plus a status. Rules that follow from the status are written as database constraints: an order in repair, paused or blocked must have a responsible mechanic, a pending one must have none, a delivered one has a date and an employee, and cancellation data appears only on cancelled orders and only complete. A vehicle may have only one open order. A "finished" state exists only for an instant and moves to review or delivery in the same transaction.

**Rationale.** A separate pair of fields would allow incoherent combinations, such as an order in repair that also carries a cancellation date. With one status, the constraints, the queue, the board and the metrics share the same vocabulary.

**Alternatives.** "Fields plus status" for cancellation was considered and rejected in the project's log.

**Trade-offs.** The enumeration change needed a two-step migration, because the database does not allow using a newly created enum value in the same transaction. Reopening a cancelled order is not supported; a new order is registered instead.

**Evidence.** Transition map and constraints **Verified** 13 December 2026 (domain constants and the invariants migration). Rationale **Documented** (D-44, D-06).

## D-02 Row locking, partial unique indexes and idempotent outcomes

**Context.** In a workshop two mechanics can tap "take" on the same vehicle at the same moment, and a poor phone connection makes double submissions likely.

**Decision.** Each transition runs in a transaction that locks the order row before validating the move. Partial unique indexes act as a last barrier: one open timer per user, one open timer per order and one open order per vehicle. Repeating a transition the same user already applied is a recorded no-operation, not an error. Rejections and no-operations are audited outside the rolled-back transaction. Composite workflows, such as turning an appointment into an order or requesting a part and blocking the order, run inside one transaction, so a failure leaves neither half behind.

**Rationale.** Serialising by lock gives a clear loser for a race. Idempotency avoids false errors from double clicks and retries.

**Alternatives.** Optimistic locking and queues were ruled out in the log.

**Trade-offs.** Locks need short transactions, and a deployment behind a transaction-mode connection pooler would need explicit care. **Documented**

**Evidence.** Lock helper **Verified** 13 December 2026 (workflow service). Partial indexes **Verified** (invariants migration). Concurrency and a 40-round randomised stress test are **Documented** in the state-machine reference.

```mermaid
sequenceDiagram
    participant A as Mechanic A
    participant B as Mechanic B
    participant S as Service
    participant D as Database
    A->>S: take vehicle
    B->>S: take vehicle
    S->>D: lock order row
    Note over S,D: A holds the lock, B waits
    S->>D: move to in repair, open timer
    D-->>S: commit
    S-->>A: ok
    S->>D: lock order row (B)
    Note over S: order already assigned
    S-->>B: conflict, audited as rejected
```

## D-03 Server-held time with a single source of truth

**Context.** The business question is how long a vehicle was actively repaired, and how long it waited for other reasons. A timer that depends on the mechanic's phone cannot answer it.

**Decision.** Timestamps come from the server. A time-entry table stores only active-repair intervals. Time spent paused, blocked, queued, in review or awaiting delivery is derived from the immutable history of status events. Starting or resuming is rejected if the user already has an active timer; the system does not auto-pause, to avoid creating pauses without a reason. Admin corrections keep the original value, the corrected value, the actor and the reason.

**Rationale.** A single source of truth avoids duplicated numbers and allows history to be rebuilt.

**Trade-offs.** Forgotten pauses have no automatic handling; an administrator corrects them with an audited reason. Same-millisecond events needed an explicit tie-break so that no waiting time is lost. **Documented**

**Evidence.** Rules **Documented** in the decision log (D-05, D-13, D-19, D-37). Single open timer per user **Verified** 13 December 2026 (a partial unique index in the invariants migration).

## D-04 Pull queue with levels and reservations

**Context.** The workshop expects mechanics to choose their work, but has apprentices and officers, and sometimes a job is meant for one person.

**Decision.** Pull remains the default. Job types carry a level (basic or skilled) and mechanics carry a level. An apprentice sees and takes only pending orders of basic type or reserved for them; an order with no type requires an officer. A direct attempt to take a disallowed order is rejected and audited, and its detail page returns not found. An administrator, or a user with the reassign permission, may reserve a pending order for one person, and only that person can take it. The queue order is explicit: overdue first, then priority, then nearest commitment, then order number, with reserved work first for its owner.

**Rationale.** The rules were motivated by the workshop visit and keep choice with the mechanic while respecting skill. They live in the server, not in the interface.

**Trade-offs.** More states to explain to users, and an order without a type defaults to the restrictive side. **Documented**

**Evidence.** Rules **Documented** (D-50, D-27). Tests for this feature exist in the integration suite **Verified** 13 December 2026.

## D-05 Branch-aware capacity and time zones

**Context.** With several branches, one person can have access to more than one, timetables change over time, and a day can be 23 or 25 hours long.

**Decision.** Capacity, occupancy and performance are separate concepts. Occupancy is active time inside available time. It is not presented as productivity. An employee's capacity is counted once, in their main branch within the scope, while active time is charged to the branch of each order, so branch totals match the consolidated figure. Timetables are versioned by start date. A general branch timetable can feed each mechanic, with per-person exceptions, resolved in a single function. Each employee has a time zone and daylight-saving changes are resolved with the standard internationalisation API.

**Rationale.** Avoiding double counting keeps branch and consolidated views consistent. Versioning avoids rewriting history.

**Trade-offs.** Editing a past timetable version rewrites historical capacity; the interface warns and audits it, and a new version is recommended. **Documented**

**Evidence.** Rules **Documented** (D-33 to D-36, D-54; capacity model). Domain code split into pure modules **Verified** 13 December 2026 (domain modules).

## D-06 Tenant isolation in services and composite keys; row-level security studied, not enabled

**Context.** Several workshop companies share one database. The general approach matches [Stelios](../stelios/architecture.md#multi-tenancy-and-tenant-isolation); the relevant difference is the sub-scope of branches.

**Decision.** All business logic receives an authenticated context built on the server, with tenant, role, permissions and branch list. Failed access returns "not found" so existence is not revealed. Relations that must stay in one tenant use composite foreign keys. Row-level security was prototyped in an isolated test (12 of 12 checks passing in the project's records) and the recommendation was to defer it for the alpha and adopt it as a second barrier before a multi-client release.

**Rationale.** Enabling it needs an application role without bypass rights and a refactor of services into tenant-scoped transactions.

**Trade-offs.** Today the isolation depends on the service layer and tests, and on the composite keys. Branch isolation stays in services even if row-level security is later adopted. **Documented**

**Evidence.** Decision and study **Documented** (D-07, D-40, a row-level security design study). Isolation test files **Verified** 13 December 2026 (a tenant-isolation matrix and an authorisation suite exist in the integration test suite). Not enabled in migrations: **Verified** (policy script lives in an isolated spike folder).
