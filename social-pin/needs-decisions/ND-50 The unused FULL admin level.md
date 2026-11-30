---
id: ND-50
type: needs-decision
status: open
features: [delegated-admins]
blocks: ["BD-16 Delegated Admins Backend Delivery"]
decider: "owner"
screens: []
affects: []
related: ["S-31 Delegated Admins Story", "Database & Migrations"]
created: 2026-11-30
updated: 2026-11-30
tags: [needs-decision, needs-decision/open]
---

# ❓ ND-50 · The unused FULL admin level

**Status:** open · **Decider:** the owner (Omar Fostok) · **Raised:** 2026-11-30 · **Needed by:** [[BD-16 Delegated Admins Backend Delivery]] · **Feature:** [[F-16 Delegated Admins]]

> The needs-decision card: `draft` while the question is written, `open` once it is ready for the decider; it shows **Fulfilled** by itself once its decision card (D-NN) is `decided`. The cards in `blocks` are **Blocked · ND-50** while this is `draft` or `open` and return to their own status once it is fulfilled. Nobody edits their `status:` for this, and nobody types `fulfilled` or `decided` here.

## What has to be decided

The database knows a **third admin level, `FULL`** ("may do both, plus appoint further admins"), which [[S-31 Delegated Admins Story]] A3 rules out: two levels, and only the owner appoints. Should `FULL` be **removed from the database** now, or kept unused for a later version?

## Notes

- On the branch `ring/F-16/admin-routes` (`c306644`, not merged) no route gives `FULL` (a request for it is a 400), a row holding it acts as `MEMBER_MANAGER`, and it reads as `MEMBER_MANAGER` on the wire ([[BD-16 Delegated Admins Backend Delivery]]).
- No `RingAdmin` row can exist on `main` today, so no row holds `FULL` in any environment the routes have run against; removing it needs a migration, but loses nothing.
- The story's *Open questions* leaves "more than two levels" for a later part.
- The client never sees `FULL` either way.

## Options

1. **Keep it, unused** (the backend's recommendation): no migration now; a later part that adds levels decides its fate.
2. **Remove it now:** a migration drops the value, and the two special cases in the code go with it.

## Responsible

`decider` above: the owner (Omar Fostok), on the backend's advice; this one changes nothing a user sees and need not hold the merge.

## Decision

— (answered on its decision card, never written here: the PM or the owner, on the user's word, runs `node scripts/build-tree.mjs --scaffold decision ND-50 "<the answer>"`, fills the decision card D-NN (what was decided, why, what it changes with every feature and card in its `affects`, what stays open) and sets it `decided` with `decidedBy` and `decidedAt`; this card then shows Fulfilled by itself; the H1 gets ✅, and this line is replaced by "Fulfilled by" and a wikilink to the decision card, then "decided 2026-11-30 by <who>: option <n>"; then `--impact D-NN` and flag the notes it lists)
