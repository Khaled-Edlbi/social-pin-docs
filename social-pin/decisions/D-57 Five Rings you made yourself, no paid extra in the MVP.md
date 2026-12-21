---
id: D-57
type: decision
status: decided
features: [rings]
decision: ND-57
decidedBy: "Omar Fostok"
decidedAt: 2026-12-21
owner: "Omar Fostok"
affects: ["F-11 Rings", "S-18 Rings Story", "FR-11 Rings Frontend Requirements", "BD-11 Rings Backend Delivery", "F-28 Subscription (Free vs Pro)", "S-71 Subscription (Free vs Pro) Story"]
related: ["ND-57 How many Rings a person can make", "D-40 The bell count, the tab cross-fade and Go Pro coming soon stay", "D-45 Each attendee owns their own Event Ring"]
created: 2026-12-21
updated: 2026-12-21
tags: [decision, decision/decided]
---

# ✅ D-57 · Five Rings you made yourself, no paid extra in the MVP

**Answers:** [[ND-57 How many Rings a person can make]] · **Decided by:** Omar Fostok · **On:** 2026-12-21 · **Feature:** [[F-11 Rings]]

> This card is the answer to [[ND-57 How many Rings a person can make]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-57 How many Rings a person can make]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 1.**

- A person can have **at most 5 Rings they made themselves**, the Core Ring included.
- **Not counted:** Event Rings (created by registration, [[D-45 Each attendee owns their own Event Ring]]), company Rings, and archived Rings (merged or auto-deleted).
- **No paid extra in the MVP** ([[D-40 The bell count, the tab cross-fade and Go Pro coming soon stay]] stays): the limit sheet says more Rings with a paid account is not decided yet.
- **People already over 5 keep their Rings**, but cannot make or copy a new one until they are under 5.
- Creating or copying a sixth is refused with a new error code; the app shows the "5 of 5" sheet (merge or delete one to make room).
- **Ruled out:** counting every Ring (option 2); another number (option 3); no limit (option 4).

## Why

- On Omar Fostok's word, 2026-12-21, from the 26 Nov 2026 meeting notes.
- Event Rings are made for the person, so counting them would block event registration.

## What it changes

- [[F-11 Rings]] and [[S-18 Rings Story]]: a new part, *Ring limit*, on s16 and s18 (`/pm`).
- [[BD-11 Rings Backend Delivery]]: a count check in `POST /rings` and `POST /rings/:id/copy`, counting the person's own, active, non-event, non-company Rings; a new error code (`/backend`).
- [[FR-11 Rings Frontend Requirements]]: the count on My Rings ("4 of 5 Rings") and the limit sheet (`/frontend`).
- [[F-28 Subscription (Free vs Pro)]] and [[S-71 Subscription (Free vs Pro) Story]]: no change in the MVP; more Rings is a candidate for Pro later.

## Still open

- Whether more Rings becomes a Pro benefit once Pro can be bought.

## Log

- 2026-12-21 · decided by Omar Fostok, option 1 · `/pm`
- 2026-12-21 · flagged [[BD-11 Rings Backend Delivery]]: five Rings you made yourself: a count check in POST /rings and POST /rings/:id/copy (own, active, non-event, non-company Rings) with a new error code
- 2026-12-21 · flagged [[FR-11 Rings Frontend Requirements]]: five Rings you made yourself: the count on My Rings ("4 of 5 Rings") and the limit sheet
