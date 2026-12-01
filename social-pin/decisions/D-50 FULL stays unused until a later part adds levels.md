---
id: D-50
type: decision
status: decided
features: [delegated-admins]
decision: ND-50
decidedBy: "Omar Fostok"
decidedAt: 2026-12-01
owner: "Omar Fostok"
affects: ["BD-16 Delegated Admins Backend Delivery", "S-31 Delegated Admins Story"]
related: ["ND-50 The unused FULL admin level"]
created: 2026-12-01
updated: 2026-12-01
tags: [decision, decision/decided]
---

# ✅ D-50 · FULL stays unused until a later part adds levels

**Answers:** [[ND-50 The unused FULL admin level]] · **Decided by:** Omar Fostok · **On:** 2026-12-01 · **Feature:** [[F-16 Delegated Admins]]

> This card is the answer to [[ND-50 The unused FULL admin level]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-50 The unused FULL admin level]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 1: keep it, unused.**

- The database's third level, **`FULL`**, stays, **unused**: **no migration now**.
- No route gives it; a row holding it acts and reads as `MEMBER_MANAGER`, as built.
- **A later part that adds levels decides it.**

## Why

- On Omar Fostok's word, 2026-12-01; the backend's recommendation.
- It changes nothing a user sees, and a migration now buys nothing: no row holds `FULL` anywhere.
- **Ruled out:** remove it now with a migration (option 2).

## What it changes

- [[BD-16 Delegated Admins Backend Delivery]]: nothing to build; the branch stays as it is on `FULL` (`/backend`).
- [[S-31 Delegated Admins Story]]: A3 keeps two levels; a later part adding levels decides `FULL` (`/pm`, only if the story names it).

## Still open

- `FULL`'s fate, with a later part that adds levels.

## Log

- 2026-12-01 · decided by Omar Fostok; flagged [[BD-16 Delegated Admins Backend Delivery]]
