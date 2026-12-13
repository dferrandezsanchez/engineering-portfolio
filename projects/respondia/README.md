# Respondia

**A pre-launch subscription service for local businesses whose Google reviews go unanswered.**

Evidence: **Verified** (checked against a primary source on the stated date) · **Documented** (stated in project records, not re-checked). Future items carry a status such as *under consideration*. They are not commitments.

This case study covers what exists today: sign-up, a trial-and-subscription flow on a hosted payment page, a passwordless customer area and the automation that keeps them consistent. The AI-written replies the service describes are not implemented in the code.

## At a glance

| | |
|---|---|
| **Status** | Pre-launch; payment and subscription flows configured, no customers evidenced |
| **Users** | Prospective business customers (B2B only, by a documented product decision) |
| **Role** | Sole human developer of the repository: product, architecture, implementation and release decisions |
| **Stack** | Next.js, TypeScript, SQLite, n8n, Stripe Checkout and Billing Portal, SMTP email |
| **Engineering evidence** | 50 commits (6 November to 5 December 2026), 11 version tags, tag-driven deployment |

## The problem and the value

Local businesses are judged on their Google reviews, and replying regularly takes time they lack. The intended service is a subscription where the owner delegates replies and keeps control of the tone.

Before any reply is generated, a service has to sell a subscription, run a trial, keep payment and account state consistent and show the customer where they stand. That is what was built first, and it is the evidence offered here.

## Contribution

I am the sole human developer. I am responsible for the architecture, implementation, technical decisions and code validation, and I used AI-assisted development. This section describes contributions only, not business ownership. **Verified:** the Git history has one human author. Commercial and legal questions are recorded as pending with other people.

**Implemented (Verified):** a landing page and four-step sign-up; hosted Checkout with a 14-day trial; a customer area (service status, business details, billing through the provider's portal); email-link access; a token-protected endpoint for account updates.

## Product in practice

<p>
  <img src="assets/respondia-public-site-hero-desktop.webp" alt="Desktop hero of the public Respondia site: a map with business pins and an example review card with a sample owner reply" width="560">
  &nbsp;
  <img src="assets/respondia-public-site-hero-mobile.webp" alt="Mobile hero of the public Respondia site with the headline, trial button and the top of the example review card" width="180">
</p>

<sub>Hero of the public marketing site, in its original Spanish; not the customer area. The business, review and reply are labelled illustrative examples (the owner confirms the establishments are fictitious; **Documented**), and the reply illustrates the intended service rather than output from a running system. Captured mid-animation; images dated 9 December 2026, from the personal site.</sub>

## How the subscription works

The web application never talks to the payment provider and holds no payment keys. n8n is the only component that does, and the two sides call each other with different tokens. The sign-up and notification workflows exist only inside n8n (**Documented**); the other three are in the repository (**Verified**).

```mermaid
sequenceDiagram
  participant C as Customer
  participant W as Web application
  participant A as n8n
  participant P as Payment provider
  C->>W: Submit sign-up
  W->>A: Sign-up data
  A->>P: Create Checkout session with trial
  A-->>W: Checkout address
  C->>P: Start trial on hosted page
  P-->>C: Return with session identifier
  C->>W: Open return route
  W->>A: Verify session identifier
  A->>P: Query the session again
  Note over A: Complete, right product, recent
  A-->>W: Account data
  Note over W: Upsert account, one use per purchase
  W-->>C: Signed in to the customer area
  P-)A: Later subscription events
  A->>W: Synchronise account state
```

## Engineering decisions

These are retrospective summaries written in December 2026. They are not architecture decision records from the time each decision was made. Alternatives appear only where the project documented them.

| ID | Decision | Status |
|---|---|---|
| D1 | n8n as the only component that talks to the payment provider | In force |
| D2 | Passwordless access and a single-file database behind one module | In force |

### D1. n8n as the payment boundary

- **Context.** Account state must follow subscription state, and the payment account must only affect this product's prices.
- **Decision.** The web holds no payment keys. n8n calls the provider and calls one token-protected web endpoint to create or update accounts. Account sync is a separate workflow from the one that sends emails, and test-mode and live-mode workflows are separate copies.
- **Rationale.** A failure in one workflow should not affect the other, and sync should read from the provider rather than from a table another workflow updates.
- **Alternatives.** A new workflow was chosen instead of extending the notification one.
- **Trade-offs.** Part of the system lives in n8n, outside the deployment pipeline, and copies must be kept in step by hand.
- **Evidence.** Notifications are only triggers, re-queried from the provider; sync is idempotent and matches accounts by subscription, customer, then email. **Verified**. The live-mode copies are **Configured**; I found no record of an end-to-end test with a real payment.

### D2. Passwordless access and a minimal data layer

- **Context.** Early-stage service, low volume, no wish to hold passwords.
- **Decision.** A short-lived, single-use email link, spent through a button, with only hashes stored and a rate limit per address. One database file behind one module.
- **Rationale.** Email scanners may open links before the person does; the module is the one layer that would change for a server database.
- **Trade-offs.** One process only, because of the single-writer database; backups sit on the same server unless copied elsewhere.
- **Evidence.** **Verified** (access and database modules, deployment configuration).

## Quality and delivery

**Verified.** There are no automated tests in the repository. The pipeline runs lint, a production build and a type check, deploys, then checks the published pages, that the customer area redirects unauthenticated visitors, and that the published version matches the tag (**Checked through CI**). The latest tag run (5 December 2026) succeeded; of 11 tag runs, the first failed and later ones succeeded. These controls reduce the risk of an unverified deployment and make deviations visible. They do not make an unverified deployment impossible. Rollback by re-running an older tag is **Configured**.

## AI in the product and in the process

| | Status |
|---|---|
| **AI-assisted development**: AI used to build the product | Yes. Claude co-author trailers in the Git history show that AI tools took part; they are transparency, not a measure of the work |
| **AI-powered product features**: AI used by the product | **None.** **Verified:** no model call, SDK or prompt exists in the source or automation code |

The public pages and legal texts describe AI-written replies and name a model provider; those describe the intended service. Automated reply generation with human review is an *exploratory product hypothesis*, and reading and publishing reviews through the Google Business Profile API is *under consideration*, pending an access request not recorded as granted. The records do not tie areas of the work to particular tools, so this case study does not either. I remain responsible for correctness, security, data protection and release decisions.

## Limitations

- No automated tests in the repository.
- The central promise (AI replies, a turnaround time) is unvalidated and has no code.
- Legal texts await professional review.

---

The source code is private. This case study was written for public technical disclosure. It omits proprietary code, credentials, customer information, prices, infrastructure details and internal identifiers. Statuses are as of 13 December 2026 and may change.
