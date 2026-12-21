---
id: D-65
type: decision
status: decided
features: [connections, ring-members]
decision: ND-65
decidedBy: "Omar Fostok"
decidedAt: 2026-12-21
owner: "Omar Fostok"
affects: ["F-14 Connections", "S-23 Connections Story", "FR-14 Connections Frontend Requirements", "BD-14 Connections Backend Delivery", "F-09 Ring Members", "BD-09 Ring Members Backend Delivery"]
related: ["ND-65 Adding back someone who added you", "D-14 Shared with me lists people, never the Ring", "D-18 Ring names shown when joined knowingly", "D-29 Connection detail opens a member who is not a connection"]
created: 2026-12-21
updated: 2026-12-21
tags: [decision, decision/decided]
---

# ✅ D-65 · Add back places them straight into your Ring

**Answers:** [[ND-65 Adding back someone who added you]] · **Decided by:** Omar Fostok · **On:** 2026-12-21 · **Feature:** [[F-14 Connections]], [[F-09 Ring Members]]

> This card is the answer to [[ND-65 Adding back someone who added you]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-65 Adding back someone who added you]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 1.**

- A list **"Added you · add them back?"** shows the people who share a Ring with you but are in **none of your Rings**.
- **Add back** places that person **straight into the Ring you pick**, with no accept step, as an owner add does today. It gives them access to your card only.
- They are **not told the Ring's name** ([[D-18 Ring names shown when joined knowingly]]), and the list never names *their* Ring ([[D-14 Shared with me lists people, never the Ring]]).
- People already in one of your Rings show as connected, with no button.
- **Ruled out:** a request they must accept (option 2); no Add back (option 3).

## Why

- On Omar Fostok's word, 2026-12-21, from the 26 Nov 2026 meeting notes.
- They shared first; sharing back only gives them access to you, so their consent is not needed.

## What it changes

- [[F-14 Connections]] and [[S-23 Connections Story]]: a new part, *Add them back*, on Shared with me (s17) (`/pm`).
- [[BD-14 Connections Backend Delivery]]: `GET /rings/shared-with-me` gains the person's id and an "already in one of my Rings" flag (`/backend`).
- [[F-09 Ring Members]] and [[BD-09 Ring Members Backend Delivery]]: Add back uses `POST /rings/:ringId/members` (no change expected) (`/backend`, to confirm).
- [[FR-14 Connections Frontend Requirements]]: the list, the Add back button and the Ring picker (`/frontend`).

## Still open

- Whether the person is told that someone shared back (a notification, [[F-39 Notifications]]).

## Log

- 2026-12-21 · decided by Omar Fostok, option 1 · `/pm`
- 2026-12-21 · flagged [[BD-14 Connections Backend Delivery]]: GET /rings/shared-with-me gains the person's id and an "already in one of my Rings" flag
- 2026-12-21 · flagged [[BD-09 Ring Members Backend Delivery]]: Add back on Shared with me uses POST /rings/:ringId/members (no change expected, to confirm)
- 2026-12-21 · flagged [[FR-14 Connections Frontend Requirements]]: Shared with me (s17): the list, the Add back button and the Ring picker
