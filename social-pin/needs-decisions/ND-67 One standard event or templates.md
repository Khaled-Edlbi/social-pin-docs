---
id: ND-67
type: needs-decision
status: open
features: [event-settings, event-setup]
blocks: [event-settings]
decider: "owner"
screens: []
owner: "Omar Fostok"
affects: ["F-52 Event Settings & Templates", "F-46 Event Setup & Publishing"]
related: ["D-67 One standard event, templates later", "D-55 One level of events only"]
created: 2026-12-22
updated: 2026-12-22
tags: [needs-decision, needs-decision/open]
---

# ✅ ND-67 · One standard event or templates

**Status:** open · **Decider:** owner · **Raised:** 2026-12-22 · **Needed by:** [[F-52 Event Settings & Templates]] · **Feature:** [[F-52 Event Settings & Templates]]

> The needs-decision card: `draft` while the question is written, `open` once it is ready for the decider; it shows **Fulfilled** by itself once its decision card (D-NN) is `decided`. The cards in `blocks` are **Blocked · ND-67** while this is `draft` or `open` and return to their own status once it is fulfilled. Nobody edits their `status:` for this, and nobody types `fulfilled` or `decided` here.

## What has to be decided

How an organizer starts an event in the first release: from one of ten **templates** that fill in the event's settings and modules, or from **one standard event** whose modules and settings the organizer switches by hand. The same question covers the other two shortcuts [[F-52 Event Settings & Templates]] lists: a **recurring series** and **duplicating** an event. [[F-46 Event Setup & Publishing]] cannot size its *Create an event* step until this is known.

## Notes

- F-52 today describes ten templates (meetup, workshop, conference, trade show, concert, private event, online, hackathon, fundraiser, open community event), each a preset of five settings and a set of modules; "a template is only a preset: nothing in it is locked" (the [Dynamic Event Model](https://claude.ai/artifact/JfTt7pma6voGDGBNiLt8yU#try) research, 2026-12-07).
- The module rules hold either way: a module that is off is invisible; dependencies hold; switching off a module with data archives it.
- [[D-55 One level of events only]] named the recurring series as the way to repeat an event.
- Raised and decided in one step on Omar Fostok's word, from the event decisions of 22 Dec 2026.

## Options

1. **One standard event; the organizer switches modules and settings. Templates, recurring series and duplicating come later.** *Chosen.*
2. Templates from the start, with the series and duplicating later.
3. All three in the first release.

## Responsible

`decider` above: the owner.

## Decision

Fulfilled by [[D-67 One standard event, templates later]], decided 2026-12-22 by Omar Fostok: option 1.
