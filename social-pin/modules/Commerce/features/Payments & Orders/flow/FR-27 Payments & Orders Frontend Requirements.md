---
id: FR-27
type: frontend-requirements
module: commerce
feature: payments
status: draft
scope: feature
screens: [s50, s51]
created: 2026-10-18
updated: 2026-10-29
tags: [frontend-requirements, frontend-requirements/draft, module/commerce, layer/frontend]
---

# Payments & Orders · Frontend Requirements

> ⚠ Affected by [[D-54 The organizer refunds in full until the event starts]] (2026-12-04): an order can now be Refunded (by the organizer, in full until the event starts, or automatically on a take-down); shown on the order and in the receipt history, marked simulated until Stripe is connected. For /frontend

> ⚠ Affected by [[D-53 A freed team seat is reassigned or released and refunded]] (2026-12-01): a released team seat is refunded to the booker for that seat's price (simulated until Stripe); the order shows the refund. For /frontend

> ⚠ Affected by [[S-53 Events During Story]] (2026-11-30): rewritten as S1–S7; the old parts moved: S8 exhibitors → S3, S9 the pass → S2, S10 floor map → S4, S11 catalogue → S5, S12 lounges and upgrades → S7 (an upgrade charges the difference through the simulated checkout). Repoint the links that name Events During · S8–S12. For /frontend

> ⚠ Affected by [[S-69 Payments & Orders Story]] (2026-11-30): back to draft for Omar Fostok's review, for D-44: the simulated checkout on development and staging until Stripe ("Test payment: no money moves", Pay, Fail), orders frozen and marked simulated, granting the registration and the Event Ring; production not on sale; one checkout, no method choice, no promo or partner codes; a free RSVP makes no order; a team booking is one order paid once. The old S7 task is folded into S2 and S4. For /frontend, once it is approved

> ⚠ Affected by [[D-07 Stripe for all four flows]] (2026-10-21): the provider is Stripe, paid through its hosted checkout on s51; "the provider is undecided" is no longer true. Which methods s51 offers is still open ([[S-69 Payments & Orders Story]] S2).

**Feature:** [[F-27 Payments & Orders]] · **Status:** Draft · **Story:** [[S-69 Payments & Orders Story]] · **API Integration:** not yet (backend not built)

What the client needs to create an order, pay for it and learn the result, and whether each need is met today. Nothing is available; the provider is undecided.

## Per screen

### [[Screen Index#s50|s50]] Tickets & levels

- Needs: create an order from the selected package and add-ons; the response with line items (name, unit price snapshot, quantity), currency, total, accepted methods, collector, and the order id to resume.
- Source today: not yet ([[S-49 Events Before Story|Events Before · S9]], [[S-69 Payments & Orders Story|Payments & Orders · S7]]).

### [[Screen Index#s51|s51]] Payment

- Needs: methods for this order; start a payment with a method (provider hand-off data for card / wallet, instructions for cash / bank); order and payment status (pending, failed with reason, succeeded); registration-complete flag and the Event Ring id on success.
- Source today: not yet (Payments & Orders · S7, Events Before · S9).

### [[Screen Index#s53|s53]] Event mode (upgrade sheet)

- Needs: the same order and payment calls for a mini-event or level upgrade; the mini-event's access state after success.
- Source today: not yet ([[S-53 Events During Story|Events During · S12]], Payments & Orders · S7).

### [[Screen Index#s68|s68]] Me / Account (orders and receipts)

- Needs: my orders, paginated, with items, total, status, method, collector, provider receipt reference.
- Source today: not yet (Payments & Orders · S7).

## Endpoints required

| Need | Endpoint | Available | Task / decision |
|---|---|---|---|
| Create an order with price snapshots | — | ❌ | [[S-49 Events Before Story|Events Before · S9]] |
| Accepted methods and collector per order | — | ❌ | [[S-69 Payments & Orders Story|Payments & Orders · S7]] (provider undecided) |
| Start a payment, provider hand-off | — | ❌ | [[S-69 Payments & Orders Story|Payments & Orders · S7]] |
| Order / payment status to poll | — | ❌ | [[S-69 Payments & Orders Story|Payments & Orders · S7]] |
| Provider webhook (server to server, idempotent on `providerReference`) | — | ❌ | [[S-69 Payments & Orders Story|Payments & Orders · S7]] |
| Registration completes and the Event Ring is granted on success | — | ❌ | [[S-49 Events Before Story|Events Before · S9]], [[S-47 Event Ring Auto-creation Story|Event Ring Auto-creation · S6]] |
| In-event upgrade purchase | — | ❌ | [[S-53 Events During Story|Events During · S12]] |
| My orders and receipts | — | ❌ | [[S-69 Payments & Orders Story|Payments & Orders · S7]] |
| Audit of every payment action | — | ❌ | [[S-74 Audit Log Story|Audit Log · S4]] |
| "Registration confirmed" notification | — | ❌ | [[S-96 Notifications Story|Notifications · S7]] |

## Behaviour expectations

- Refetch / realtime: poll the order status while pending (interval set by Payments & Orders · S7; back off after 2 minutes to on-focus refetch); resume polling when the app returns to the foreground with a pending order stored locally. On succeeded, invalidate `events:mine`, `event:{id}`, `event:{id}:packages`, `event:{id}:miniEvents` and `rings:list`.
- Caching keys: `order:{id}`, `orders:mine`, `order:{id}:methods`. The pending order id is persisted per device so s51 can resume after a restart.
- Pagination / ordering: orders newest first, paginated (`limit` 20, `TABLE_MAX_LIMIT = 50`); `meta.total` is the unpaginated count.
- Idempotency: a client-generated key per order attempt and per payment start, reused on retry; a second tap while in flight is ignored. A changed selection means a new key. Never retry a succeeded payment.
- Amounts: display the server's `currency` and `total`; never compute money on the client. Never store card data; the provider's SDK or hosted page handles it.
- Security: the webhook is server-to-server; the client never calls it or reads `providerReference` beyond a receipt reference.

## Error states the UI must handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract · S4–S8]]); branch on status and endpoint until it is.

| Status | ErrorCode | Show |
|---|---|---|
| 409 item sold out at order time | to be defined by [[S-49 Events Before Story|Events Before · S8]] | "Sold out while you were deciding", refetch packages, stay on s50 |
| 409 already registered / duplicate order | to be defined by [[S-49 Events Before Story|Events Before · S9]] | Open the existing order, or s52 if complete |
| 400 method not accepted for this order | to be defined by [[S-69 Payments & Orders Story|Payments & Orders · S7]] | Refetch methods, reselect |
| 402 / provider declined | to be defined by [[S-69 Payments & Orders Story|Payments & Orders · S7]] | Failed state with the provider's reason, "Try again" |
| 409 payment already succeeded | to be defined by [[S-69 Payments & Orders Story|Payments & Orders · S7]] | Treat as success, proceed to s52 |
| 401 | `E_AUTH_04` | Sign in again; resume the pending order afterwards |

## Blocked by

- No decision note. Upstream tasks:
- [[S-69 Payments & Orders Story|Payments & Orders · S7]] — needs the provider decision (card / e-payment per organizer); every row above.
- [[S-49 Events Before Story|Events Before · S9]] — waits on [[S-49 Events Before Story|Events Before · S8]] and Payments & Orders · S7; the order creation and the registration-complete signal.
- [[S-47 Event Ring Auto-creation Story|Event Ring Auto-creation · S6]] — the Ring id on success.
- [[S-53 Events During Story|Events During · S12]] — the in-event upgrade sheet.
