---
id: ND-47
type: needs-decision
status: open
features: [delegated-admins]
blocks: ["BD-16 Delegated Admins Backend Delivery"]
decider: "owner"
screens: [s22]
affects: []
related: ["S-31 Delegated Admins Story", "FR-16 Delegated Admins Frontend Requirements"]
created: 2026-11-30
updated: 2026-11-30
tags: [needs-decision, needs-decision/open]
---

# ✅ ND-47 · What a content admin reads of a Ring's settings

**Status:** open · **Decider:** the owner (Omar Fostok) · **Raised:** 2026-11-30 · **Needed by:** [[BD-16 Delegated Admins Backend Delivery]] · **Feature:** [[F-16 Delegated Admins]]

> The needs-decision card: `draft` while the question is written, `open` once it is ready for the decider; it shows **Fulfilled** by itself once its decision card (D-NN) is `decided`. The cards in `blocks` are **Blocked · ND-47** while this is `draft` or `open` and return to their own status once it is fulfilled. Nobody edits their `status:` for this, and nobody types `fulfilled` or `decided` here.

## What has to be decided

When a **"Can edit what the Ring shows"** admin (`CONTENT_MANAGER`) opens a Ring, should `GET /rings/:id` give them the Ring's six settings and *Who it's for* (`purpose`), which they may not change? [[S-31 Delegated Admins Story]] S6 says the controls a level may not use are **absent** in the app; it does not say whether the server may still send the values.

## Notes

- On the branch `ring/F-16/admin-routes` (`c306644`, not merged) the admin read returns the same Ring the owner gets, settings and `purpose` included, plus `myLevel`; the app hides what the level does not allow ([[BD-16 Delegated Admins Backend Delivery]]).
- The two privacy settings (`membersCanSeeEachOther`, `membersCanSaveAttachments`) and `purpose` say how the owner runs the Ring; the three joining settings are visible in effect to anyone who tries to join.
- Leaving fields out by level makes the response differ by caller: the app must treat them as optional, and [[FR-16 Delegated Admins Frontend Requirements]] would say so.

## Options

1. **Send everything, the app hides it** (as built; the backend's recommendation): one shape for the owner and every admin; an admin is a trusted colleague on a company Ring.
2. **Send only what the level may change:** a `CONTENT_MANAGER` gets no settings and no `purpose`; a `MEMBER_MANAGER` gets the three joining settings only.
3. **In between:** every admin reads the three joining settings; `purpose` and the two privacy settings go to the owner only.

## Responsible

`decider` above: the owner (Omar Fostok). Needed before `ring/F-16/admin-routes` is merged; the frontend should be heard, since option 2 or 3 changes what the app can expect in the response.

## Decision

Fulfilled by [[D-47 Every admin reads the joining settings, the owner the rest]] — decided 2026-12-01 by Omar Fostok: option 3
