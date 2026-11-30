---
id: ND-51
type: needs-decision
status: open
features: [exhibitor, event-analytics]
blocks: [exhibitor, event-analytics]
decider: "owner"
screens: [s65]
owner: "Omar Fostok"
affects: []
related: ["D-43 An organizer sees only what the attendee gave at registration", "S-59 Exhibitor Story", "Ring Access Model"]
created: 2026-11-30
updated: 2026-11-30
tags: [needs-decision, needs-decision/open]
---

# ✅ ND-51 · What an exhibitor sees of the people at their booth

**Status:** open · **Decider:** owner · **Raised:** 2026-11-30 · **Needed by:** [[F-24 Exhibitor]], [[F-51 Event Analytics & Reports]] · **Feature:** [[F-24 Exhibitor]]

> The needs-decision card: `draft` while the question is written, `open` once it is ready for the decider; it shows **Fulfilled** by itself once its decision card (D-NN) is `decided`. The cards in `blocks` are **Blocked · ND-51** while this is `draft` or `open` and return to their own status once it is fulfilled. Nobody edits their `status:` for this, and nobody types `fulfilled` or `decided` here.

## What has to be decided

Who counts as an exhibitor's **lead**, and what an exhibitor learns about the people who came by. [[F-24 Exhibitor]]'s booth analytics and leads export (s65), and the leads per exhibitor in [[F-51 Event Analytics & Reports]], can't be built until it is settled whether an exhibitor sees the names of everyone who scanned their badge or opened their Ring, deck or video, or only of those who chose to connect or meet. [[D-43 An organizer sees only what the attendee gave at registration|D-43]] left exhibitor leads open for this card.

## Notes

- What a person shows is theirs, Ring by Ring ([[Ring Access Model]]); opening someone's Ring is not consent to be listed.
- At an event, attendees scan badges, open exhibitors' Rings and view decks and videos; some connect or book a meeting.
- The design's s65 shows booth analytics and a leads CSV export ([[S-59 Exhibitor Story]]).

## Options

1. **A lead is only someone who connected or met**; everything else is a count; the CSV holds only what that person's card shows the exhibitor. Recommended.
2. **Everyone who opened the Ring, deck or video is listed**, with name and email.

## Responsible

`decider` above: the owner (Omar Fostok).

## Decision

Fulfilled by [[D-51 A lead is someone who connected or met]] — decided 2026-11-30 by Omar Fostok: option 1
