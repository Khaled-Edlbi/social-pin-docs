---
id: ND-54
type: needs-decision
status: open
features: [attendees]
blocks: ["S-122 Attendees Story"]
decider: "owner"
screens: []
owner: "khaled"
affects: []
related: ["D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-53 A freed team seat is reassigned or released and refunded", "S-118 Organizers & Events Oversight Story", "S-121 Tickets & Registration Story", "S-69 Payments & Orders Story"]
created: 2026-12-04
updated: 2026-12-04
tags: [needs-decision, needs-decision/open]
---

# ❓ ND-54 · Refund rules for paid tickets

**Status:** open · **Decider:** owner · **Raised:** 2026-12-04 · **Needed by:** [[S-122 Attendees Story]] · **Feature:** [[F-48 Attendees]]

> The needs-decision card: `draft` while the question is written, `open` once it is ready for the decider; it shows **Fulfilled** by itself once its decision card (D-NN) is `decided`. The cards in `blocks` are **Blocked · ND-54** while this is `draft` or `open` and return to their own status once it is fulfilled. Nobody edits their `status:` for this, and nobody types `fulfilled` or `decided` here.

## What has to be decided

When a paid ticket can be refunded, by whom, how much of it, and what happens to every paid order when Social Pin staff take an event down. The Dashboard design shows a refund on the organizer's Attendees list and a take-down that tells registered people the event was cancelled, and in both places it says the refund rules are not decided yet. Without them the Attendees story cannot say what its refund does ([[S-122 Attendees Story|Attendees · S6]]) and the take-down cannot say what happens to the money ([[S-118 Organizers & Events Oversight Story|Organizers & Events Oversight · S4]]). [[D-44 Paid tickets use a simulated checkout until Stripe is connected]] left the refund rules for their own card, to be raised when a feature needs them; this is that card.

## Notes

- Already decided: a team booking's freed seat that the booker releases, or that is released automatically, is refunded to the booker and goes back on sale ([[D-53 A freed team seat is reassigned or released and refunded]]). This card is for every other refund.
- Until Stripe is connected the checkout is simulated on development and staging, and paid levels are not on sale in production (D-44): any refund decided here is simulated too until then, and marked so.
- Social Pin's own fee on a paid ticket is still open (D-44). If a fee is taken, this decision also says whether a refund returns it.
- The checkout itself is [[F-27 Payments & Orders]], not built yet ([[BD-27 Payments & Orders Backend Delivery]]).
- In the design the organizer sees Refunded as a payment state on Attendees, and the take-down copy reads "Registered people are told it was cancelled. The organizer keeps their reports."

## Options

1. **The organizer refunds in full, until the event starts; a take-down refunds every paid order in full, automatically.** One rule, no per-event policy; the organizer handles cancellations from Attendees, and staff stepping in never leaves money with an event that will not happen. *Recommended for the MVP.*
2. **Each event sets its own policy** (no refunds, or full refunds until a number of days before the event); the organizer refunds within it; a take-down refunds in full, automatically. Closer to what ticketing tools offer; one more setting on Tickets & registration and one more line on the app's tickets screen.
3. **No refunds by the organizer in the MVP**: only a released team seat (D-53) and a take-down (in full, automatically) are refunded. The least to build; the Refund action leaves the Attendees list until a later release.

## Responsible

`decider` above: the owner, before the Attendees story is approved; hearing from the backend on what the checkout ([[F-27 Payments & Orders]]) can refund once Stripe is connected.

## Decision

— (answered on its decision card, never written here: the PM or the owner, on the user's word, runs `node scripts/build-tree.mjs --scaffold decision ND-54 "<the answer>"`, fills the decision card D-NN (what was decided, why, what it changes with every feature and card in its `affects`, what stays open) and sets it `decided` with `decidedBy` and `decidedAt`; this card then shows Fulfilled by itself; the H1 gets ✅, and this line is replaced by "Fulfilled by" and a wikilink to the decision card, then "decided 2026-12-04 by <who>: option <n>"; then `--impact D-NN` and flag the notes it lists)
