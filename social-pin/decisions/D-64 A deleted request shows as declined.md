---
id: D-64
type: decision
status: decided
features: [connections]
decision: ND-64
decidedBy: "Omar Fostok"
decidedAt: 2026-12-21
owner: "Omar Fostok"
affects: ["F-14 Connections", "S-23 Connections Story", "FR-14 Connections Frontend Requirements", "BD-14 Connections Backend Delivery"]
related: ["ND-64 What deleting a received request shows", "D-13 The requester sees a declined request", "D-17 Requests expire after 30 days, optional note, ask again at once", "D-27 Sent keeps declined and expired requests for 30 days"]
created: 2026-12-21
updated: 2026-12-21
tags: [decision, decision/decided]
---

# ✅ D-64 · A deleted request shows as declined

**Answers:** [[ND-64 What deleting a received request shows]] · **Decided by:** Omar Fostok · **On:** 2026-12-21 · **Feature:** [[F-14 Connections]]

> This card is the answer to [[ND-64 What deleting a received request shows]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-64 What deleting a received request shows]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 1.**

- The receiver may **Delete** a request on s45 / s46. It leaves their list at once, **with no undo**.
- For the sender it is **the same as a decline**: they see it declined ([[D-13 The requester sees a declined request]] stands), Sent keeps it for 30 days ([[D-27 Sent keeps declined and expired requests for 30 days]]), and they may ask again at once ([[D-17 Requests expire after 30 days, optional note, ask again at once]]).
- Decline with its undo stays as it is.
- **Ruled out:** a silent delete that stays pending for the sender (option 2); no Delete (option 3).

## Why

- On Omar Fostok's word, 2026-12-21.
- No decided rule changes; Delete is a quicker decline for the receiver.

## What it changes

- [[F-14 Connections]] and [[S-23 Connections Story]]: a new part, *Delete a request*, on s45 and s46 (`/pm`).
- [[BD-14 Connections Backend Delivery]]: decline can be called without the phone's undo hold; no new status is needed (`/backend`, to confirm).
- [[FR-14 Connections Frontend Requirements]]: the bin button and its confirm (`/frontend`).

## Still open

- Nothing.

## Log

- 2026-12-21 · decided by Omar Fostok, option 1 · `/pm`
- 2026-12-21 · flagged [[BD-14 Connections Backend Delivery]]: a deleted request shows as declined: decline can be called without the phone's undo hold, no new status (to confirm)
- 2026-12-21 · flagged [[FR-14 Connections Frontend Requirements]]: the bin button on s45 and s46 and its confirm; a deleted request shows as declined
