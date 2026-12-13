# Stelios: architecture

[Overview](README.md) · **Architecture** · [Engineering decisions](engineering-decisions.md) · [Quality and delivery](quality-and-delivery.md) · [AI-assisted development](ai-assisted-development.md)

This page describes the structure as found in the codebase on 13 December 2026 (**Verified** by inspecting the code and configuration). Inspection shows what is implemented. It does not prove that the implementation is correct in every case. The diagrams are deliberately conceptual, and the reasons behind the main choices are in [Engineering decisions](engineering-decisions.md).

## Overview

| Part | Technology |
|---|---|
| Backend | TypeScript, Node.js, Express, Prisma, MariaDB |
| Frontend | React, Vite, Tailwind CSS, TanStack Query |
| Runtime | Three containers (web, API, database) |

The backend and the frontend are independent projects, each with its own dependencies, tests and image.

## System context

```mermaid
flowchart LR
    admin["Centre administrator"]
    trainer["Trainer<br/>(phone or tablet)"]
    subgraph stelios["Stelios"]
        web["Web app<br/>(SPA)"]
        api["API"]
        db[("Relational<br/>database")]
    end
    admin --> web
    trainer --> web
    web -- "HTTPS, JSON" --> api
    api --> db
```

Trainers use Stelios mainly during sessions, on a phone. Administrators manage trainers, clients, permissions and the exercise library. Clients do not log in: their trainer records the data.

## Backend

```mermaid
flowchart TB
    main["main<br/>composition root"]
    http["interfaces / http<br/>routes, middleware, OpenAPI"]
    infra["infrastructure<br/>Prisma repositories, JWT, hashing"]
    app["application<br/>use cases, DTOs, ports"]
    domain["domain<br/>entities, rules, repository contracts"]
    main --> http
    main --> infra
    http --> app
    infra --> app
    app --> domain
    infra -. "implements contracts" .-> domain
```

- **Inward dependencies.** The domain and application layers do not depend on the web framework, the ORM, security libraries, the file system or environment variables.
- **One class per use case.** Each business operation is a use-case class.
- **Single composition root.** Adapters are wired to ports in one place.
- **Enforced in CI.** An [architecture test](quality-and-delivery.md#testing-strategy) checks these rules on every change.

## Frontend

```mermaid
flowchart LR
    appLayer["app<br/>routing, pages, shell"] --> features["features<br/>one folder per capability"]
    appLayer --> shared["shared<br/>API client, auth session, UI kit"]
    features --> shared
```

- **Import direction.** Pages compose features, and features build on shared code. A test enforces the direction: shared code never imports features, and neither features nor shared code import the app shell.
- **Mobile-first screens.** They are designed for a 375 px viewport first, with bottom navigation and 44 px touch targets.
- **Installable, but online only.** The app has a web manifest, but it does not work offline.

## Multi-tenancy and tenant isolation

A tenant is a training centre. A user account is global, and each **membership** links a user to a centre with a role and permissions.

```mermaid
erDiagram
    ORGANIZATION ||--o{ TENANT : groups
    TENANT ||--o{ MEMBERSHIP : has
    USER ||--o{ MEMBERSHIP : holds
    TENANT ||--o{ CLIENT : owns
    TENANT ||--o{ ROUTINE : owns
    TENANT ||--o{ TRAINING_SESSION : owns
    MEMBERSHIP {
        enum role "ADMIN or TRAINER"
        bool canManageClients
        bool canManageExercises
        bool canManageRoutines
        bool canManagePlans
    }
```

*Simplified model: the entity names are generic and only the access-control fields are shown.*

The isolation mechanisms are:

1. **Tenant on the data.** Tenant-owned tables carry a tenant identifier.
2. **Tenant from the token.** The tenant in scope comes from the verified access token, never from request parameters.
3. **Scoped use cases.** Use cases receive the tenant and load records within it before acting on them.
4. **Tested on selected paths.** Unit tests cover cross-tenant rejection in selected use cases, and integration tests cover access control and permissions. This is not an exhaustive audit of every operation.

Isolation is enforced in the application layer over a shared schema. There is no database-level row security ([D-02](engineering-decisions.md#d-02-multi-tenant-saas-on-a-shared-database)).

## API-first design

The API is described by an OpenAPI 3.0 document maintained alongside the code and served with interactive documentation. An integration test checks:

- that the documented methods and paths match the routes declared in the main route modules;
- that operation IDs are unique, path parameters are consistent and references resolve;
- that tenant-scoped operations declare authentication, roles and their 401 and 403 responses;
- the required fields and permissions of selected operations.

It does **not** validate request or response bodies against the handlers, so some kinds of drift between contract and implementation can go unnoticed. The frontend uses a hand-written client, and the API has no version prefix ([D-04](engineering-decisions.md#d-04-api-first-with-a-maintained-openapi-contract)).

## Authentication and authorisation

```mermaid
sequenceDiagram
    participant U as User
    participant W as Web app
    participant A as API
    U->>W: Sign in
    W->>A: Credentials
    A-->>W: Centre selection token and list of centres
    U->>W: Choose centre
    W->>A: Select centre
    A-->>W: Access token for user, centre and role
    W->>A: API calls with the access token
    Note over A: Check token, role and permission
```

- **Hashing.** Passwords are stored as salted hashes.
- **Centre selection.** Users who belong to several centres choose one after signing in. All other calls are scoped to one user, one centre and one role.
- **Layered checks.** Requests are authenticated by token, administrative operations confirm the current role, and use cases check a specific permission.
- **Permissions by role.** Administrators hold every permission. Trainers receive explicit permissions for clients, exercises, routines and plans.

## Deployment

```mermaid
flowchart LR
    user["Browser"] -- HTTPS --> proxy["Reverse proxy<br/>(TLS)"]
    subgraph host["Application host · containers"]
        web["Web container<br/>static SPA + API proxy"]
        api["API container"]
        db[("Database container<br/>persistent volume")]
    end
    proxy --> web
    web --> api
    api --> db
    ci["Release workflow"] -. "scripted deploy" .-> host
```

- **Hosting.** The containers run on a single host, behind a reverse proxy that terminates TLS. The web image runs a non-root server.
- **Release steps.** Each release runs migrations as a separate step, then checks health endpoints. Destructive migrations and data imports are never run automatically.
- **Rollback.** Backup and rollback procedures are documented (**Documented**). Release controls are covered in [Quality and delivery](quality-and-delivery.md#releases).

Hostnames, paths, accounts and secrets are deliberately left out.

## Trade-offs

| Choice | Benefit | Cost |
|---|---|---|
| Clean Architecture | Business rules can be tested without infrastructure | More files and indirection |
| Application-level tenancy | Simple operation and migrations | Depends on consistent scoping in every use case |
| Single host | Low cost, simple operation | No horizontal scaling or failover |
| Responsive web app | One codebase for every device | No offline mode, limited device integration |
| Hand-written contract and client | No generation toolchain | Partial drift detection only |
| MySQL 8 in CI, MariaDB in production | Standard CI service | Engine differences are not tested |
