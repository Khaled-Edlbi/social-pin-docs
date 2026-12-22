---
id: D-76
type: decision
status: decided
features: [organizer-account, organizers-oversight, event-setup]
decision: ND-76
decidedBy: "Omar Fostok"
decidedAt: 2026-12-22
owner: "Omar Fostok"
affects: ["F-45 Organizer Account & Team", "F-44 Organizers & Events Oversight", "F-46 Event Setup & Publishing"]
related: ["ND-76 Licences in the first release", "D-42 An organizer is an approved company"]
created: 2026-12-22
updated: 2026-12-22
tags: [decision, decision/decided]
---

# ✅ D-76 · Licences come later

**Answers:** [[ND-76 Licences in the first release]] · **Decided by:** Omar Fostok · **On:** 2026-12-22 · **Feature:** [[F-45 Organizer Account & Team]]

> This card is the answer to [[ND-76 Licences in the first release]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-76 Licences in the first release]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 1.**

- **Licences come later**, not in the first release.
- In the first release, **an approved company can create events with no licence limit**. Staff approving the company is the only gate ([[D-42 An organizer is an approved company]], [[F-44 Organizers & Events Oversight]]).
- **Ruled out for now:** a "Licences" feature in the first release (option 2).

## Why

- On Omar Fostok's word, 2026-12-22.
- Staff approval already controls who organizes; a paid limit can come once organizers are using the Dashboard.

## What it changes

- [[F-46 Event Setup & Publishing]]: creating an event checks no licence and no event count.
- [[F-45 Organizer Account & Team]]: the Licence screen of the design's company section is not built in the first release.
- [[F-44 Organizers & Events Oversight]]: staff have no licence to grant or change in the Admin Console yet.

## Still open

- When licences come, and what a licence sets and costs: a feature for the owner to create later.

## Log

- 2026-12-22 · raised and decided in one step on Omar Fostok's word · `/owner`
