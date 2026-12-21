---
id: FR-28
type: frontend-requirements
module: commerce
feature: subscription
status: draft
scope: feature
screens: [s34, s70]
created: 2026-10-18
updated: 2026-10-29
tags: [frontend-requirements, frontend-requirements/draft, module/commerce, layer/frontend]
---

# Subscription (Free vs Pro) · Frontend Requirements

> ⚠ Affected by [[S-71 Subscription (Free vs Pro) Story]] (2026-12-21): the badge's Pro lock and the permanent-QR gate are removed (D-59, D-61): S1 meets its lock on s53, S2 lists three gates

> ⚠ Affected by [[S-53 Events During Story]] (2026-11-30): rewritten as S1–S7, and event lounges and sessions are now reached by ticket level or upgrade only, never "with Pro"; Smart Match is open to every attendee in v1. The old parts moved: S8 → S3, S9 → S2, S10 → S4, S11 → S5, S12 → S7; repoint the links that name Events During · S8–S12. For /frontend

> ⚠ Affected by [[S-69 Payments & Orders Story]] (2026-11-30): Payments & Orders · S7 (the provider task) is gone, folded into S2 and S4; the provider is Stripe, with a simulated checkout until it is connected (D-44); repoint the "Payments & Orders · S7" link in the billing channel row. For /frontend

> ⚠ Affected by [[D-40 The bell count, the tab cross-fade and Go Pro coming soon stay]] (2026-11-12): "Go Pro" on s70 stays "coming soon" with no price in the MVP; no purchase call

**Feature:** [[F-28 Subscription (Free vs Pro)]] · **Status:** Draft · **Story:** [[S-71 Subscription (Free vs Pro) Story]] · **API Integration:** not yet (backend not built)

What the client needs to show the plan, sell Pro and render every Pro lock truthfully, and whether each need is met today. Nothing is available; the account entity carries no plan field on the wire yet.

## Per screen

### [[Screen Index#s34|s34]] Badge (flip)

- Needs: my plan (`FREE` / `PRO`) to decide whether "make permanent" is locked; the permanent QR itself on Pro.
- Source today: not yet ([[S-71 Subscription (Free vs Pro) Story|Subscription (Free vs Pro) · S6]] for the plan, [[S-37 Badge & QR Story|Badge & QR · S7–S12]] for the token). The badge's Ring data is available ([[F-18 Badge & QR]]).

### [[Screen Index#s70|s70]] Subscription

- Needs: plan status (plan, started, renews or ends at, cancel pending), price and period, the list of gates (static copy), subscribe, cancel.
- Source today: not yet (Subscription (Free vs Pro) · S6).

### [[Screen Index#s53|s53]] Event mode (locks)

- Needs: the plan to render locks on Smart Match, Lounges and the Gemma assistant; the server's 403 on a gated call as the source of truth.
- Source today: not yet (Subscription (Free vs Pro) · S6; the gated features themselves are [[S-89 Gemma AI Story|Gemma AI · S8]], [[S-53 Events During Story|Events During · S12]], [[S-89 Gemma AI Story|Gemma AI · S7]]).

### [[Screen Index#s68|s68]] Me / Account

- Needs: plan badge and the entry to s70.
- Source today: not yet (Subscription (Free vs Pro) · S6).

## Endpoints required

| Need | Endpoint | Available | Task / decision |
|---|---|---|---|
| My subscription status (plan, dates, cancel pending) | — | ❌ | [[S-71 Subscription (Free vs Pro) Story|Subscription (Free vs Pro) · S6]] |
| Subscribe (start, store receipt) | — | ❌ | [[S-71 Subscription (Free vs Pro) Story|Subscription (Free vs Pro) · S6]] |
| Cancel at period end | — | ❌ | [[S-71 Subscription (Free vs Pro) Story|Subscription (Free vs Pro) · S6]] |
| One `ProGate` returning 403 on every gated call | — | ❌ | [[S-71 Subscription (Free vs Pro) Story|Subscription (Free vs Pro) · S6]] |
| Permanent QR on Pro | — | ❌ | [[S-37 Badge & QR Story|Badge & QR · S7–S12]] |
| Any-lounge access on Pro | — | ❌ | [[S-53 Events During Story|Events During · S12]] |
| Smart Match on Pro | — | ❌ | [[S-89 Gemma AI Story|Gemma AI · S8]] |
| Gemma automation on Pro | — | ❌ | [[S-89 Gemma AI Story|Gemma AI · S7]] |
| Billing channel and receipts | — | ❌ | [[S-71 Subscription (Free vs Pro) Story|Subscription (Free vs Pro) · S6]] (channel undecided; see [[S-69 Payments & Orders Story|Payments & Orders · S7]]) |

## Behaviour expectations

- Refetch / realtime: fetch the subscription status at sign-in and on app foreground; refetch after subscribe or cancel and poll while pending (interval set by Subscription (Free vs Pro) · S6). Every gated screen reads the plan from the one cached status, and treats a 403 from a gated call as "locked" regardless of the cached plan.
- Caching keys: `subscription:mine` (one key, invalidated on any plan change and at `renewsAt` / `endsAt`); gated features keep their own keys and drop them on a plan change.
- Pagination / ordering: none; one status object. Receipts, if listed, newest first.
- Idempotency: one subscribe call per attempt with a client key; the button is disabled while pending; a store purchase that completes after the app was closed is reconciled on the next status fetch.
- Copy: the gate list on s70 is static client copy (Smart Match, any-lounge access, Gemma automation, permanent QR) and must match [[Glossary]]; the price comes from the server or the store, never hard-coded beyond the design's placeholder.
- Never gate on the client alone: a lock is shown from the plan, but the feature call is still made and its 403 is the final answer.

## Error states the UI must handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract · S4–S8]]); branch on status and endpoint until it is.

| Status | ErrorCode | Show |
|---|---|---|
| 403 on any gated call (Free account) | to be defined by [[S-71 Subscription (Free vs Pro) Story|Subscription (Free vs Pro) · S6]] | Lock with the one-line benefit and "Get Pro" → s70 |
| 409 already subscribed | to be defined by [[S-71 Subscription (Free vs Pro) Story|Subscription (Free vs Pro) · S6]] | Refetch status, show "Manage" |
| 402 / store purchase failed | to be defined by [[S-71 Subscription (Free vs Pro) Story|Subscription (Free vs Pro) · S6]] | Failed state with the reason; stay on Free |
| 409 cancel when no live subscription | to be defined by [[S-71 Subscription (Free vs Pro) Story|Subscription (Free vs Pro) · S6]] | Refetch status |
| 401 | `E_AUTH_04` | Sign in again; return to s70 |

## Blocked by

- No decision note. Upstream tasks:
- [[S-71 Subscription (Free vs Pro) Story|Subscription (Free vs Pro) · S6]] — every row above; the billing channel is undecided within it.
- [[S-37 Badge & QR Story|Badge & QR · S7–S12]] — the permanent QR on s34.
- [[S-53 Events During Story|Events During · S12]], [[S-89 Gemma AI Story|Gemma AI · S8]], [[S-89 Gemma AI Story|Gemma AI · S7]] — the gated features the locks sit on; each waits on Subscription (Free vs Pro) · S6.
