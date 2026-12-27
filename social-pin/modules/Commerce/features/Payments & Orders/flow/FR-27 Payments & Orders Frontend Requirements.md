---
id: FR-27
type: frontend-requirements
module: commerce
feature: payments
status: approved
scope: feature
screens: [s50, s51, s52, s53, s68]
approvedBy: "khaled"
approvedAt: 2026-12-04
blockedBy: []
depends: []
affects: ["backend-delivery"]
related: ["S-69 Payments & Orders Story", "D-07 Stripe for all four flows", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-45 Each attendee owns their own Event Ring", "D-53 A freed team seat is reassigned or released and refunded", "D-54 The organizer refunds in full until the event starts", "S-49 Events Before Story", "S-53 Events During Story", "S-47 Event Ring Auto-creation Story", "FR-47 Tickets & Registration Frontend Requirements", "FR-48 Attendees Frontend Requirements", "FR-44 Organizers & Events Oversight Frontend Requirements", "Frontend Contract"]
pending: []
created: 2026-10-18
updated: 2026-12-27
tags: [frontend-requirements, frontend-requirements/approved, module/commerce, layer/frontend]
---

# Payments & Orders · Frontend Requirements

**Feature:** [[F-27 Payments & Orders]] · **Status:** Approved 2026-12-04 by khaled · **Story:** [[S-69 Payments & Orders Story]] (approved 2026-12-04, S1–S7) · **Backend Integration:** not yet (backend not built)

Written by the **frontend** team, read by the backend: what the client needs to create an order, pay for it (simulated until a provider is connected), learn the result, read its orders and see a refund, and whether each need is met today. Nothing is available. **The payment provider is still to be chosen** (decided by Omar Fostok 2026-12-27, [[S-69 Payments & Orders Story|S-69]]): [[D-07 Stripe for all four flows]] is open again. Until a provider is chosen and connected, paid orders go through a simulated checkout on development and staging only, and production shows paid tickets as not on sale ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]). The rows below say "the provider"; nothing the client asks for depends on which one it is. Rewritten 2026-12-04 for the approved story: the old "provider undecided" and the old S7 task are gone.

## Per screen

### [[Screen Index#s50|s50]] Tickets & levels (S1)

- Needs: create one order for exactly what was selected (levels, sessions, upgrades; for a team booking one line per teammate's pass); the response: order id, one line per item with its price snapshot, currency and total from the server, the order's status; whether the build sells paid levels (development and staging: simulated; production before a provider is connected: not on sale). A free RSVP makes no order. A sold-out item fails the whole order.
- Source today: not yet ([[S-69 Payments & Orders Story|S-69]] S1, [[S-49 Events Before Story|S-49]] S2, S4, S6).

### [[Screen Index#s51|s51]] Payment (S2, S3)

- Needs: one checkout, no method choice and no promo code. Until a provider is connected: a simulated checkout ("Test payment: no money moves") with **Pay** and **Fail**, completed by the server. Once it is: the hand-off to the provider's hosted checkout and the return. The order's payment status to show paying, failed (with the reason, "Try again" on the same order) and succeeded.
- Source today: not yet (S2, S3).

### [[Screen Index#s52|s52]] Registered (S4)

- Needs: on success, that the registration is complete and the attendee's Event Ring is readable (its id), so the app moves on only then; the same after the app was closed and reopened.
- Source today: not yet (S4, [[S-47 Event Ring Auto-creation Story|S-47]] S1, S2).

### [[Screen Index#s53|s53]] Event mode, upgrade sheet (S5)

- Needs: the same order and checkout for an in-event upgrade (simulated until a provider is connected); the mini-event's access state after success.
- Source today: not yet (S5, [[S-53 Events During Story|S-53]] S7).

### [[Screen Index#s68|s68]] Me, orders and receipts (S6, S7)

- Needs: my orders, newest first: status (paid, failed, refunded), items, total, simulated or real, the provider's receipt reference when there is one; a refunded order with the amount and the day refunded, read-only; for a team booking, a released seat's refund.
- Source today: not yet (S6, S7).

### Refunds, no screen of their own (S7)

- Needs: the refund made by the organizer from the Dashboard's Attendees, in full until the event starts ([[FR-48 Attendees Frontend Requirements|FR-48]]); the automatic full refund of every paid order on a take-down ([[FR-44 Organizers & Events Oversight Frontend Requirements|FR-44]]); a released team seat's refund to the booker ([[D-53 A freed team seat is reassigned or released and refunded]]). Each moves the order (or the seat) to Refunded and gives the seats back to capacity ([[FR-47 Tickets & Registration Frontend Requirements|FR-47]]); simulated and marked so until a provider is connected, a real refund through the provider, settled by its webhook, once one is ([[D-54 The organizer refunds in full until the event starts]]).
- Source today: not yet (S7).

## Endpoints required

| Need | Endpoint | Available | Story part / decision |
|---|---|---|---|
| Whether paid levels are on sale in this build (simulated, not on sale, the provider) | — | ❌ | [[S-69 Payments & Orders Story\|S-69]] S2, [[D-44 Paid tickets use a simulated checkout until Stripe is connected]] |
| Create an order with price snapshots (team booking: one order) | — | ❌ | S1 |
| Simulated checkout: Pay, Fail (development and staging only) | — | ❌ | S2, S3 |
| The provider's hosted checkout hand-off, once one is chosen and connected | — | ❌ | S2 (the provider still to be chosen, 2026-12-27; [[D-07 Stripe for all four flows]] open again) |
| Order and payment status to poll | — | ❌ | S3 |
| The provider's webhook (server to server, idempotent on `providerReference`) | — | ❌ | S4 |
| Registration completes and the Event Ring is readable on success | — | ❌ | S4, [[S-47 Event Ring Auto-creation Story\|S-47]] |
| In-event upgrade order | — | ❌ | S5, [[S-53 Events During Story\|S-53]] S7 |
| My orders and receipts, refunds included | — | ❌ | S6, S7 |
| Refund a paid order in full (the organizer, until the event starts) | — | ❌ | S7, [[D-54 The organizer refunds in full until the event starts]] |
| Refund every paid order of an event taken down, automatically | — | ❌ | S7 |
| Refund a released team seat to the booker | — | ❌ | S7, [[D-53 A freed team seat is reassigned or released and refunded]] |
| Audit of every payment and refund | — | ❌ | S4, S7, [[S-74 Audit Log Story\|Audit Log · S4]] |
| "Registration confirmed" notification | — | ❌ | S4, [[S-96 Notifications Story\|Notifications · S7]] |

## Behaviour expectations

- Refetch / realtime: poll the order status while it is paying (interval set by the backend; back off after 2 minutes to refetch on focus); resume when the app returns to the foreground with a pending order stored locally. On succeeded, invalidate `events:mine`, `event:{id}`, `event:{id}:levels`, `event:{id}:miniEvents` and `rings:list`. A refund made elsewhere shows on the next read of `orders:mine`.
- Caching keys: `order:{id}`, `orders:mine`, `payments:availability`. The pending order id is kept per device so s51 can resume after a restart.
- Pagination / ordering: orders newest first, paginated (`limit` 20, `TABLE_MAX_LIMIT = 50`); `meta.total` is the unpaginated count.
- Idempotency: a client-generated key per order attempt, reused on retry; a second tap while in flight is ignored; a changed selection means a new order. Never retry a succeeded payment.
- Amounts: show the server's `currency` and `total`; never compute money on the client. Every simulated order and refund is marked simulated; no receipt is shown for one.
- Security: no card data ever touches the client; once a provider is connected its hosted checkout handles it. The webhook is server-to-server; the client never calls it.

## Error states the UI must handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract · S4–S8]], [[Frontend Contract]]); branch on status and endpoint until it is.

| Status | ErrorCode | Show |
|---|---|---|
| 409 item sold out at order time | to be defined by [[S-69 Payments & Orders Story\|S-69]] S1 | "Sold out while you were deciding"; refetch the levels, keep the rest of the selection |
| 409 already registered / duplicate order | to be defined by S1 | Open the existing order, or s52 if complete |
| paid level not on sale (production before a provider is connected) | to be defined by S2 | "Not on sale yet"; s51 is never reached |
| payment failed (Fail on the simulated checkout, or the provider's refusal) | to be defined by S3 | Failed with the reason, "Try again" on the same order |
| 409 payment already succeeded | to be defined by S3 | Treat as success, go on to s52 |
| 409 refund not allowed (event started, already refunded, not paid) | to be defined by S7 | Refetch the order; the Dashboard's action goes ([[FR-48 Attendees Frontend Requirements\|FR-48]]) |
| 401 | `E_AUTH_04` | Sign in again; resume the pending order afterwards |

## Blocked by

- No decision card. **The payment provider is still to be chosen** (S-69, decided by Omar Fostok 2026-12-27): the provider's hand-off and webhook rows wait on it; everything simulated does not. Still open, on their own cards when a feature needs them: Social Pin's fee on paid tickets and whether a refund returns it ([[D-44 Paid tickets use a simulated checkout until Stripe is connected|D-44]], [[D-54 The organizer refunds in full until the event starts|D-54]]); whether an unpaid order holds its items, and who collects per organizer (S-69, open questions); what a refund does to the person's registration, pass and Event Ring (D-54).

## Sign-off

- Approved by: khaled · on: 2026-12-04

## Log

- 2026-12-04 · rewritten for [[S-69 Payments & Orders Story]] as approved 2026-12-04 (S1–S7): the simulated checkout until Stripe, one checkout, a free RSVP makes no order, a team booking is one order, and S7 Refunds ([[D-53 A freed team seat is reassigned or released and refunded]], [[D-54 The organizer refunds in full until the event starts]]); s52 added; the D-07, D-44 (via S-69), D-53, D-54 and S-53 flags cleared (the S-53 part numbers now read S7) · `/frontend`
- 2026-12-27 · brought to the approved S-69 (decided by Omar Fostok 2026-12-27): the payment provider is still to be chosen, so every row and state says "the provider" instead of Stripe; the simulated checkout stays until one is connected. No need added or removed: the list stays approved. The S-69 flag cleared · `/frontend`
