# Stelios: AI-assisted development

[Overview](README.md) · [Architecture](architecture.md) · [Engineering decisions](engineering-decisions.md) · [Quality and delivery](quality-and-delivery.md) · **AI-assisted development**

## Two different things

| | Status in Stelios |
|---|---|
| **AI-assisted development**: AI used to build the product | Used throughout the product lifecycle (**Documented**) |
| **AI-powered product features**: AI used by the product | **None.** On 13 December 2026, no AI SDKs, model APIs or model calls were found in the codebase (**Verified**). Routine suggestions remain an *exploratory product hypothesis*. |

Everything below concerns AI-assisted development.

## Human-led product direction

I defined the problem, the scope, the architecture, the priorities and the releases. AI helped me to explore, draft, implement and review. It did not set the direction or approve changes.

## Where AI was used

The project records mention eight AI tools: ChatGPT, Claude, Claude Code, Codex, Gemini, Kiro, OpenCode and Stitch (**Documented**). Together they supported research and planning, product definition, UX and architecture analysis, implementation, testing, technical review and documentation. The records do not tie each of these areas to a particular tool, so this case study does not either.

Implementation is the exception. Pull requests and repository metadata show that Claude Code and Codex made code changes in the repository (**Verified**).

What matters is the method, not the number of tools. Whichever tool was involved, the work followed the same governance, review and validation described below, and responsibility for the product and its technical decisions stayed with me.

## Iterative method

1. **Plan** the change: the problem, the affected modules and the validation required.
2. **Implement** in small increments on a dedicated branch.
3. **Validate** locally with the commands CI runs.
4. **Review** the diff and open a pull request.
5. **Merge** after a green CI run, then release through a version tag.

This is a disciplined iterative workflow, **not formal Spec-Driven Development**: no versioned specification documents drive implementation (**Verified**).

## Agent instructions and governance

One versioned instruction file is the source of truth for people and agents alike. The agent-specific files simply point to it. It defines:

- the architecture rules and their dependency direction;
- the validation commands that must pass;
- the API and production rules, such as keeping the contract current and never running destructive migrations automatically;
- the Git and documentation conventions;
- five review procedures: architecture review, API contract, quality audit, product UI and production readiness.

These procedures are documented practice, not automated checks (**Verified**).

## Review and validation

- **Rules backed by tests.** The architecture rules in the instructions are also enforced by [tests](quality-and-delivery.md#testing-strategy).
- **Same gates for everyone.** Every change goes through a pull request and the [quality gates](quality-and-delivery.md#quality-gates). AI-assisted and manual changes face the same checks.
- **Small scope.** Changes are kept small, with Conventional Commits and documentation updated alongside behaviour. Larger features, such as permissions, were delivered across several pull requests (**Verified**, change history).

## Human accountability

AI-assisted commits carry a co-author trailer, for transparency. It shows where AI was involved. It is not a measure of productivity or of AI's share of the work.

I remain responsible for correctness, security, data protection and release decisions.

## Lessons learned

These are my own conclusions, each grounded in a practice that is visible in the project. They are judgements, not measured results.

1. **Instructions need enforcement.** Written rules guide both agents and people, and automated tests make the important ones hard to break.
2. **One source of truth for agents.** A single versioned instruction file avoids contradictory guidance between tools.
3. **Small changes keep AI output reviewable.** Focused branches and pull requests keep each diff small enough to review properly.
4. **CI is the common standard.** The same objective gates apply whoever, or whatever, wrote the change.
5. **Human-led, user-informed product direction.** Priorities came from my judgement and from pilot feedback, not from what the tools could generate ([D-08](engineering-decisions.md#d-08-evolution-driven-by-pilot-feedback)).
6. **Process controls must be explicit.** When the platform enforced less, the safeguards had to be written down and automated as explicit controls ([controls](quality-and-delivery.md#controls-by-type)).
