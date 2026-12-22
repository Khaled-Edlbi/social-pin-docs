---
id: ND-68
type: needs-decision
status: open
features: [event-setup, event-settings, event-analytics, messages, event-ring-auto, events-during, post-event]
blocks: [event-setup]
decider: "owner"
screens: []
owner: "Omar Fostok"
affects: ["F-46 Event Setup & Publishing", "F-52 Event Settings & Templates", "F-51 Event Analytics & Reports", "F-55 Messages", "F-21 Event Ring Auto-creation", "F-23 Events During", "F-25 Post-Event"]
related: ["D-68 An event may have no end date"]
created: 2026-12-22
updated: 2026-12-22
tags: [needs-decision, needs-decision/open]
---

# ✅ ND-68 · Events with no end date

**Status:** open · **Decider:** owner · **Raised:** 2026-12-22 · **Needed by:** [[F-46 Event Setup & Publishing]] · **Feature:** [[F-46 Event Setup & Publishing]]

> The needs-decision card: `draft` while the question is written, `open` once it is ready for the decider; it shows **Fulfilled** by itself once its decision card (D-NN) is `decided`. The cards in `blocks` are **Blocked · ND-68** while this is `draft` or `open` and return to their own status once it is fulfilled. Nobody edits their `status:` for this, and nobody types `fulfilled` or `decided` here.

## What has to be decided

Whether an event may be published with **no end date** (an open community space, a running exhibition), and if so what happens to everything that today hangs on the end: when the event ends, how long the attendee's Event Ring, event mode and visitor code last, which reminders go out, and when the final report is made.

## Notes

- [[F-46 Event Setup & Publishing]]: an event is draft, published or ended; today every event has an end.
- The attendee's Event Ring ([[F-21 Event Ring Auto-creation]]), event mode and the visitor's code ([[F-23 Events During]]) and the after-event summary ([[F-25 Post-Event]]) all key off the event's end.
- [[F-55 Messages]] schedules reminders before the event and a thank-you after it; [[F-51 Event Analytics & Reports]] reports an ended event.
- Raised and decided in one step on Omar Fostok's word, from the event decisions of 22 Dec 2026.

## Options

1. **Allowed: open until the organizer closes it.** Event Ring, event mode and the visitor's code stay active until the person leaves or the event closes; reminders only before the opening; the final report on close. *Chosen.*
2. Allowed, with an automatic close after a fixed time.
3. Not allowed: every event has an end date.

## Responsible

`decider` above: the owner.

## Decision

Fulfilled by [[D-68 An event may have no end date]], decided 2026-12-22 by Omar Fostok: option 1.
