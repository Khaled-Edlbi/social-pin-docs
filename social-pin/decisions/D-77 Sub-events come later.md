---
id: D-77
type: decision
status: decided
features: [event-settings, event-setup, event-page]
decision: ND-77
decidedBy: "Omar Fostok"
decidedAt: 2026-12-22
owner: "Omar Fostok"
affects: ["F-52 Event Settings & Templates", "F-46 Event Setup & Publishing", "F-53 Event Page & Sharing", "S-126 Event Settings & Templates Story", "FR-52 Event Settings & Templates Frontend Requirements", "D-55 One level of events only"]
related: ["ND-77 Sub-events in the first release", "D-67 One standard event, templates later", "D-79 Sub-events in the first release"]
created: 2026-12-22
updated: 2026-12-22
tags: [decision, decision/decided]
---

# ✅ D-77 · Sub-events come later

**Answers:** [[ND-77 Sub-events in the first release]] · **Decided by:** Omar Fostok · **On:** 2026-12-22 · **Feature:** [[F-52 Event Settings & Templates]] · **Replaced by:** [[D-79 Sub-events in the first release]]

> **Replaced** on 2026-12-22, on Omar Fostok's word, by [[D-79 Sub-events in the first release]] ([[ND-79 Revisit sub-events in the first release]]): sub-events are in the first release. What follows is kept as it was decided and no longer holds.

> This card is the answer to [[ND-77 Sub-events in the first release]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-77 Sub-events in the first release]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 1.**

- **Sub-events come later**, not in the first release.
- In the first release, **an event is split only with its agenda**: sessions with a day, a time and a room ([[F-46 Event Setup & Publishing]], S4).
- [[D-55 One level of events only]] still holds: when sub-events come, they are parts of the one event, on its own ticket and check-in.
- **Ruled out for now:** a "Sub-events" feature in the first release (option 2).

## Why

- On Omar Fostok's word, 2026-12-22.
- The agenda already covers what most events need; sub-events add their own sign-up and page sections on top of it.

## What it changes

- [[F-52 Event Settings & Templates]]: the Sub-events module is not offered in the first release.
- [[S-126 Event Settings & Templates Story]] S4 and [[FR-52 Event Settings & Templates Frontend Requirements]]: Sub-events moves from the MVP switches to the modules not offered yet (`/pm`, `/frontend`).
- [[F-53 Event Page & Sharing]]: the page shows the agenda; sub-events on the page come later.
- [[D-55 One level of events only]]: its sub-events are a later feature; until then the parts inside an event are agenda sessions.

## Still open

- When sub-events come: a feature for the owner to create later.

## Log

- 2026-12-22 · raised and decided in one step on Omar Fostok's word · `/owner`
- 2026-12-22 · flagged [[S-126 Event Settings & Templates Story]]: sub-events come later: the Sub-events module is not offered in the first release; S4 lists it among the MVP switches. For /pm
- 2026-12-22 · flagged [[FR-52 Event Settings & Templates Frontend Requirements]]: sub-events come later: the Sub-events module is not offered in the first release; S4 lists it among the MVP switches. For /frontend
- 2026-12-22 · flagged [[D-55 One level of events only]]: sub-events come later: until they come, the parts inside an event are agenda sessions
- 2026-12-22 · replaced by [[D-79 Sub-events in the first release]] on Omar Fostok's word · `/owner`
