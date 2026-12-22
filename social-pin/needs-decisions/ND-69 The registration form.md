---
id: ND-69
type: needs-decision
status: open
features: [tickets-registration]
blocks: ["S-121 Tickets & Registration Story"]
decider: "owner"
screens: []
owner: "Omar Fostok"
affects: ["S-121 Tickets & Registration Story", "F-47 Tickets & Registration"]
related: ["D-69 One registration form for every event", "D-43 An organizer sees only what the attendee gave at registration", "F-36 Gemma AI"]
created: 2026-12-22
updated: 2026-12-22
tags: [needs-decision, needs-decision/open]
---

# ✅ ND-69 · The registration form

**Status:** open · **Decider:** owner · **Raised:** 2026-12-22 · **Needed by:** [[S-121 Tickets & Registration Story|Tickets & Registration · S3]] · **Feature:** [[F-47 Tickets & Registration]]

> The needs-decision card: `draft` while the question is written, `open` once it is ready for the decider; it shows **Fulfilled** by itself once its decision card (D-NN) is `decided`. The cards in `blocks` are **Blocked · ND-69** while this is `draft` or `open` and return to their own status once it is fulfilled. Nobody edits their `status:` for this, and nobody types `fulfilled` or `decided` here.

## What has to be decided

What an attendee fills in to register, in the first release: a fixed form the same for every event, or questions each organizer writes. And whether any of the answers feed Smart Match.

## Notes

- [[S-121 Tickets & Registration Story|Tickets & Registration · S3]] today: full name and email always asked; the event's own questions, each with an answer type and Required or Optional; **+ Add a question**.
- [[D-43 An organizer sees only what the attendee gave at registration]]: the organizer sees the answers and nothing else of the profile.
- Smart Match is Gemma's ([[F-36 Gemma AI]]).
- Raised and decided in one step on Omar Fostok's word, from the event decisions of 22 Dec 2026.

## Options

1. **One fixed form: full name and email required; company and role, industry, and goal for the event optional; Smart Match uses industry and goal; the organizer's own questions later.** *Chosen.*
2. The organizer's own questions from the start (S3 as written).
3. Full name and email only.

## Responsible

`decider` above: the owner.

## Decision

Fulfilled by [[D-69 One registration form for every event]], decided 2026-12-22 by Omar Fostok: option 1.
