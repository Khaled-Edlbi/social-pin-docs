---
id: ND-58
type: needs-decision
status: open
features: [photo-library]
blocks: ["S-11 Photo Library Story"]
decider: "owner"
screens: [s29, s30]
owner: "Omar Fostok"
affects: []
related: ["D-58 The photos page says where each photo shows", "D-02 One main profile every Ring starts from", "BD-06 Photo Library Backend Delivery", "BD-10 Ring Projection Backend Delivery"]
created: 2026-12-21
updated: 2026-12-21
tags: [needs-decision, needs-decision/open]
---

# ✅ ND-58 · What the photos page clarifies

**Status:** open · **Decider:** owner · **Raised:** 2026-12-21 · **Needed by:** [[S-11 Photo Library Story]] · **Feature:** [[F-06 Photo Library]]

> The needs-decision card: `draft` while the question is written, `open` once it is ready for the decider; it shows **Fulfilled** by itself once its decision card (D-NN) is `decided`. The cards in `blocks` are **Blocked · ND-58** while this is `draft` or `open` and return to their own status once it is fulfilled. Nobody edits their `status:` for this, and nobody types `fulfilled` or `decided` here.

## What has to be decided

The 26 Nov 2026 notes only say "profile photos need clarifying". Before Photo Library takes a new part, it has to be clear whether this is a clearer page or new behaviour.

## Notes

- Built today: the library (`POST /files`, `GET /files?kind=image`, `DELETE /files/:id`, `usedBy`, `isMainPhoto`), the main photo (`PATCH /profiles/:id {avatarFileId}`) and a photo per Ring (`PATCH /rings/:ringId/projection {avatarFileId}`, `null` follows the main photo) ([[BD-06 Photo Library Backend Delivery]], [[BD-10 Ring Projection Backend Delivery]]).
- A Ring cannot show no photo: without its own, it shows the main photo.
- S-11 is fulfilled; a new part reopens it.
- Design: canvas screen 13 (*Your photos*).

## Options

1. **Only a clearer page** that says where each photo shows; no backend change. *Recommended.*
2. Also allow **no photo** in a Ring (a new mode on the projection).
3. Something else (a cover photo, a gallery).

## Responsible

`decider` above: the owner.

## Decision

Fulfilled by [[D-58 The photos page says where each photo shows]], decided 2026-12-21 by Omar Fostok: option 1.
