---
id: ND-46
type: needs-decision
status: open
features: [delegated-admins]
blocks: ["BD-16 Delegated Admins Backend Delivery"]
decider: "owner"
screens: [s22]
affects: []
related: ["S-31 Delegated Admins Story", "FR-16 Delegated Admins Frontend Requirements", "BD-11 Rings Backend Delivery"]
created: 2026-11-30
updated: 2026-11-30
tags: [needs-decision, needs-decision/open]
---

# ❓ ND-46 · Ring fields an admin may not change

**Status:** open · **Decider:** the owner (Omar Fostok) · **Raised:** 2026-11-30 · **Needed by:** [[BD-16 Delegated Admins Backend Delivery]] · **Feature:** [[F-16 Delegated Admins]]

> The needs-decision card: `draft` while the question is written, `open` once it is ready for the decider; it shows **Fulfilled** by itself once its decision card (D-NN) is `decided`. The cards in `blocks` are **Blocked · ND-46** while this is `draft` or `open` and return to their own status once it is fulfilled. Nobody edits their `status:` for this, and nobody types `fulfilled` or `decided` here.

## What has to be decided

May a Ring's admin change the Ring's **parent Ring** (`parentRingId`), **the profile it shows** (`profileId`) and **whether it is temporary** (`isTemporary`) through `PATCH /rings/:id`, or are these the owner's only? [[S-31 Delegated Admins Story]] A4 names what an admin edits (name, colour and icon, dates, *What this Ring shows*) and what stays the owner's (who it's for, the two privacy settings, delete, default); it does not name these three. If they stay open to admins, a colleague can re-parent the owner's Ring, switch which of the owner's profiles it shows, or turn a lasting Ring into a temporary one.

## Notes

- On `main` and on the branch `ring/F-16/admin-routes` (`c306644`, not merged) all three are accepted from any admin who may send `PATCH /rings/:id`; the branch left them unchanged on purpose ([[BD-16 Delegated Admins Backend Delivery]]).
- `parentRingId` and `profileId` must already be the owner's own Ring and profile (400 `E_RING_06`, `E_RING_08`), so an admin can only choose among the owner's things, never bring their own.
- The app's Edit Ring (s22) shows dates to an admin (S6); whether its *temporary* switch is part of "dates" is the same question.
- Each option is a small change on the branch; neither needs a migration.

## Options

1. **Owner only, all three** (the backend's recommendation): they change the Ring's place among the owner's Rings and which of the owner's profiles is shown; 403 `E_RING_05` for an admin, and the app leaves them out for an admin.
2. **`isTemporary` with the dates for any admin; `parentRingId` and `profileId` owner only.**
3. **As today:** any admin who may edit the Ring may send all three.

## Responsible

`decider` above: the owner (Omar Fostok). Needed before `ring/F-16/admin-routes` is merged; the backend builds whichever option is chosen.

## Decision

— (answered on its decision card, never written here: the PM or the owner, on the user's word, runs `node scripts/build-tree.mjs --scaffold decision ND-46 "<the answer>"`, fills the decision card D-NN (what was decided, why, what it changes with every feature and card in its `affects`, what stays open) and sets it `decided` with `decidedBy` and `decidedAt`; this card then shows Fulfilled by itself; the H1 gets ✅, and this line is replaced by "Fulfilled by" and a wikilink to the decision card, then "decided 2026-11-30 by <who>: option <n>"; then `--impact D-NN` and flag the notes it lists)
