---
id: ND-64
type: needs-decision
status: open
features: [connections]
blocks: ["S-23 Connections Story"]
decider: "owner"
screens: [s45, s46]
owner: "Omar Fostok"
affects: []
related: ["D-64 A deleted request shows as declined", "D-13 The requester sees a declined request", "D-17 Requests expire after 30 days, optional note, ask again at once", "D-27 Sent keeps declined and expired requests for 30 days", "BD-14 Connections Backend Delivery"]
created: 2026-12-21
updated: 2026-12-21
tags: [needs-decision, needs-decision/open]
---

# ✅ ND-64 · What deleting a received request shows

**Status:** open · **Decider:** owner · **Raised:** 2026-12-21 · **Needed by:** [[S-23 Connections Story]] · **Feature:** [[F-14 Connections]]

> The needs-decision card: `draft` while the question is written, `open` once it is ready for the decider; it shows **Fulfilled** by itself once its decision card (D-NN) is `decided`. The cards in `blocks` are **Blocked · ND-64** while this is `draft` or `open` and return to their own status once it is fulfilled. Nobody edits their `status:` for this, and nobody types `fulfilled` or `decided` here.

## What has to be decided

The 26 Nov 2026 notes add **Delete** to a received request, next to accept. Connections cannot take the part until it says what the person who sent the request sees, and whether they may ask again.

## Notes

- Today the receiver can decline (`POST /connections/requests/:id/decline`, with an undo held on the phone for 5 s); `DELETE /connections/requests/:id` is the *requester* cancelling their own request ([[BD-14 Connections Backend Delivery]]).
- [[D-13 The requester sees a declined request]]; [[D-27 Sent keeps declined and expired requests for 30 days]]; [[D-17 Requests expire after 30 days, optional note, ask again at once]].
- Design: canvas screen 11 (the bin button).

## Options

1. **The same as a decline**: it leaves the receiver's list with no undo, and the sender sees it declined. *Recommended.*
2. The sender is never told: it stays pending for them (reopens D-13).
3. No Delete button.

## Responsible

`decider` above: the owner.

## Decision

Fulfilled by [[D-64 A deleted request shows as declined]], decided 2026-12-21 by Omar Fostok: option 1.
