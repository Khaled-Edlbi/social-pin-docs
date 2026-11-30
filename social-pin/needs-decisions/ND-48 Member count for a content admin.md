---
id: ND-48
type: needs-decision
status: open
features: [delegated-admins]
blocks: ["BD-16 Delegated Admins Backend Delivery"]
decider: "owner"
screens: [s22]
affects: []
related: ["S-31 Delegated Admins Story", "FR-16 Delegated Admins Frontend Requirements", "BD-03 Counts Backend Delivery"]
created: 2026-11-30
updated: 2026-11-30
tags: [needs-decision, needs-decision/open]
---

# ❓ ND-48 · Member count for a content admin

**Status:** open · **Decider:** the owner (Omar Fostok) · **Raised:** 2026-11-30 · **Needed by:** [[BD-16 Delegated Admins Backend Delivery]] · **Feature:** [[F-16 Delegated Admins]]

> The needs-decision card: `draft` while the question is written, `open` once it is ready for the decider; it shows **Fulfilled** by itself once its decision card (D-NN) is `decided`. The cards in `blocks` are **Blocked · ND-48** while this is `draft` or `open` and return to their own status once it is fulfilled. Nobody edits their `status:` for this, and nobody types `fulfilled` or `decided` here.

## What has to be decided

Does a **"Can edit what the Ring shows"** admin (`CONTENT_MANAGER`) see **how many members the Ring has**? They may not open the roster ([[S-31 Delegated Admins Story]] S6: no People tab writes; "the tab shows what any member may see, or nothing"). The story does not say whether the count alone is theirs.

## Notes

- On the branch `ring/F-16/admin-routes` (`c306644`, not merged) `memberCount` on `GET /rings/:id` is the number for the owner and a `MEMBER_MANAGER`, and `null` for a `CONTENT_MANAGER` ([[BD-16 Delegated Admins Backend Delivery]]). The session that built it chose this; it is not in the story or in [[FR-16 Delegated Admins Frontend Requirements]].
- A plain member sees a Ring's count only when the owner allows it (*members can see each other*, [[BD-03 Counts Backend Delivery]]).
- With `null` the app shows no count on the Ring's page for that admin.

## Options

1. **`null`, as built:** the count belongs to those who manage who's in the Ring.
2. **The number, for every admin.**
3. **As a member would see it** (the backend's recommendation): the number when *members can see each other* is on, `null` otherwise; an admin never learns less than a member, and no more.

## Responsible

`decider` above: the owner (Omar Fostok). Needed before `ring/F-16/admin-routes` is merged.

## Decision

— (answered on its decision card, never written here: the PM or the owner, on the user's word, runs `node scripts/build-tree.mjs --scaffold decision ND-48 "<the answer>"`, fills the decision card D-NN (what was decided, why, what it changes with every feature and card in its `affects`, what stays open) and sets it `decided` with `decidedBy` and `decidedAt`; this card then shows Fulfilled by itself; the H1 gets ✅, and this line is replaced by "Fulfilled by" and a wikilink to the decision card, then "decided 2026-11-30 by <who>: option <n>"; then `--impact D-NN` and flag the notes it lists)
