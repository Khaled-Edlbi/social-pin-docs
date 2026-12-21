---
id: ND-63
type: needs-decision
status: open
features: [connections]
blocks: ["S-23 Connections Story"]
decider: "owner"
screens: [s46]
owner: "Omar Fostok"
affects: []
related: ["D-63 Accept puts a person in several Rings at once", "D-15 Several Rings per connection, remove or disconnect", "BD-14 Connections Backend Delivery"]
created: 2026-12-21
updated: 2026-12-21
tags: [needs-decision, needs-decision/open]
---

# ✅ ND-63 · Accepting into several Rings at once

**Status:** open · **Decider:** owner · **Raised:** 2026-12-21 · **Needed by:** [[S-23 Connections Story]] · **Feature:** [[F-14 Connections]]

> The needs-decision card: `draft` while the question is written, `open` once it is ready for the decider; it shows **Fulfilled** by itself once its decision card (D-NN) is `decided`. The cards in `blocks` are **Blocked · ND-63** while this is `draft` or `open` and return to their own status once it is fulfilled. Nobody edits their `status:` for this, and nobody types `fulfilled` or `decided` here.

## What has to be decided

The 26 Nov 2026 notes want a received request accepted into **several Rings at once**. [[D-15 Several Rings per connection, remove or disconnect]] allows several Rings per connection but puts the person in one at accept. Connections cannot take the part until that is settled.

## Notes

- `POST /connections/requests/:id/accept` takes one `{ ringId, startsAt?, expiresAt? }` and writes one `grantedRingId`, in one transaction ([[BD-14 Connections Backend Delivery]]).
- More Rings are added afterwards from Connection detail (s47) with `POST /rings/:ringId/members`.
- Design: canvas screen 11 (*A connection request*).

## Options

1. **Yes: tick one or more Rings on the accept screen, saved in one step.** *Recommended.*
2. No: one Ring at accept, more from s47 (today).

## Responsible

`decider` above: the owner.

## Decision

Fulfilled by [[D-63 Accept puts a person in several Rings at once]], decided 2026-12-21 by Omar Fostok: option 1.
