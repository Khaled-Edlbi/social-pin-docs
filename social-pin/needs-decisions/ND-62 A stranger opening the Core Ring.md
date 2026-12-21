---
id: ND-62
type: needs-decision
status: open
features: [ring-access, discover-hub]
blocks: ["S-15 Ring Access Engine Story", "S-42 Discover Hub & Search Story"]
decider: "owner"
screens: [s38, s44]
owner: "Omar Fostok"
affects: []
related: ["D-62 Signed-in people may open a stranger's Core Ring", "D-41 Discover searches people by part of their Pin name", "D-22 The public page only says the Pin exists", "BD-08 Ring Access Engine Backend Delivery", "BD-19 Discover Hub & Search Backend Delivery", "BD-18 Badge & QR Backend Delivery"]
created: 2026-12-21
updated: 2026-12-21
tags: [needs-decision, needs-decision/open]
---

# ✅ ND-62 · A stranger opening the Core Ring

**Status:** open · **Decider:** owner · **Raised:** 2026-12-21 · **Needed by:** [[S-15 Ring Access Engine Story]], [[S-42 Discover Hub & Search Story]] · **Feature:** [[F-08 Ring Access Engine]]

> The needs-decision card: `draft` while the question is written, `open` once it is ready for the decider; it shows **Fulfilled** by itself once its decision card (D-NN) is `decided`. The cards in `blocks` are **Blocked · ND-62** while this is `draft` or `open` and return to their own status once it is fulfilled. Nobody edits their `status:` for this, and nobody types `fulfilled` or `decided` here.

## What has to be decided

The 26 Nov 2026 notes want people to see the public (Core) Ring of someone they are not connected to. Today a stranger found in search shows name and photo only and does not open. The access engine and Discover cannot take the part until it is decided who may open a stranger's Core Ring and whether a person can turn it off.

## Notes

- The access rule is "the Ring you are in, or nothing"; `GET /views/pin/:pinName` returns one 404 `E_RING_ACCESS_01` for unknown, not shared and blocked ([[BD-08 Ring Access Engine Backend Delivery]]).
- Search rows carry `canOpenCard: false` for strangers ([[BD-19 Discover Hub & Search Backend Delivery]]).
- A scan already shows the presented Ring without membership (`assertRingPresented`, [[BD-18 Badge & QR Backend Delivery]]): the same path can serve the Core Ring.
- [[D-41 Discover searches people by part of their Pin name]] rule 3: a stranger's row "doesn't open their card". S-42 S5 and the Privacy screen promise strangers never see anything shared in Rings.
- [[D-22 The public page only says the Pin exists]]: the public web page shows nothing from a Ring.
- Email and phone are off by default in every Ring; [[D-66 The default Ring is called the Core Ring]] and S-17's *Keep the Core Ring public* make the Core Ring the public one.
- Design: canvas screen 10 (*Someone you don't know*).

## Options

1. **Signed-in, unblocked people may open a stranger's Core Ring**, with a privacy switch "Strangers can see my Core Ring", **on by default**; the web page stays as D-22. *Recommended.*
2. The same, the switch off by default.
3. Always visible, no switch.
4. No: D-41 rule 3 stays.

## Responsible

`decider` above: the owner.

## Decision

Fulfilled by [[D-62 Signed-in people may open a stranger's Core Ring]], decided 2026-12-21 by Omar Fostok: option 1.
