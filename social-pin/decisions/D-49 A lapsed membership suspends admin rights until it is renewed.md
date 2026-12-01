---
id: D-49
type: decision
status: decided
features: [delegated-admins]
decision: ND-49
decidedBy: "Omar Fostok"
decidedAt: 2026-12-01
owner: "Omar Fostok"
affects: ["BD-16 Delegated Admins Backend Delivery", "S-31 Delegated Admins Story", "FR-16 Delegated Admins Frontend Requirements"]
related: ["ND-49 Admin rights when a membership window runs out"]
created: 2026-12-01
updated: 2026-12-01
tags: [decision, decision/decided]
---

# ✅ D-49 · A lapsed membership suspends admin rights until it is renewed

**Answers:** [[ND-49 Admin rights when a membership window runs out]] · **Decided by:** Omar Fostok · **On:** 2026-12-01 · **Feature:** [[F-16 Delegated Admins]]

> This card is the answer to [[ND-49 Admin rights when a membership window runs out]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-49 Admin rights when a membership window runs out]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 2: suspend, then return.**

- **While an admin's membership has lapsed** (its window ended), they have **no admin rights**.
- **When the membership is renewed**, they are **an admin again at the same level**.
- The rights **end for good only** on leaving the Ring, being removed from it, a block, or deletion.

## Why

- On Omar Fostok's word, 2026-12-01; the backend's recommendation.
- An admin is a current member (A2), so a lapsed window means no rights; but the owner isn't told a window ran out, and shouldn't have to remember to appoint the person again after renewing.
- **Ruled out:** end for good on a lapsed window (option 1, as built); keep the rights through the lapse (option 3).

## What it changes

- [[BD-16 Delegated Admins Backend Delivery]]: the `RingAdmin` row stays when the membership lapses; rights need a live membership; the row is removed only on leaving, removal, a block or deletion, on `ring/F-16/admin-routes` before the merge (`/backend`).
- [[S-31 Delegated Admins Story]]: A6 adds the lapsed window: rights paused, back at the same level when renewed (`/pm`).
- [[FR-16 Delegated Admins Frontend Requirements]]: a lapsed admin's Ring leaves *Rings you manage* and comes back when renewed (`/frontend`).

## Still open

- Nothing on this question.

## Log

- 2026-12-01 · decided by Omar Fostok; flagged [[BD-16 Delegated Admins Backend Delivery]], [[S-31 Delegated Admins Story]], [[FR-16 Delegated Admins Frontend Requirements]]
