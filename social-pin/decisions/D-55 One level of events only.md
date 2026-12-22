---
id: D-55
type: decision
status: decided
features: [event-settings]
decision: ND-55
decidedBy: "Omar Fostok"
decidedAt: 2026-12-22
owner: "Omar Fostok"
affects: ["F-52 Event Settings & Templates", "F-46 Event Setup & Publishing", "F-47 Tickets & Registration", "F-48 Attendees", "F-51 Event Analytics & Reports", "F-21 Event Ring Auto-creation", "F-22 Events Before", "F-23 Events During"]
related: ["ND-55 Parent and child events", "F-27 Payments & Orders", "Spec Map"]
created: 2026-12-22
updated: 2026-12-22
tags: [decision, decision/decided]
---

# ⚖️ D-55 · One level of events only

> ⚠ Affected by [[D-79 Sub-events in the first release]] (2026-12-22): sub-events are in the first release again (F-63): a panel, show or forum inside the event; never its own Ring, ticket or payment

> ⚠ Affected by [[D-77 Sub-events come later]] (2026-12-22): sub-events come later: until they come, the parts inside an event are agenda sessions

> ⚠ Affected by [[D-67 One standard event, templates later]] (2026-12-22): one standard event: the organizer switches modules and settings; templates, recurring series and duplicating come later

**Answers:** [[ND-55 Parent and child events]] · **Decided by:** Omar Fostok · **On:** 2026-12-22 · **Feature:** [[F-52 Event Settings & Templates]]

> This card is the answer to [[ND-55 Parent and child events]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-55 Parent and child events]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 1, one level only.** An event is the top unit of the model: there are no parent events, no child events and no pass that covers several events. Repetition is a recurring series ([[F-52 Event Settings & Templates]]): one page, one form, each date with its own list. **An event is always one event; sub-events cover the parts inside it** (Omar Fostok, 2026-12-22): a festival's stages, a conference's workshops, a lounge or a session are sub-events of the one event, as the model already has them (sub-events on s50 and bought like a ticket, [[F-22 Events Before]] and [[F-27 Payments & Orders]]; lounges and upgrades, [[F-23 Events During]]; `MiniEvent` with its MiniRing, `Ring.parentRingId`, [[Spec Map]] row 5). A sub-event lives inside its event, under its list, tickets and reports; it is never an event of its own with its own page, list and reports. Nothing is reserved in the event's model for a parent level. This rules out option 2 (reserve the level now) and option 3 (build it now).

## Why

Omar Fostok chose it on 2026-12-22. The card's recommendation was option 2, so this choice goes against it: the parent level would be the only need that changes the model's structure (the Dynamic Event Model research, 2026-12-07), and a recurring series plus one event with its sub-events cover the cases the first releases need. The trade: if umbrella events are wanted later, F-46 to F-51 will need rework, because nothing is reserved for them now.

## What it changes

- [[F-52 Event Settings & Templates]]: no longer blocked by ND-55; its settings, templates and recurring series are written for single events only.
- [[F-46 Event Setup & Publishing]]: an event never belongs to another event; no parent field in setup.
- [[F-47 Tickets & Registration]]: tickets belong to one event (or one date of a series); there is no pass across events.
- [[F-48 Attendees]]: one attendee list per event; no list rolled up from children.
- [[F-51 Event Analytics & Reports]]: reports are per event (and per date of a series); no rolled-up reports.
- [[F-21 Event Ring Auto-creation]]: one Event Ring per attendee per event; no Ring for an umbrella pass.
- [[F-22 Events Before]]: the Events tab lists events flat; there is no parent with children to group. The event's page shows its sub-events (s50), as today.
- [[F-23 Events During]]: sub-events, lounges and upgrades stay the way to split an event into parts.

## Still open

- Whether the dates of a recurring series share one Event Ring or get one each is [[F-52 Event Settings & Templates]]'s and [[F-21 Event Ring Auto-creation]]'s to say, not this card's.
- How an organizer creates and sells sub-events in the dashboard (F-46, F-47) is not written yet; this card only says they are the way to split an event.
- If umbrella events are asked for later, a new needs-decision card raises it again; this card does not reserve anything for it.

## Log

- 2026-12-22 · flagged [[S-120 Event Setup & Publishing Story]]: D-55: one level of events only (ND-55 option 1): no parent or child events, no pass across events; repetition is a recurring series, a festival is one event with an agenda
- 2026-12-22 · flagged [[S-121 Tickets & Registration Story]]: D-55: one level of events only (ND-55 option 1): no parent or child events, no pass across events; repetition is a recurring series, a festival is one event with an agenda
- 2026-12-22 · flagged [[S-122 Attendees Story]]: D-55: one level of events only (ND-55 option 1): no parent or child events, no pass across events; repetition is a recurring series, a festival is one event with an agenda
- 2026-12-22 · flagged [[S-125 Event Analytics & Reports Story]]: D-55: one level of events only (ND-55 option 1): no parent or child events, no pass across events; repetition is a recurring series, a festival is one event with an agenda
- 2026-12-22 · flagged [[S-47 Event Ring Auto-creation Story]]: D-55: one level of events only (ND-55 option 1): no parent or child events, no pass across events; repetition is a recurring series, a festival is one event with an agenda
- 2026-12-22 · flagged [[S-49 Events Before Story]]: D-55: one level of events only (ND-55 option 1): no parent or child events, no pass across events; repetition is a recurring series, a festival is one event with an agenda
- 2026-12-22 · flagged [[S-53 Events During Story]]: D-55 wording: an event is always one event; sub-events (s50, lounges, MiniEvent) cover the parts inside it, never child events with their own page, list and reports
- 2026-12-22 · flagged [[S-49 Events Before Story]]: D-55 wording: an event is always one event; sub-events (s50, lounges, MiniEvent) cover the parts inside it, never child events with their own page, list and reports
- 2026-12-22 · flagged [[S-120 Event Setup & Publishing Story]]: D-55 wording: an event is always one event; sub-events (s50, lounges, MiniEvent) cover the parts inside it, never child events with their own page, list and reports
- 2026-12-22 · flagged [[S-121 Tickets & Registration Story]]: D-55 wording: an event is always one event; sub-events (s50, lounges, MiniEvent) cover the parts inside it, never child events with their own page, list and reports
