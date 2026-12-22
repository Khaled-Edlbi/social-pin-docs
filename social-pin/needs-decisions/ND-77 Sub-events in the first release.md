---
id: ND-77
type: needs-decision
status: open
features: [event-settings, event-setup]
blocks: [event-settings]
decider: "owner"
screens: []
owner: "Omar Fostok"
affects: ["F-52 Event Settings & Templates", "F-46 Event Setup & Publishing", "F-53 Event Page & Sharing"]
related: ["D-55 One level of events only", "D-67 One standard event, templates later"]
created: 2026-12-22
updated: 2026-12-22
tags: [needs-decision, needs-decision/open]
---

# ❓ ND-77 · Sub-events in the first release

**Status:** open · **Decider:** owner · **Raised:** 2026-12-22 · **Needed by:** [[F-52 Event Settings & Templates]] · **Feature:** [[F-52 Event Settings & Templates]]

> The needs-decision card: `draft` while the question is written, `open` once it is ready for the decider; it shows **Fulfilled** by itself once its decision card (D-NN) is `decided`. The cards in `blocks` are **Blocked · ND-77** while this is `draft` or `open` and return to their own status once it is fulfilled. Nobody edits their `status:` for this, and nobody types `fulfilled` or `decided` here.

## What has to be decided

Whether **sub-events** (smaller events inside the event, such as a panel, a show or a forum, each with its own name, time, place and speakers, on the event's own ticket and check-in, [[D-55 One level of events only]]) are in the first release. If they are, the Dashboard needs a "Sub-events" feature and the modules list offers it; if not, the first release splits an event only with its **agenda** ([[F-46 Event Setup & Publishing]], S4).

## Notes

- The Dashboard design draws a Sub-events screen (OrgSubEvents) and lists Sub-events as a switch in the Modules screen, with the option "Own sign-up".
- [[S-126 Event Settings & Templates Story]] S4 and [[FR-52 Event Settings & Templates Frontend Requirements]] list Sub-events as an MVP switch; [[S-127 Event Page & Sharing Story]] and [[F-53 Event Page & Sharing]] name sub-events among what the page shows.
- Raised and decided in one step on Omar Fostok's word, 2026-12-22.

## Options

1. **Sub-events come later. The first release splits an event only with its agenda.** *Chosen.*
2. Sub-events in the first release: a Dashboard feature "Sub-events" (release mvp), on the event's own ticket and check-in, per D-55.

## Responsible

`decider` above: the owner.

## Decision

Fulfilled by [[D-77 Sub-events come later]], decided 2026-12-22 by Omar Fostok: option 1.
