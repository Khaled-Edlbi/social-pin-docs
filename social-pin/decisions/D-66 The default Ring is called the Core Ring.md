---
id: D-66
type: decision
status: decided
features: [rings]
decision: ND-66
decidedBy: "Omar Fostok"
decidedAt: 2026-12-21
owner: "Omar Fostok"
affects: ["F-11 Rings", "S-18 Rings Story", "FR-11 Rings Frontend Requirements", "BD-11 Rings Backend Delivery", "S-29 Companies Story", "FR-15 Companies Frontend Requirements"]
related: ["ND-66 The default Ring is called Core", "D-22 The public page only says the Pin exists"]
created: 2026-12-21
updated: 2026-12-21
tags: [decision, decision/decided]
---

# ✅ D-66 · The default Ring is called the Core Ring

**Answers:** [[ND-66 The default Ring is called Core]] · **Decided by:** Omar Fostok · **On:** 2026-12-21 · **Feature:** [[F-11 Rings]]

> This card is the answer to [[ND-66 The default Ring is called Core]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-66 The default Ring is called Core]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 1: the default Ring is called the Core Ring.**

- The app says **Core Ring** wherever it said Public Ring; registration (`complete-registration`) creates the default Ring named **Core**.
- The rules do not change: one default per person, it cannot be deleted (`E_RING_04`), and another Ring can be made the default with `POST /rings/:id/default`.
- **Ruled out:** keeping "Public" (option 2); a separate fixed Core Ring with its own flag (option 3).

## Why

- On Omar Fostok's word, 2026-12-21, from the 26 Nov 2026 meeting notes.
- The backend already carries the rules; only the name and the copy change.

## What it changes

- [[F-11 Rings]] and [[S-18 Rings Story]]: a new part, *Core Ring*, names the default Ring and its place on My Rings (s16) (`/pm`).
- [[FR-11 Rings Frontend Requirements]]: "Public" becomes "Core" in the copy (`/frontend`).
- [[BD-11 Rings Backend Delivery]]: the name registration gives the default Ring is **Core** (`/backend`).
- [[S-29 Companies Story]] and [[FR-15 Companies Frontend Requirements]]: "Show company on my Public Ring" reads "Core Ring" (company changes are later; wording only).

## Still open

- Existing accounts whose default Ring is named "Public": rename them or leave them, for the backend part of S-18.

## Log

- 2026-12-21 · decided by Omar Fostok, option 1 · `/pm`
- 2026-12-21 · flagged [[FR-11 Rings Frontend Requirements]]: the default Ring is called the Core Ring: "Public" becomes "Core" in the copy
- 2026-12-21 · flagged [[BD-11 Rings Backend Delivery]]: the name registration gives the default Ring is Core (was Public)
- 2026-12-21 · flagged [[FR-15 Companies Frontend Requirements]]: "Show company on my Public Ring" reads "Core Ring" (wording only; company changes are later)
- 2026-12-21 · renumbered from D-55 (and ND-55 → ND-66): the code collided with ND-55 Parent and child events, raised on another machine and pushed first; it keeps 55 · `docs/admin/project/nd-55-collision` · `/admin`
