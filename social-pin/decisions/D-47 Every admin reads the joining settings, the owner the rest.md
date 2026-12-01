---
id: D-47
type: decision
status: decided
features: [delegated-admins]
decision: ND-47
decidedBy: "Omar Fostok"
decidedAt: 2026-12-01
owner: "Omar Fostok"
affects: ["BD-16 Delegated Admins Backend Delivery", "S-31 Delegated Admins Story", "FR-16 Delegated Admins Frontend Requirements"]
related: ["ND-47 What a content admin reads of a Ring's settings", "D-36 Who it's for stays the owner's alone"]
created: 2026-12-01
updated: 2026-12-01
tags: [decision, decision/decided]
---

# ✅ D-47 · Every admin reads the joining settings, the owner the rest

**Answers:** [[ND-47 What a content admin reads of a Ring's settings]] · **Decided by:** Omar Fostok · **On:** 2026-12-01 · **Feature:** [[F-16 Delegated Admins]]

> This card is the answer to [[ND-47 What a content admin reads of a Ring's settings]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-47 What a content admin reads of a Ring's settings]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 3: in between.**

- **Every admin** reads **the three joining settings** (who can request to join, approve each one, members can invite others) on `GET /rings/:id`.
- **"Who it's for" (`purpose`) and the two privacy settings** (members can see each other, members can save attachments) are sent **to the owner only**.

## Why

- On Omar Fostok's word, 2026-12-01.
- It keeps [[D-36 Who it's for stays the owner's alone|D-36]]: who it's for is never shown to a member, and an admin is a member.
- The joining settings are visible in effect to anyone who tries to join; the privacy settings and the purpose say how the owner runs the Ring.
- **Ruled out:** send everything and let the app hide it (option 1, as built); send only what the level may change (option 2).

## What it changes

- [[BD-16 Delegated Admins Backend Delivery]]: the admin read of `GET /rings/:id` leaves out `purpose`, `membersCanSeeEachOther` and `membersCanSaveAttachments` for any admin, on `ring/F-16/admin-routes` before the merge (`/backend`).
- [[FR-16 Delegated Admins Frontend Requirements]]: the three fields are optional in the response and absent for an admin (`/frontend`).
- [[S-31 Delegated Admins Story]]: S6 says an admin reads the joining settings and never who it's for or the privacy settings (`/pm`).

## Still open

- Nothing on this question.

## Log

- 2026-12-01 · decided by Omar Fostok; flagged [[BD-16 Delegated Admins Backend Delivery]], [[S-31 Delegated Admins Story]], [[FR-16 Delegated Admins Frontend Requirements]]
