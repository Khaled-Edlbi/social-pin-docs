---
id: ND-65
type: needs-decision
status: open
features: [connections]
blocks: ["S-23 Connections Story"]
decider: "owner"
screens: [s17, s47]
owner: "Omar Fostok"
affects: []
related: ["D-65 Add back places them straight into your Ring", "D-14 Shared with me lists people, never the Ring", "D-18 Ring names shown when joined knowingly", "D-29 Connection detail opens a member who is not a connection", "BD-14 Connections Backend Delivery", "BD-09 Ring Members Backend Delivery"]
created: 2026-12-21
updated: 2026-12-21
tags: [needs-decision, needs-decision/open]
---

# ✅ ND-65 · Adding back someone who added you

**Status:** open · **Decider:** owner · **Raised:** 2026-12-21 · **Needed by:** [[S-23 Connections Story]] · **Feature:** [[F-14 Connections]]

> The needs-decision card: `draft` while the question is written, `open` once it is ready for the decider; it shows **Fulfilled** by itself once its decision card (D-NN) is `decided`. The cards in `blocks` are **Blocked · ND-65** while this is `draft` or `open` and return to their own status once it is fulfilled. Nobody edits their `status:` for this, and nobody types `fulfilled` or `decided` here.

## What has to be decided

The 26 Nov 2026 notes ask for a **follow-back**: when someone puts you in their Ring, you see their card but they see none of yours. An **Add back** button would share one of yours with them. Connections cannot take the part until it is decided whether Add back places them straight in your Ring or sends them something to accept.

## Notes

- The docs frame a connection as an access request, not a follow; Add back fits, because it shares *your* card.
- `GET /rings/shared-with-me` lists one row per person who shares a Ring with me, with no `userId` and no flag for "already in one of my Rings" ([[D-14 Shared with me lists people, never the Ring]]).
- An owner can already add any active, unblocked user with `POST /rings/:ringId/members`, a placed membership with no request ([[BD-09 Ring Members Backend Delivery]], [[D-29 Connection detail opens a member who is not a connection]]).
- A placed membership hides the Ring's name from the member ([[D-18 Ring names shown when joined knowingly]]).
- Design: canvas screen 12 (*Add them back*).

## Options

1. **Straight into the Ring you pick**, no accept step; they are not told the Ring's name. *Recommended.*
2. They get a request and must accept first.
3. No Add back for now.

## Responsible

`decider` above: the owner.

## Decision

Fulfilled by [[D-65 Add back places them straight into your Ring]], decided 2026-12-21 by Omar Fostok: option 1.
