---
id: ND-45
type: needs-decision
status: open
features: [event-ring-auto, post-event, event-setup]
blocks: [event-ring-auto, post-event, event-setup]
decider: "owner"
screens: [s52, s53, s62]
owner: "Omar Fostok"
affects: []
related: ["S-47 Event Ring Auto-creation Story", "S-62 Post-Event Story", "D-43 An organizer sees only what the attendee gave at registration", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "Ring Access Model"]
created: 2026-11-30
updated: 2026-11-30
tags: [needs-decision, needs-decision/open]
---

# ✅ ND-45 · Who owns the Event Ring

**Status:** open · **Decider:** owner · **Raised:** 2026-11-30 · **Needed by:** [[F-21 Event Ring Auto-creation]], [[F-25 Post-Event]], [[F-46 Event Setup & Publishing]] · **Feature:** [[F-21 Event Ring Auto-creation]]

> The needs-decision card: `draft` while the question is written, `open` once it is ready for the decider; it shows **Fulfilled** by itself once its decision card (D-NN) is `decided`. The cards in `blocks` are **Blocked · ND-45** while this is `draft` or `open` and return to their own status once it is fulfilled. Nobody edits their `status:` for this, and nobody types `fulfilled` or `decided` here.

## What has to be decided

Whose Ring the Event Ring is. Registering for an event grants an Event Ring ([[S-47 Event Ring Auto-creation Story]]), but nothing says whether it is the attendee's own Ring or a Ring of the event's organizer with the attendee in it. [[F-21 Event Ring Auto-creation]] cannot create it, [[F-25 Post-Event]] cannot say what happens to it after the event, and [[F-46 Event Setup & Publishing]] cannot say how an event is tied to its attendees, until this is settled.

## Notes

- An organizer sees only what an attendee gave at registration ([[D-43 An organizer sees only what the attendee gave at registration]]); a Ring the organizer owns, or is a member of, would let it read more.
- A registration is a free RSVP or a succeeded payment, simulated or real ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]); `EventParticipant` already records it.
- After the event, the attendee keeps, merges or lets the Ring go ([[S-62 Post-Event Story]]); only the Ring's owner can do that.

## Options

1. **Each attendee owns their own Event Ring**, created by the registration; the event is linked by the registration, never by membership. Recommended.
2. **One Ring owned by the organizer**, with every attendee as a member.

## Responsible

`decider` above: the owner (Omar Fostok).

## Decision

Fulfilled by [[D-45 Each attendee owns their own Event Ring]] — decided 2026-11-30 by Omar Fostok: option 1
