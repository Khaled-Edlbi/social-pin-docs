---
id: D-63
type: decision
status: decided
features: [connections]
decision: ND-63
decidedBy: "Omar Fostok"
decidedAt: 2026-12-21
owner: "Omar Fostok"
affects: ["F-14 Connections", "S-23 Connections Story", "FR-14 Connections Frontend Requirements", "BD-14 Connections Backend Delivery", "D-15 Several Rings per connection, remove or disconnect"]
related: ["ND-63 Accepting into several Rings at once"]
created: 2026-12-21
updated: 2026-12-21
tags: [decision, decision/decided]
---

# ✅ D-63 · Accept puts a person in several Rings at once

**Answers:** [[ND-63 Accepting into several Rings at once]] · **Decided by:** Omar Fostok · **On:** 2026-12-21 · **Feature:** [[F-14 Connections]]

> This card is the answer to [[ND-63 Accepting into several Rings at once]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-63 Accepting into several Rings at once]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 1. This amends [[D-15 Several Rings per connection, remove or disconnect]] (one Ring at accept).**

- On the accept screen (s46) the receiver ticks **one or more Rings**; accepting places the person in **all of them in one step** (all or none).
- At least one Ring is required. Each Ring keeps its own optional start and end dates.
- Adding or removing Rings later from Connection detail (s47) is unchanged.
- **Ruled out:** keeping one Ring at accept (option 2).

## Why

- On Omar Fostok's word, 2026-12-21, from the 26 Nov 2026 meeting notes.
- Several Rings per connection is already allowed; this only saves the second step.

## What it changes

- [[F-14 Connections]] and [[S-23 Connections Story]]: a new part, *Accept into several Rings*, on s46 (`/pm`).
- [[BD-14 Connections Backend Delivery]]: accept takes a list of Rings in one transaction; `grantedRingId` keeps the first or moves to a list (`/backend`).
- [[FR-14 Connections Frontend Requirements]]: ticks on s46 and the "Accept into 2 Rings" button (`/frontend`).
- [[D-15 Several Rings per connection, remove or disconnect]]: amended by this card.

## Still open

- Nothing.

## Log

- 2026-12-21 · decided by Omar Fostok, option 1 · `/pm`
- 2026-12-21 · flagged [[BD-14 Connections Backend Delivery]]: accept takes a list of Rings in one transaction; grantedRingId keeps the first or moves to a list
- 2026-12-21 · flagged [[FR-14 Connections Frontend Requirements]]: ticks on s46 and the "Accept into 2 Rings" button
