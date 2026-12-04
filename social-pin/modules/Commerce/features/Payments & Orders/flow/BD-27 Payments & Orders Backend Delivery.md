---
id: BD-27
type: backend-delivery
module: commerce
feature: payments
status: in-progress
scope: feature
screens: [s50, s51]
created: 2026-10-18
updated: 2026-12-04
tags: [backend-delivery, backend-delivery/in-progress, module/commerce, layer/backend]
---

# 🟡 Payments & Orders · Backend Delivery

**Feature:** [[F-27 Payments & Orders]] · **Status:** In progress · **Integration guide:** [[Payments & Orders Backend Integration]] · **Requirements:** [[FR-27 Payments & Orders Frontend Requirements]] · **QA:** [[Payments & Orders QA Backend]]

What the backend shipped for this feature and how it works, against [[S-69 Payments & Orders Story]] S1–S7. Work started 2026-12-04, when [[FR-27 Payments & Orders Frontend Requirements|FR-27]] was approved; nothing is on `main` yet. The provider is Stripe ([[D-07 Stripe for all four flows]]); until it is connected, paid orders go through a simulated checkout on development and staging only ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]).

## Endpoints, tables and code

**Endpoints:** none yet.

**Tables / models:** `Order`, `OrderItem`, `Payment`

### What exists

- Schema: one buyer per order CHECK, `OrderItem` price snapshot, `Payment.providerReference` unique, `collectedBy` ORGANIZER vs SOCIAL_PIN.

### Gaps

Everything [[FR-27 Payments & Orders Frontend Requirements|FR-27]] asks is a gap until it is on `main`:

- S1 · create an order with price snapshots (a team booking is one order; a free RSVP makes no order).
- S2, S3 · whether paid levels are on sale in this build; the simulated checkout (Pay, Fail) on development and staging; the Stripe hosted checkout once connected; the order and payment status.
- S4 · the Stripe webhook, idempotent on `providerReference`; registration completes and the Event Ring is granted; the audit line and the "Registration confirmed" notification.
- S5 · the in-event upgrade order.
- S6 · my orders and receipts.
- S7 · refunds ([[D-54 The organizer refunds in full until the event starts]], [[D-53 A freed team seat is reassigned or released and refunded]]): the organizer's full refund until the event starts, every paid order refunded on a take-down, a released team seat refunded to the booker; simulated and marked so until Stripe.
- Audit log on every payment and refund action.

## Log

- 2026-10-18 · split out of [[F-27 Payments & Orders]] when the vault moved to layers
- 2026-12-04 · `in-progress`: [[FR-27 Payments & Orders Frontend Requirements|FR-27]] approved by khaled; gaps rewritten for S-69 S1–S7; the D-07 and D-54 flags cleared · `/backend`
