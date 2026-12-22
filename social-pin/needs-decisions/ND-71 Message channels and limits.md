---
id: ND-71
type: needs-decision
status: open
features: [messages]
blocks: [messages]
decider: "owner"
screens: []
owner: "Omar Fostok"
affects: ["F-55 Messages"]
related: ["D-71 Event messages go by email only", "F-45 Organizer Account & Team"]
created: 2026-12-22
updated: 2026-12-22
tags: [needs-decision, needs-decision/open]
---

# ✅ ND-71 · Message channels and limits

**Status:** open · **Decider:** owner · **Raised:** 2026-12-22 · **Needed by:** [[F-55 Messages]] · **Feature:** [[F-55 Messages]]

> The needs-decision card: `draft` while the question is written, `open` once it is ready for the decider; it shows **Fulfilled** by itself once its decision card (D-NN) is `decided`. The cards in `blocks` are **Blocked · ND-71** while this is `draft` or `open` and return to their own status once it is fulfilled. Nobody edits their `status:` for this, and nobody types `fulfilled` or `decided` here.

## What has to be decided

Which channels an event's messages use (push, email, text), which messages go by default, how people opt out, and how often an organizer may write to everyone.

## Notes

- [[F-55 Messages]] lists the automatic messages (confirmation, pending approval, waitlist, declined), reminders a week, a day and an hour before, announcements to everyone or a group, and a thank-you after the event. Its *Decisions* note: "which channels Messages may use (push, email, text), with what limits and opt-outs" is open.
- A change of date, time or venue always notifies registered people.
- Messaging everyone is a sensitive action ([[F-45 Organizer Account & Team]]).
- Raised and decided in one step on Omar Fostok's word, from the event decisions of 22 Dec 2026.

## Options

1. **Email only: confirmation; reminders one day and one hour before by default, which the organizer can change; organizer emails; an unsubscribe link on reminders, the thank-you and organizer emails; at most one organizer email a day before the event, three a day during it, one a day for an event with no end date.** *Chosen.*
2. Email and push.
3. Email, push and text.

## Responsible

`decider` above: the owner.

## Decision

Fulfilled by [[D-71 Event messages go by email only]], decided 2026-12-22 by Omar Fostok: option 1.
