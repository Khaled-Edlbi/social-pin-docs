---
id: ND-55
type: needs-decision
status: open
features: [event-settings]
blocks: [event-settings]
decider: "Omar Fostok"
screens: []
affects: ["F-52 Event Settings & Templates", "F-46 Event Setup & Publishing", "F-47 Tickets & Registration", "F-48 Attendees", "F-51 Event Analytics & Reports"]
related: ["F-21 Event Ring Auto-creation", "F-22 Events Before"]
created: 2026-12-09
updated: 2026-12-09
tags: [needs-decision, needs-decision/open]
---

# ❓ ND-55 · Parent and child events

**Status:** open · **Decider:** Omar Fostok (owner) · **Raised:** 2026-12-09 · **Needed by:** [[F-52 Event Settings & Templates]] · **Feature:** [[F-52 Event Settings & Templates]]

> The needs-decision card: `draft` while the question is written, `open` once it is ready for the decider; it shows **Fulfilled** by itself once its decision card (D-NN) is `decided`. The cards in `blocks` are **Blocked · ND-55** while this is `draft` or `open` and return to their own status once it is fulfilled. Nobody edits their `status:` for this, and nobody types `fulfilled` or `decided` here.

## What has to be decided

Whether an event can hold child events: an umbrella event (a season, a festival week, a multi-venue festival) made of separate events, each with its own tickets, attendee list and reports, plus one pass for all of them. Today the event is the smallest unit of the model and everything hangs on it: its list, its capacity, its tickets, its reports and each attendee's Event Ring. [[F-52 Event Settings & Templates]] cannot settle its settings, its templates or its recurring series without knowing whether a level above the event exists. Decided "no", the model stays one level and a recurring series covers repetition. Decided "yes", the level has to be reserved in the event's model now, even if it is built later, because adding it after the other Dashboard features are built means reworking each of them.

## Notes

- From the [Dynamic Event Model](https://claude.ai/artifact/JfTt7pma6voGDGBNiLt8yU#fit) research (2026-12-07), its *Can the design take new needs?* section: every other need found lands as something that exists, an option in a module or a module added later; this one alone changes the structure.
- A recurring series (same event repeated, one page, each date with its own list) is already in F-52 and is not the same thing: the dates of a series share one page and one form; child events would each have their own.
- It touches the app too: what an attendee's Event Ring is for an umbrella pass ([[F-21 Event Ring Auto-creation]]), and how the Events tab lists a parent and its children ([[F-22 Events Before]]).

## Options

1. **One level only.** No parent events; a recurring series covers repetition, and a festival is one event with an agenda. Nothing to reserve.
2. **Reserve the level now, build it later.** The event model leaves room for a parent (an event may belong to one parent), but no screen or ticket for it is built in the first release. *Recommended*: it costs little now and avoids reworking F-46 to F-51 later.
3. **Build it now.** Parent events with their own page and a pass for all children ship with F-52.

## Responsible

`decider` above: Omar Fostok, the owner, before [[F-52 Event Settings & Templates]] gets its story; hearing from `/backend` on what reserving the level costs in the event's model.

## Decision

— (answered on its decision card, never written here: the PM or the owner, on the user's word, runs `node scripts/build-tree.mjs --scaffold decision ND-55 "<the answer>"`, fills the decision card D-NN (what was decided, why, what it changes with every feature and card in its `affects`, what stays open) and sets it `decided` with `decidedBy` and `decidedAt`; this card then shows Fulfilled by itself; the H1 gets ✅, and this line is replaced by "Fulfilled by" and a wikilink to the decision card, then "decided <date> by <who>: option <n>"; then `--impact D-NN` and flag the notes it lists)
