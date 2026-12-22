---
id: ND-78
type: needs-decision
status: open
features: [licences, organizer-account, organizers-oversight, event-setup]
blocks: [licences]
decider: "owner"
screens: []
owner: "Omar Fostok"
affects: ["F-62 Licences", "F-45 Organizer Account & Team", "F-44 Organizers & Events Oversight", "F-46 Event Setup & Publishing"]
related: ["ND-76 Licences in the first release", "D-76 Licences come later", "D-42 An organizer is an approved company"]
created: 2026-12-22
updated: 2026-12-22
tags: [needs-decision, needs-decision/open]
---

# ✅ ND-78 · Revisit licences in the first release

**Status:** open · **Decider:** owner · **Raised:** 2026-12-22 · **Needed by:** [[F-62 Licences]] · **Feature:** [[F-62 Licences]]

> The needs-decision card: `draft` while the question is written, `open` once it is ready for the decider; it shows **Fulfilled** by itself once its decision card (D-NN) is `decided`. The cards in `blocks` are **Blocked · ND-78** while this is `draft` or `open` and return to their own status once it is fulfilled. Nobody edits their `status:` for this, and nobody types `fulfilled` or `decided` here.

## What has to be decided

[[ND-76 Licences in the first release]] was answered "later" the same day ([[D-76 Licences come later]]). The owner reopens it: whether licences are in the first release after all, and if so what a licence is, its plans and limits, how a company gets one, and what happens at a limit and when it ends. A question has one answer card, so the new answer is asked here.

## Notes

- The Dashboard design has Organizer · Licence, Buy a licence and Admin · Licences.
- Today an approved company runs events with no limit ([[D-42 An organizer is an approved company]], [[D-76 Licences come later]]).
- Stripe is not connected; paid flows are simulated ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]).
- Raised and decided in one step on Omar Fostok's word, 2026-12-22.

## Options

1. **Licences in the first release**: one Events manager licence per company, yearly, with plans; it replaces asking to organize; staff verify and grant it by hand while payment is outside the app. *Chosen.*
2. Keep [[D-76 Licences come later]].

## Responsible

`decider` above: the owner.

## Decision

Fulfilled by [[D-78 Licences in the first release]], decided 2026-12-22 by Omar Fostok: option 1. It replaces [[D-76 Licences come later]].
