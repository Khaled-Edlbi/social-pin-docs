---
id: D-48
type: decision
status: decided
features: [delegated-admins]
decision: ND-48
decidedBy: "Omar Fostok"
decidedAt: 2026-12-01
owner: "Omar Fostok"
affects: ["BD-16 Delegated Admins Backend Delivery", "S-31 Delegated Admins Story", "FR-16 Delegated Admins Frontend Requirements"]
related: ["ND-48 Member count for a content admin", "BD-15 Companies Backend Delivery", "S-29 Companies Story", "BD-03 Counts Backend Delivery"]
created: 2026-12-01
updated: 2026-12-01
tags: [decision, decision/decided]
---

# ✅ D-48 · Every admin of a Ring sees its member count

**Answers:** [[ND-48 Member count for a content admin]] · **Decided by:** Omar Fostok · **On:** 2026-12-01 · **Feature:** [[F-16 Delegated Admins]]

> This card is the answer to [[ND-48 Member count for a content admin]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-48 Member count for a content admin]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 2: the number, for every admin.**

- An admin of a Ring **at any level**, "Can edit what the Ring shows" (`CONTENT_MANAGER`) included, sees **that Ring's member count** (`memberCount` on `GET /rings/:id`).
- **Names stay with the levels that may see them**: the roster stays the owner's and a "Can also manage who's in it" admin's ([[S-31 Delegated Admins Story|S-31]] S6).

## Why

- On Omar Fostok's word, 2026-12-01.
- It matches the Companies API, which already shows a company's people count to an admin of any level ([[BD-15 Companies Backend Delivery]], [[S-29 Companies Story|S-29 P15]]), so the app reads one rule for counts.
- A count names nobody; who is in the Ring stays with those who manage it.
- **Ruled out:** `null` for a content admin (option 1, as built on `ring/F-16/admin-routes`), and the count only as a member would see it (option 3).

## What it changes

- [[BD-16 Delegated Admins Backend Delivery]]: `memberCount` on `GET /rings/:id` is the number for a `CONTENT_MANAGER` too, before `ring/F-16/admin-routes` is merged (`/backend`).
- [[S-31 Delegated Admins Story]]: S6 says a "Can edit what the Ring shows" admin sees the member count, never the names (`/pm`).
- [[FR-16 Delegated Admins Frontend Requirements]]: the Ring's page shows the count to every admin (`/frontend`).

## Still open

- Nothing on this question.

## Log

- 2026-12-01 · decided by Omar Fostok; flagged [[BD-16 Delegated Admins Backend Delivery]], [[S-31 Delegated Admins Story]], [[FR-16 Delegated Admins Frontend Requirements]]
