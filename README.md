# Consultative Sales Assistant — Staged-Rollout Architecture

Public showcase of the safety architecture behind moving a live, multi-channel WooCommerce sales assistant from a single prompt-driven model toward a deterministic, auditable sales-decision engine — without a big-bang change to a system that is already holding real customer conversations across the web and messaging channels.

Showcase 0.2.16 covers recovery after a business inbox loses its live connection. A cached conversation list can remain visible during an outage. The assistant checks for fresh network activity, reconnects when the inbox is idle and verifies the intended conversation before sending. When a new question replaces a previous message preview, the earlier attempt no longer delays the next eligible answer. Operators retain control of paused conversations and human handoffs.

## Comparing a watch the customer already owns

Showcase 0.2.2 documents a correction to the feature comparison. In a live request for a different dial colour, the first recommendation came from the same model family. The reply identified a date display on both watches, luminous hands in one listing and a countdown timer in the other. Each claim came from the corresponding catalogue entry.

After confirming a phone number in a private Telegram conversation, a customer can return to the same chat to ask about a previous purchase. Signing out or changing the linked number requires fresh verification.

The assistant uses the purchased watch as the starting point for recommendations. When the model is clear, it checks for available colour variants and compares recorded case dimensions and features. When two purchases fit, it asks the customer to pick a reference. A public catalogue check on the running assistant returned three purchase links and placed a variant with a documented dial colour change first. Private-access checks passed after installation. Verification across a restart was exercised with synthetic accounts.

## Customer contact and verified personal context

The installed correction separates saving a contact number from proving account ownership. A new visitor can leave a number without triggering a message or merging customer profiles. A request for personal orders, loyalty information or marketplace submissions then starts verification using that conversation's saved number. Public watch advice remains available without a number.

The same customer flow applies when an account also has operational roles: verification grants only its own customer information, never an administrative login or another customer's records. Saved labels and previous assistant replies are not confirmed names. Verified order answers include actual products, brands and references, with bounded searches through older orders. Seller guidance explains background, lighting, focus and detail photos.

Validation passed 59 Python tests, eight synthetic media/handoff checks and 69 isolated commerce integration checks. The web handlers were exercised with the Telegram integration's payload format and mocked external transports. Tests cover persistent unverified contacts, no message on contact capture, unchanged permissions, no login session and cross-account denial. Runtime files and service health were verified after installation. Real SMS delivery and the complete customer conversation remain owner-initiated acceptance checks; no real customer message was sent for testing.

## Confirmed purchase history and completed replies

A follow-up correction separates confirmed purchases from failed checkout attempts and includes counter invoices linked to the verified customer. Responses identify the source, date, recorded status and watch reference. Explicit failed-order tracking remains available. The Telegram connector also stops sending keyword-triggered product announcements before the assistant has completed its work; empty or cancelled requests leave no placeholder.

The correction passed 62 assistant tests, eight media/handoff checks, 81 isolated commerce checks and six connector delivery tests. A read-only candidate evaluation verified the corrected sources. The approved correction is installed. Exact runtime files, service health, private-access denial, connector startup and dashboard authentication were verified. Real customer delivery remains an acceptance boundary. No real customer message was sent for testing.

## Seller registration without a retail-price detour

The installed correction helps marketplace sellers continue when they do not know a watch's new retail price. It explains the form's proposed sale price and subsequent expert review, supplies the registration link and gives a concise photography reminder. Recent conversation context handles short follow-ups without turning buyer-price or repair questions into seller registration. Private account verification remains separate.

Seventy isolated checks and eight media/handoff checks passed, including native and account/web entry points with mocked external boundaries. Approved installation is complete. Exact runtime files, service health, seller follow-up responses and private-access boundaries were verified using internal requests. Complete real-customer delivery remains untested; no real customer message, model call or financial record was created for testing.

## Current milestone

Version 0.2.0 documents an installed upgrade for verified customer context. A customer can ask about a marketplace submission or loyalty account, verify access to their mobile number, and receive facts from the store's existing systems. A number mentioned in a conversation cannot select a private customer record. Installed files, service health and live authentication boundaries were checked; real customer message delivery remains unverified.

Verification runs before the language model, conversation history and human handoff. Codes and access proofs are excluded from those paths. Personal access is tied to the verified conversation and expires. Anonymous web conversations continue to use the account portal for private information until a trusted web-session binding exists.

Marketplace drafts, submitted reviews, publication and physical authenticity remain separate facts. Loyalty points, wallet credit and tier progress also remain separate, so a sales reply cannot imply that points advance a purchase-based tier. Internal staff notes and other customers' records are excluded. Dated, minimal commerce snapshots can support existing management profiles without becoming a new financial authority or silently merging conflicting accounts.

The upgrade also fixes profile synchronization acknowledgement: a failed or partial batch no longer advances the export cursor and silently drops records. Retries retain the last confirmed position.

Validation passed 41 Python unit/regression tests, eight media/handoff checks and 40 isolated commerce/identity integration checks. The identity component also passed static analysis, foundation and channel checks, packaging gates and its hosted security workflow. Concurrent requests, replay, account ambiguity, cross-customer denial and failed writes were exercised. Live start/cancel, private-access denial and anonymous web boundaries passed without sending customer messages. These results do not establish live provider delivery or every external channel's end-to-end behavior.

## Previous deployed milestone

Version 0.1.1 documented rollout discipline. A set of deterministic safety guards was deployed to Production **switched off**, proven inert against live traffic, and only then raised behind independent, conversation-sticky feature flags. The consultative decision engine ran in shadow, and for a small fraction of real conversations as prompt-level and post-response guardrails. No prompt, model, pricing rule, or customer record was replaced in a single step.

No proprietary prompt, business rule, credential, or customer data appears in this repository. It describes how the change was made safe, not what the assistant says.

## What this milestone delivers

- A read-only, evidence-based audit that named the actual causes of weak behavior before a line of production code was touched
- Deterministic safety guards that only ever *remove* unsafe behavior, deployed inert and canaried one feature at a time
- A fail-closed transaction-claim guard: no "order placed", "paid", or "reserved" reaches a customer without a matching successful tool result
- A post-purchase boundary that closes the sales cycle once a customer has bought and confirmed delivery
- Follow-up messages revalidated at send time against the current purchase state
- Persisted purchase-lifecycle state, isolated from the customer profile store
- A privacy-safe event stream — hashed conversation and product identifiers, whitelisted fields — that separates a control cohort from a candidate cohort
- Feature-level automatic rollback, and a regression and adversarial-review suite that gates every stage

## A governor that ships switched off

The safest moment to discover that a new guardrail is wrong is before it can touch a customer. So every deterministic guard was written to be deployed to Production doing nothing at all: the flags default to an empty allowlist and zero percent, and the deploy itself is verified to change no live reply. Only once the running service was observed to be genuinely inert were the guards raised — and even then, the ones that merely *suppress* unsafe output went first, because a guard that can only remove a bad answer cannot introduce a worse one.

State capture was allowed to run from the first deploy, because writing to an isolated store changes nothing a customer sees. By the time a gate was switched on, the state it needed to decide had already been accumulating.

## The claim that must never ship

A sales assistant that says "your order is placed" when nothing was placed is worse than one that says nothing. The transaction-claim guard treats every such phrase — placed, reserved, paid, invoiced, shipped — as forbidden unless the current turn produced a matching successful tool result. It is fail-*closed*: if the guard itself errors and cannot prove the claim is backed, the claim is replaced with a safe holding message rather than allowed through. The one thing it will never do on failure is let an unverified financial or order claim reach the customer.

## Selling after the sale is over

The audit found the assistant continuing to pitch products after a customer had thanked it, said goodbye, or confirmed their watch had arrived — because nothing in the live path knew a purchase had happened. Purchase and delivery are now persisted as an explicit lifecycle, sourced with priority (a successful tool beats a store status beats an explicit customer message beats a text inference), and an ambiguous signal is deliberately not treated as proof. A deterministic gate reads that state before the model is prompted: past delivery, product search and sales calls-to-action are refused and the assistant is steered to acknowledgement and support, and a new sales cycle opens only on an explicit new-purchase intent. The same state revalidates every follow-up at send time, so a nudge queued before a purchase is suppressed rather than delivered after it.

## A stateful guard must know whose state it is reading

Every gate that remembers something — that a purchase completed, that a product was rejected — is only as safe as the identity it keys that memory on. When a request arrives without a stable channel-and-identity key, the honest answer is not to guess but to admit the conversation is anonymous. The alternative, quietly folding every unidentified visitor into one shared record, lets a single customer's confirmed delivery close the sales cycle for strangers, so the assistant describes products it then never sends. Stateful guards now require a real identity before they persist or read anything, and fail open when there isn't one: an anonymous conversation is never gated and always gets recommendations, while identified conversations keep the full lifecycle. A guard that cannot say whose past it is acting on does not act on it.

## Deciding in the open, not inside the prompt

The original assistant made its sales decisions inside a large persona prompt: several rules independently insisted on a call-to-action, and product recommendations arrived before the customer's need was understood. The redesign moves the *decision* — ask a clarifying question, recommend a bounded set with reasons, recover from a dead end, or hand off — into a deterministic engine, and leaves the model to write within a contract it does not get to override. That engine reached real conversations as a five-percent, conversation-sticky canary, so a customer is only ever on one side of the experiment and never switches mid-conversation.

## What we measured before we changed anything

The change began with a read-only audit that was not allowed to modify a single file, and every claim in it had to be backed by real behavior. It found that roughly half of live replies carried a sales call-to-action, that the live model and the consultative engine agreed on only a small minority of turns, and that recommendations were frequently made before the need was understood. Those numbers, not an opinion, set the order of the fixes.

## Guards you can retire one at a time

Each canaried capability carries its own flag and its own rollback. A hard trigger — an unsupported transaction claim, a product pitched into a post-purchase turn, a follow-up sent after a purchase — returns only the offending feature to zero percent, writes an incident record, and leaves every other guard and the proven-safe path untouched. Aggregate triggers watch candidate error rate and latency against the control cohort. The customer's conversation is never stopped, and the transaction guard stays fail-closed throughout.

## What the architecture improves

- Sales decisions made by a deterministic, testable engine instead of competing rules inside one prompt
- A live cycle that knows when a purchase is complete, and stops selling into it
- Follow-ups validated against current state at send time rather than fired on a timer
- Financial and order claims that are provably backed by a tool result or are not made at all
- Rejected products excluded from later recommendations, and zero-price "call for availability" items reported as unavailable rather than in stock
- Progressive delivery: shadow first, inert deploy, per-feature canary, conversation-sticky assignment, feature-level rollback
- Privacy-safe measurement that never records raw customer text, contact details, or real identifiers

## High-level boundary

```mermaid
flowchart LR
    Customer[Customer message] --> Guards[Deterministic safety guards]
    Guards --> Purchase[(Isolated purchase-lifecycle state)]
    Guards --> Decision[Consultative decision engine · canary]
    Decision --> Model[Model writes within a contract]
    Model --> Validator[Fail-closed transaction guard]
    Validator --> Reply[Customer reply]
    Guards --> Events[(Privacy-safe control/candidate events)]
    Events --> Rollback[Feature-level auto-rollback]
```

## Safeguards

- Guards deploy inert and are proven to change no live reply before any flag is raised.
- Publishing is treated as the one irreversible action: this repository is an allowlist of documentation, checked before every push by a fail-closed scanner that reports categories and never echoes the content it flags.
- The private implementation, its prompts, pricing rules, credentials, and customer data remain outside this repository.

## Latest update

[October 30, 2026 release notes](docs/releases/2026-10-30.md).
