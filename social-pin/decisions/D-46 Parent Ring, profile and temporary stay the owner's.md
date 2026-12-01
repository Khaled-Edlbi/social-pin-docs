---
id: D-46
type: decision
status: decided
features: [delegated-admins]
decision: ND-46
decidedBy: "Omar Fostok"
decidedAt: 2026-12-01
owner: "Omar Fostok"
affects: ["BD-16 Delegated Admins Backend Delivery", "S-31 Delegated Admins Story", "FR-16 Delegated Admins Frontend Requirements"]
related: ["ND-46 Ring fields an admin may not change"]
created: 2026-12-01
updated: 2026-12-01
tags: [decision, decision/decided]
---

# ✅ D-46 · Parent Ring, profile and temporary stay the owner's

**Answers:** [[ND-46 Ring fields an admin may not change]] · **Decided by:** Omar Fostok · **On:** 2026-12-01 · **Feature:** [[F-16 Delegated Admins]]

> This card is the answer to [[ND-46 Ring fields an admin may not change]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-46 Ring fields an admin may not change]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 1: owner only, all three.**

- A Ring's **parent Ring** (`parentRingId`), **the profile it shows** (`profileId`) and **whether it is temporary** (`isTemporary`) are the **owner's only**.
- An admin sending any of them on `PATCH /rings/:id` gets **403 `E_RING_05`**, and **the app leaves them out** for an admin.

## Why

- On Omar Fostok's word, 2026-12-01; the backend's recommendation.
- They change the Ring's place among the owner's Rings and which of the owner's profiles it shows: the owner's choices, not the Ring's content.
- **Ruled out:** temporary with the dates for any admin (option 2); as today, any admin may send all three (option 3).

## What it changes

- [[BD-16 Delegated Admins Backend Delivery]]: `PATCH /rings/:id` refuses the three fields from an admin with 403 `E_RING_05`, on `ring/F-16/admin-routes` before the merge (`/backend`).
- [[S-31 Delegated Admins Story]]: A4's owner-only list adds the parent Ring, the profile and the temporary switch (`/pm`).
- [[FR-16 Delegated Admins Frontend Requirements]]: Edit Ring hides the three for an admin (`/frontend`).

## Still open

- Nothing on this question.

## Log

- 2026-12-01 · decided by Omar Fostok; flagged [[BD-16 Delegated Admins Backend Delivery]], [[S-31 Delegated Admins Story]], [[FR-16 Delegated Admins Frontend Requirements]]
