---
id: ND-53
type: needs-decision
status: open
features: [events-before, payments, tickets-registration]
blocks: [events-before, payments, tickets-registration]
decider: "owner"
screens: [s50]
owner: "Omar Fostok"
affects: []
related: ["S-49 Events Before Story", "S-69 Payments & Orders Story", "D-44 Paid tickets use a simulated checkout until Stripe is connected"]
created: 2026-12-01
updated: 2026-12-01
tags: [needs-decision, needs-decision/open]
---

# ✅ ND-53 · A team booking's freed seat

**Status:** open · **Decider:** owner · **Raised:** 2026-12-01 · **Needed by:** [[F-22 Events Before]], [[F-27 Payments & Orders]], [[F-47 Tickets & Registration]] · **Feature:** [[F-22 Events Before]]

> The needs-decision card: `draft` while the question is written, `open` once it is ready for the decider; it shows **Fulfilled** by itself once its decision card (D-NN) is `decided`. The cards in `blocks` are **Blocked · ND-53** while this is `draft` or `open` and return to their own status once it is fulfilled. Nobody edits their `status:` for this, and nobody types `fulfilled` or `decided` here.

## What has to be decided

What happens to a seat in a **team booking** that its teammate never takes. One person pays once for the team, and each teammate accepts their own invitation ([[S-49 Events Before Story|S-49 S4]]); a teammate may decline or never answer. [[F-22 Events Before]] can't say what the booker sees, [[F-27 Payments & Orders]] can't say whether that seat's money comes back, and [[F-47 Tickets & Registration]] can't say whether the seat counts against the level's capacity, until it is settled.

## Notes

- A team booking is one order, paid once ([[S-69 Payments & Orders Story|S-69 S1]]); until Stripe is connected the payment is simulated ([[D-44 Paid tickets use a simulated checkout until Stripe is connected|D-44]]).
- A level has a capacity and can sell out; a seat held but never used keeps someone else out.
- Social Pin's fee and the general refund rules are still open (D-44).

## Options

1. **Freed, then reassigned or released**: a declined or unanswered seat is freed; the booker may invite someone else or release it (refunded, back on sale); released automatically if they do neither. Recommended.
2. **The seat stays paid and unused.**
3. **Released at once**, with no chance to reassign.

## Responsible

`decider` above: the owner (Omar Fostok).

## Decision

Fulfilled by [[D-53 A freed team seat is reassigned or released and refunded]] — decided 2026-12-01 by Omar Fostok: option 1
