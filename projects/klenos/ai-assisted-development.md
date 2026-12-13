# KLENOS: AI-assisted development

[Overview](README.md) · [Architecture](architecture.md) · [Engineering decisions](engineering-decisions.md) · **AI-assisted development**

## Two different things

| | Status in KLENOS |
|---|---|
| **AI-assisted development**: AI used to build the product | Used throughout the project. `Co-Authored-By` trailers in the Git history show the participation of AI tools, without quantifying it (**Verified** on 13 December 2026). |
| **Implemented recommendation engine** | A deterministic rule set ([D-02](engineering-decisions.md#d-02-deterministic-versioned-engine-with-frozen-history)). On 13 December 2026 the source imported only Apple frameworks, with no model API, network code or on-device model framework (**Verified**). This case study does not present runtime AI inference as evidence. |
| **AI-generated illustrations** | Static exercise images generated with an AI image tool and reviewed by the owner (**Documented**, [D-05](engineering-decisions.md#d-05-bundled-exercise-images-generated-and-reviewed-by-the-owner)). |

The public product page describes AI-proposed routines (**Documented**, owner's public description). That framing is respected here and kept apart from the implemented engine.

Everything below concerns AI-assisted development.

## Human-led product direction

I defined the problem, the scope, the architecture, the decisions and the exclusions. Examples are the choice of a deterministic engine, the local-first scope and the list of what is out of scope. Agents implemented, reviewed and documented within boundaries I set. They did not fix the direction or approve changes.

## Tools

The project records name Claude Code as the agent environment: the versioned instruction file is addressed to it, and a local folder for its isolated worktrees is excluded from Git. The commit trailers name a Claude model (**Verified**). ChatGPT generated the exercise images, with the owner reviewing each one (**Documented**). The records do not tie the other areas of work to a particular tool, so this case study does not either.

## Multi-agent coordination

The project documents a plan in which a main agent acts as orchestrator and integrator, and specialist agents work in parallel (**Documented**). The tool count is not the point. The structure is.

```mermaid
flowchart TB
    A["Contracts and skeleton: shared types, signatures, stubs that compile"] --> B[Specialist agents in isolated worktrees]
    B --> B1[Engine]
    B --> B2[Catalogue]
    B --> B3["Data, Health, export"]
    B --> B4[Interface]
    B --> B5["Docs, security, store"]
    B1 --> C[Integration in order of coupling]
    B2 --> C
    B3 --> C
    B4 --> C
    B5 --> C
    C --> D["Independent review, read-only"]
    D --> E[Fixes and full verification]
```

Practices described in the plan:

- **Contracts first.** One commit fixes the shared types, public signatures, the project skeleton and compiling stubs, so every agent starts from a green tree.
- **Exclusive file ownership.** Each agent owns a defined set of paths. An agent that needs a contract change proposes it in its report instead of making it.
- **Isolation.** One Git worktree and one branch per agent, with separate build and test output folders so parallel runs do not collide.
- **Report protocol.** Each agent ends with a commit and a short report that lists files changed, the verification commands with their literal results, proposed contract changes and pending items.
- **Ordered integration.** Branches are merged from least to most coupled, with the package and app tests run after each merge.
- **Independent review.** A read-only agent reviews correctness, privacy, accessibility and consistency between documents and code, without relying on the authors' conclusions.

What Git confirms (**Verified** on 13 December 2026): a contracts-and-skeleton commit precedes all other work, 19 merge commits integrate separate branches, some branches carry agent worktree names, and two merge commits integrate corrections from the independent review. What it does not confirm: which agent did what. This case study therefore describes the plan and the integration pattern, not an audited split of work.

## Governance

- **Versioned instructions.** The root instruction file for agents sets the toolchain, the structure and the rules: shared contracts change only with coordination and a decision-log entry, the engine must not read the clock or use randomness, an engine rule change raises the algorithm version, a storage model change needs a new schema version and a migration step, the interface writes only through the repository, and no personal data goes into logs.
- **No invented results.** Instructions require the progress and testing documents to reflect only what was executed, with date, environment and result. **Documented**
- **Safety content.** Instructions require training guidance without medical advice and a prompt to consult a professional on pain. **Documented**
- **Local verification, not CI.** The instructions give the commands to run the package and app tests. They are run locally, as described in [Quality and verification](architecture.md#quality-and-verification), and nothing enforces them automatically.

## Human accountability

I remain responsible for correctness, security, data protection and release decisions. The co-author trailers are a transparency measure. They are not a measure of productivity or of the share of work done by AI. The project has no continuous integration and no external reviewers, so my own review and the local test runs are the main checks, together with the independent agent review.

## What I take from this

These are personal judgements, each based on a visible practice, and not measured results.

- Fixing contracts before parallel work gives agents a shared, compilable starting point. I would repeat that step.
- Asking agents for literal command results is what allows a project log that records only what was executed.
- A deterministic core with a pinned fingerprint makes agent-written changes to the rules visible, because a change in output changes the fingerprint.
- Parallel agents need a single point that decides when contracts change. Here the plan gives that role to the main integrating agent, working under my direction.
