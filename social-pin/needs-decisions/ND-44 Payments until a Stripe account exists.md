---
id: ND-44
type: needs-decision
status: open
features: [tickets-registration, payments, events-before]
blocks: [tickets-registration, payments, events-before]
decider: "owner"
screens: [s50, s51]
owner: "Omar Fostok"
affects: []
related: ["D-07 Stripe for all four flows", "F-27 Payments & Orders", "F-22 Events Before"]
created: 2026-11-30
updated: 2026-11-30
tags: [needs-decision, needs-decision/open]
---

# ✅ ND-44 · Payments until a Stripe account exists

**Status:** open · **Decider:** owner · **Raised:** 2026-11-30 · **Needed by:** [[F-47 Tickets & Registration]], [[F-27 Payments & Orders]], [[F-22 Events Before]] · **Feature:** [[F-47 Tickets & Registration]]

> The needs-decision card: `draft` while the question is written, `open` once it is ready for the decider; it shows **Fulfilled** by itself once its decision card (D-NN) is `decided`. The cards in `blocks` are **Blocked · ND-44** while this is `draft` or `open` and return to their own status once it is fulfilled. Nobody edits their `status:` for this, and nobody types `fulfilled` or `decided` here.

## What has to be decided

How paid tickets work while Social Pin has no Stripe account. [[D-07 Stripe for all four flows]] chose Stripe, but the account does not exist yet; [[F-47 Tickets & Registration]], [[F-27 Payments & Orders]] and the app's ticket and payment screens ([[F-22 Events Before]], [[Screen Index#s50|s50]], [[Screen Index#s51|s51]]) cannot be built or tested end to end without an answer.

## Notes

- Free events (RSVP) need no payment at all.
- A registration grants the Event Ring ([[F-21 Event Ring Auto-creation]]); a paid one only after payment.
- Whatever stands in for Stripe must never take or move real money, and must never be mistaken for a real sale.

## Options

1. **A simulated checkout** on development and staging builds, real orders marked simulated, paid events not on sale in production until Stripe is connected. Recommended.
2. **Wait for Stripe**: build free events only.

## Responsible

`decider` above: the owner (Omar Fostok).

## Decision

Fulfilled by [[D-44 Paid tickets use a simulated checkout until Stripe is connected]] — decided 2026-11-30 by Omar Fostok: option 1
