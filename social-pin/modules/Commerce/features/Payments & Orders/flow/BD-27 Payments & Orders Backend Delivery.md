---
id: BD-27
type: backend-delivery
module: commerce
feature: payments
status: todo
scope: feature
screens: [s50, s51]
created: 2026-10-18
updated: 2026-10-29
tags: [backend-delivery, backend-delivery/todo, module/commerce, layer/backend]
---

# ⬜ Payments & Orders · Backend Delivery

> ⚠ Affected by [[D-54 The organizer refunds in full until the event starts]] (2026-12-04): the refund is decided: the organizer refunds a paid order in full until the event starts, and a take-down refunds every paid order in full, automatically; built on the simulated checkout now (marked simulated, no money moved) and a real Stripe refund only once Stripe is connected. For /backend

> ⚠ Affected by [[D-07 Stripe for all four flows]] (2026-10-21): the provider is Stripe; "provider choice (card / e-payment per organizer) is undecided" is no longer true. Which methods s51 offers is still open ([[S-69 Payments & Orders Story]]).

**Feature:** [[F-27 Payments & Orders]] · **Status:** To do · **Integration guide:** [[Payments & Orders Backend Integration]] · **Requirements:** [[FR-27 Payments & Orders Frontend Requirements]] · **QA:** [[Payments & Orders QA Backend]]

What the backend shipped for this feature and how it works. The sum of this feature's task-level Backend Delivery notes (see the *Tasks* table below).

## Endpoints, tables and code

**Endpoints:** none yet.

**Tables / models:** `Order`, `OrderItem`, `Payment`

### What exists

- Schema: one buyer per order CHECK, `OrderItem` price snapshot, `Payment.providerReference` unique, `collectedBy` ORGANIZER vs SOCIAL_PIN.

### Gaps

- Provider choice (card / e-payment per organizer) is undecided.
- Order → payment → webhook → registration completes → Event Ring granted.
- Audit log on every payment action.

## Log

- 2026-10-18 · split out of [[F-27 Payments & Orders]] when the vault moved to layers
