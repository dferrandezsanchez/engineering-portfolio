# Stelios: quality and delivery

[Overview](README.md) · [Architecture](architecture.md) · [Engineering decisions](engineering-decisions.md) · **Quality and delivery** · [AI-assisted development](ai-assisted-development.md)

This is the reference page for testing, CI/CD and release controls. The latest results come from **one** CI run. Historical figures are listed separately, and figures from different runs are never combined.

## Testing strategy

| Level | Scope | Tooling |
|---|---|---|
| Unit | Domain rules and use cases with stubbed ports; frontend components and hooks | Vitest, Testing Library (jsdom) |
| Integration | HTTP routes, persistence, access control and permissions, against a real MySQL-compatible database | Vitest, Supertest, Prisma |
| Contract | OpenAPI document compared with the declared routes ([scope](architecture.md#api-first-design)) | Integration test |
| Architecture | Backend layer rules and frontend import direction | Source-scanning tests |
| End-to-end (browser) | None | Not implemented |

The architecture tests check source imports. They do not build a full dependency graph. In the backend, the inner layers must not reference the web framework, the ORM, security libraries, the file system, environment variables or error monitoring, and the HTTP adapters must not reach persistence directly.

## Latest verified results

**Verified** · single CI run on the main branch, 13 December 2026

| Part | Test files | Tests | Statements | Branches | Functions | Lines |
|---|---|---|---|---|---|---|
| Backend | 49 | 293 passed | 94.27 % | 87.46 % | 98.27 % | 96.26 % |
| Frontend | 48 | 262 passed | 94.96 % | 87.59 % | 95.36 % | 96.25 % |
| **Total** | **97** | **555 passed** | | | | |

The build fails if function coverage drops below **95 %**. The other coverage figures are reported but not enforced. Coverage shows which code the tests execute. It does not prove that the product behaves correctly for its users.

**Historical figures** (**Documented** in the project's quality audits, not re-run):

| Date | Backend | Frontend |
|---|---|---|
| 1 Dec 2026 | 260 tests; lines 95.92 % | 232 tests; lines 97.02 % |
| 4 Jul 2026 | 167 tests across both parts; lines 91.84 % | lines 95.81 % |

## Quality gates

The CI job **Lint, test, coverage and build** runs on every pull request and every push to main:

1. Scan the full Git history for secrets.
2. Start a database, generate the ORM client and apply the migrations.
3. For the backend and then the frontend:
   - lint, including SonarJS rules and a cognitive-complexity limit;
   - test with coverage;
   - build with type-checking;
   - audit production dependencies, failing at moderate severity or above.
4. Validate the Docker configuration and build both images.

Actions are pinned to commit SHAs, and the workflow token is read-only. Dependabot proposes grouped weekly updates.

The job passed on main on 13 December 2026, including the secret scan (**Verified**). A passing audit does not mean the product has no vulnerabilities. Development-dependency advisories and Dependabot alerts are tracked separately.

## Controls by type

Since 13 December 2026 the repository has been private on GitHub Free. On this plan, some server-side protections are not available, such as enforced branch rules and the platform's own secret scanning. The equivalent safeguards are implemented as explicit controls. The table groups them by type and shows how far each one has been verified:

- **Configured:** in place, but not yet exercised end to end.
- **Checked through CI:** ran successfully in CI on main.
- **Negative test:** a restriction confirmed by attempting what it should block.
- **Pending a real release:** awaiting end-to-end validation in the next release.

| Type | Control | Verification status |
|---|---|---|
| Contribution rules | Changes reach main through pull requests with a validation checklist | Agreed practice, not a technical block |
| Automated checks | The CI job above, on every pull request and every push to main | **Checked through CI** on main, 13 December 2026 (**Verified**) |
| Preventive (local) | Git hooks covering the main branch, release-tag format and secrets in staged changes | **Configured**. They depend on each local setup. |
| Detective (after push) | A main-branch guard that flags changes made outside the agreed process, and the secret scan of the pushed history | **Checked through CI** on main, 13 December 2026 (**Verified**) |
| Deployment restrictions | A protected environment that accepts only release tags | **Negative test** on 13 December 2026: a non-release branch was rejected (**Verified**) |
| Release verification | Tag checks and a secret scan inside the release workflow | **Configured** on 13 December 2026. **Pending a real release.** |

**These controls are not equivalent to server-side enforcement.** Most of them detect a problem rather than prevent it. They reduce the risk of an unverified deployment and make deviations visible. They do not make an unverified deployment impossible.

## CI/CD workflow

The established workflow is shown below. It describes the agreed process. It does not claim that every alternative path is technically impossible.

```mermaid
flowchart TB
    dev["Feature branch"] --> pr["Pull request<br/>+ checklist"]
    pr --> ci{"CI job"}
    ci -- pass --> merge["Merge to main"]
    merge --> guard["Main branch guard"]
    merge --> ci2["CI on main"]
    ci2 --> tag["Semantic version tag"]
    tag --> verify{"Release verification"}
    verify -- pass --> env["Protected<br/>deployment environment"]
    env --> deploy["Scripted deploy,<br/>migrations, health checks"]
```

## Releases

Releases use semantic-version tags, from the first alpha versions up to v1.3.0.

**Historical releases** (**Verified**): v1.1.0 (17 November 2026), v1.2.0 (20 November 2026) and v1.3.0 (4 December 2026) were deployed by the release workflow as it stood at the time. That workflow:

- re-ran the quality suites and the Docker validation;
- checked that the tagged commit belonged to main;
- deployed through the protected environment.

**Controls added on 13 December 2026.** These are configured, but not yet exercised by a real release:

- a tag check that validates the tag and requires a green CI run on main for the tagged commit;
- a secret scan inside the release workflow.

**Negative test.** On 13 December 2026, a deployment attempt from an ordinary branch was rejected by the protected environment (**Verified**).

**Pending.** The full path, from a real release tag through the new checks to deployment, will be validated with the next version.

There are no published release notes or changelog. Adding them is a *delivery process improvement* under consideration.

## Secret detection

Gitleaks runs in CI and, since 13 December 2026, in the release workflow:

- It is pinned to a fixed version and verified against its published checksum.
- Reviewed findings, such as test fixtures, are accepted by fingerprint. No detection rule is disabled.
- When the scan was introduced, every historical finding was reviewed and classified as a false positive.
- On 13 December 2026 the scan of main checked 90 commits and reported no leaks (**Verified**).

This is the result of that scan with its current rules. It does not guarantee that no secret exists.

## Known limitations

- **No end-to-end browser tests.**
- **Only function coverage is enforced.**
- **MySQL 8 in CI, MariaDB in production.** Engine differences are not tested.
- **Different Node.js major versions in CI and in the container images.** Aligning them is *internal engineering maintenance*.
- **Production-only dependency audit.**
- **Branch and secret controls are mostly detective** while the repository is private on GitHub Free.
- **The release checks added on 13 December 2026 have not yet run on a real release.**
