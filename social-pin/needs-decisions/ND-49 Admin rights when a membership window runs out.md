---
id: ND-49
type: needs-decision
status: open
features: [delegated-admins]
blocks: ["BD-16 Delegated Admins Backend Delivery"]
decider: "owner"
screens: [s15, s16]
affects: []
related: ["S-31 Delegated Admins Story", "FR-16 Delegated Admins Frontend Requirements", "BD-09 Ring Members Backend Delivery"]
created: 2026-11-30
updated: 2026-11-30
tags: [needs-decision, needs-decision/open]
---

# ❓ ND-49 · Admin rights when a membership window runs out

**Status:** open · **Decider:** the owner (Omar Fostok) · **Raised:** 2026-11-30 · **Needed by:** [[BD-16 Delegated Admins Backend Delivery]] · **Feature:** [[F-16 Delegated Admins]]

> The needs-decision card: `draft` while the question is written, `open` once it is ready for the decider; it shows **Fulfilled** by itself once its decision card (D-NN) is `decided`. The cards in `blocks` are **Blocked · ND-49** while this is `draft` or `open` and return to their own status once it is fulfilled. Nobody edits their `status:` for this, and nobody types `fulfilled` or `decided` here.

## What has to be decided

An admin's membership of the Ring can have an end date (its window). When that date passes, **do the admin rights end, and do they come back if the owner renews the membership?** [[S-31 Delegated Admins Story]] A6 ends the rights when the admin leaves the Ring or is removed from it; it does not mention a membership that simply runs out.

## Notes

- On the branch `ring/F-16/admin-routes` (`c306644`, not merged) the rights need a **live** membership, so they stop the moment the window ends, and, as the building session reports it, a renewed membership comes back **without** admin rights. This is the building session's reading, not the story's ([[BD-16 Delegated Admins Backend Delivery]]).
- A2 says an admin is a current member of the Ring, which supports ending the rights with the window.
- Nothing is announced in any case (A6); the Ring leaves *Rings you manage* and the next write answers 403.
- The owner is not told that an admin's window ran out, so with option 1 an owner who renews the membership must also remember to make the person an admin again.

## Options

1. **End for good, as built:** a lapsed window ends the rights like a removal; the owner appoints again after renewing.
2. **Suspend, then return** (the backend's recommendation): no rights while the membership is lapsed, and the same level again when it is renewed; the row is removed only on leaving, removal, a block or deletion.
3. **Keep the rights:** the window limits what the person sees as a member, not what they may run.

## Responsible

`decider` above: the owner (Omar Fostok). Needed before `ring/F-16/admin-routes` is merged; the PM adds the answer to S-31 A6.

## Decision

— (answered on its decision card, never written here: the PM or the owner, on the user's word, runs `node scripts/build-tree.mjs --scaffold decision ND-49 "<the answer>"`, fills the decision card D-NN (what was decided, why, what it changes with every feature and card in its `affects`, what stays open) and sets it `decided` with `decidedBy` and `decidedAt`; this card then shows Fulfilled by itself; the H1 gets ✅, and this line is replaced by "Fulfilled by" and a wikilink to the decision card, then "decided 2026-11-30 by <who>: option <n>"; then `--impact D-NN` and flag the notes it lists)
