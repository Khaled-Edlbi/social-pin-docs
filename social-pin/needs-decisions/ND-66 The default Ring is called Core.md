---
id: ND-66
type: needs-decision
status: open
features: [rings]
blocks: ["S-18 Rings Story"]
decider: "owner"
screens: [s08, s16, s24]
owner: "Omar Fostok"
affects: []
related: ["D-66 The default Ring is called the Core Ring", "D-22 The public page only says the Pin exists", "S-29 Companies Story", "BD-11 Rings Backend Delivery"]
created: 2026-12-21
updated: 2026-12-21
tags: [needs-decision, needs-decision/open]
---

# ✅ ND-66 · The default Ring is called Core

**Status:** open · **Decider:** owner · **Raised:** 2026-12-21 · **Needed by:** [[S-18 Rings Story]] · **Feature:** [[F-11 Rings]]

> The needs-decision card: `draft` while the question is written, `open` once it is ready for the decider; it shows **Fulfilled** by itself once its decision card (D-NN) is `decided`. The cards in `blocks` are **Blocked · ND-66** while this is `draft` or `open` and return to their own status once it is fulfilled. Nobody edits their `status:` for this, and nobody types `fulfilled` or `decided` here.

## What has to be decided

What the default Ring is called. The 26 Nov 2026 meeting notes call it the **Core Ring**; the app, the stories and the frontend notes call it the **Public** Ring. The Rings story cannot add its Core Ring part ([[S-18 Rings Story]]) until the name is settled, and the answer changes copy in every story that names the Public Ring.

## Notes

- The backend already has the rules: `Ring.isDefault`, one default per owner; `POST /rings/:id/default` moves it; `DELETE /rings/:id` refuses the default (409 `E_RING_04`); `complete-registration` creates the default Ring with the account ([[BD-11 Rings Backend Delivery]]). No name is stored as "Public" or "Core": the name is what registration gives the Ring, which S-18's *Open questions* already ask the backend to confirm.
- "Public" appears in S-18 S1, F-11, [[S-29 Companies Story]] ("Show company on my Public Ring"), FR-15 / FD-20 and [[D-22 The public page only says the Pin exists]].
- Design: canvas "Social Pin: 26 Nov notes, outside sign-up", screens 01–03.

## Options

1. **Rename it the Core Ring**: copy everywhere, and the name registration gives it. The rules stay: one per person, cannot be deleted, another Ring can be made the default. *Recommended.*
2. **Keep "Public".**
3. **Core as its own fixed Ring** that can never stop being the default: needs a new backend flag, since today "cannot be deleted" belongs to whichever Ring is the default.

## Responsible

`decider` above: the owner, before S-18's Core Ring part is written.

## Decision

Fulfilled by [[D-66 The default Ring is called the Core Ring]], decided 2026-12-21 by Omar Fostok: option 1.

## Log

- 2026-12-21 · renumbered from ND-55 (and D-55 → D-66): the code collided with ND-55 Parent and child events, raised on another machine and pushed first; it keeps 55 · `docs/admin/project/nd-55-collision` · `/admin`
