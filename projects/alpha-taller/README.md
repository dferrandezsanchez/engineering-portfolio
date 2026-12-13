# Alpha Taller

**Multi-tenant, multi-branch SaaS that digitises the daily operation of vehicle repair workshops: work orders, who is responsible for each vehicle, and where every minute of repair time goes.**

[Engineering decisions](engineering-decisions.md) · [Quality and delivery](quality-and-delivery.md)

Evidence: **Verified** (checked against a primary source on the stated date) · **Documented** (stated in project records, not re-checked). Future items carry a status such as *under consideration*. They are not commitments.

## At a glance

| | |
|---|---|
| Users | Workshop administrators, reception staff and mechanics, in companies with one or more branches |
| Stage | **Active pilot.** The product was installed in a first workshop in the week of 13 December 2026, after adaptations made following a visit on 10 December 2026. **Documented** (owner's confirmation). Usage figures and results are not published |
| My role | Sole human developer, from product definition to infrastructure design, with AI-assisted development |
| Engineering evidence | 84 test files and 55 documented product and engineering decisions. A broad automated suite exists, but there is no CI, so no single verified run is quoted ([details](quality-and-delivery.md)). **Verified** on 13 December 2026 |

## Business problem

In a workshop, the information that matters is scattered: which vehicles are in, who is working on which, why a job is stopped, and how long it really took. When this lives on paper and in people's heads, delivery dates slip without a recorded cause, and managers cannot tell time spent repairing from time spent waiting for parts. With several branches the picture is harder still.

Alpha Taller treats the workshop floor as a small, explicit workflow. Reception registers a vehicle. A mechanic chooses a vehicle from a queue and becomes responsible for it. A timer, held on the server, records active repair time. Pauses, blocks, reviews, deliveries, date changes and cancellations each need a reason and are recorded with who did it and when. **Documented**

## Origin and evolution

The product started in October 2026 as an autonomous build of a working alpha, followed by iterations on capacity and administration, security, a private-beta preparation wave (deployment package, backups, accessibility, legal acceptance flow) and order cancellation. After a visit to the first workshop on 10 December 2026, a set of adaptations was designed and implemented the following day: a general branch timetable, a read-only wall-display link, job types and mechanic levels, an appointments calendar, part requests and a printable deposit slip with signature. **Verified** (change history) and **Documented** (the visit).

These adaptations were *motivated by the visit* to the workshop, ahead of the pilot. No usage results are published, and the pilot is not evidence of adoption.

## My contribution

I am the sole human developer. I am responsible for the architecture, implementation, technical decisions and code validation, and I used AI-assisted development throughout ([approach](#ai-in-this-project)). I also defined the product and designed the infrastructure. The Git history shows a single human author. The workshop provided domain knowledge and feedback; it did not contribute code or technical design. This section describes contributions only, not business ownership.

| Area | Where it shows |
|---|---|
| Software Engineering | Order lifecycle enforced in the database, row-level concurrency control, server-held time tracking, branch-aware capacity model |
| Technical Leadership | 55 written decisions, an explicit state-machine reference tested as a matrix, parallel-safe test infrastructure |
| Business & Product | Pull model adapted to skill levels, causes for date changes, explicit separation of capacity, occupancy and performance |
| End-to-End Delivery | Containerised deployment package, backup and restore procedures and legal acceptance flow, exercised locally according to the project's records |

## Product decisions

- **Pull instead of assignment.** Mechanics choose from a queue, with a level filter and one-off reservations added after the visit ([D-04](engineering-decisions.md#d-04-pull-queue-with-levels-and-reservations)).
- **Responsibility is explicit.** One order has one status and, once started, one responsible mechanic ([D-01](engineering-decisions.md#d-01-one-order-one-status-enforced-in-the-database)).
- **Time is a server fact.** Timers do not depend on a phone staying awake ([D-03](engineering-decisions.md#d-03-server-held-time-with-a-single-source-of-truth)).
- **Capacity is not performance.** High occupancy is not presented as productivity ([D-05](engineering-decisions.md#d-05-branch-aware-capacity-and-time-zones)).
- **Operational scope.** Prices and invoicing are not handled; materials on the deposit slip carry no price. **Documented**

## Product in practice

These screens come from the current code, built and run in an isolated local environment seeded with fictitious data. The company, people, customers, vehicles and figures are invented, and the interface shows a demonstration banner. The interface is shown in its original Spanish. Administration and reception are designed for desktop; the mechanic's view is designed for a phone.

<table>
  <tr>
    <td align="center" width="50%"><img src="assets/alpha-taller-desktop-work-orders.webp" width="420" alt="Alpha Taller work-order history on desktop, listing delivered orders with plate, vehicle, fictitious customer, status, priority, responsible mechanic and received and delivery dates"><br><sub>Work orders and history</sub></td>
    <td align="center" width="50%"><img src="assets/alpha-taller-desktop-kanban-board.webp" width="420" alt="Alpha Taller live workshop board on desktop, with indicators and Kanban columns for pending, in repair, paused and blocked vehicles"><br><sub>Live Kanban board</sub></td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="assets/alpha-taller-mobile-mechanic-timer.webp" width="180" alt="Alpha Taller mechanic view on a phone, showing the current vehicle, a running server-side timer and pause, finish and block buttons"><br><sub>Mechanic's timer on a phone</sub></td>
    <td align="center" width="50%"><img src="assets/alpha-taller-desktop-metrics-overview.webp" width="420" alt="Alpha Taller workshop metrics overview on desktop, with vehicles received and delivered, average stay, on-time deliveries and active, paused and blocked hours"><br><sub>Workshop overview metrics</sub></td>
  </tr>
</table>

## Quality and validation

Unit, database-backed integration and browser end-to-end tests exist, including concurrent "take the same vehicle" scenarios and a multi-browser, multi-device matrix run through emulation. No physical iOS, Android or television device has been tested, and there is no CI. Details and limits are in [Quality and delivery](quality-and-delivery.md).

## AI in this project

| | Status |
|---|---|
| **AI-assisted development**: AI used to build the product | Yes. Co-authorship trailers in the commit history record the participation of AI tools, without quantifying it. **Verified** 13 December 2026 |
| **AI-powered product features**: AI used by the product | None. No AI provider or model library appears in the dependencies or source. **Verified** 13 December 2026 |

The project records mention Claude Code and ChatGPT for assistance. They do not tie each area of work to a particular tool, so this case study does not either. Direction, scope, architecture and release decisions are mine. I remain responsible for correctness, security, data protection and release decisions.

## Limitations and future items

The product is in an early pilot. There is no CI, no physical-device testing is recorded, and the October 2026 records list legal review and server hardening for real personal data as pending; their current status was not re-checked. Order reopening after cancellation is not implemented, and its rules are *under consideration* with the workshop. Row-level security in the database is studied but not enabled; adopting it for a multi-client release is an *internal engineering maintenance* item. No roadmap is committed.

## Documents

| Document | Contents |
|---|---|
| [Engineering decisions](engineering-decisions.md) | Six retrospective decision records, with the order lifecycle and a concurrency sequence (two diagrams) |
| [Quality and delivery](quality-and-delivery.md) | Test strategy, browser and device matrix, historical results, controls and limits |

---

The source code is private. This case study was written for public technical disclosure. It contains no proprietary code, credentials, customer data or infrastructure details. The first workshop is not named because no authorisation to identify it has been recorded.
