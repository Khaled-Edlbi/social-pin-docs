---
id: ND-60
type: needs-decision
status: open
features: [badge-qr]
blocks: ["S-37 Badge & QR Story"]
decider: "owner"
screens: [s34, s44]
owner: "Omar Fostok"
affects: []
related: ["D-60 Auto-accept is a per-Ring switch, off by default", "D-35 A join code can be shown as a QR", "D-28 Scan someone in is not in the MVP", "D-18 Ring names shown when joined knowingly", "BD-18 Badge & QR Backend Delivery", "BD-14 Connections Backend Delivery", "BD-17 Ring Invitations & Join Backend Delivery"]
created: 2026-12-21
updated: 2026-12-21
tags: [needs-decision, needs-decision/open]
---

# ✅ ND-60 · Accepting badge scans automatically

**Status:** open · **Decider:** owner · **Raised:** 2026-12-21 · **Needed by:** [[S-37 Badge & QR Story]] · **Feature:** [[F-18 Badge & QR]]

> The needs-decision card: `draft` while the question is written, `open` once it is ready for the decider; it shows **Fulfilled** by itself once its decision card (D-NN) is `decided`. The cards in `blocks` are **Blocked · ND-60** while this is `draft` or `open` and return to their own status once it is fulfilled. Nobody edits their `status:` for this, and nobody types `fulfilled` or `decided` here.

## What has to be decided

The 26 Nov 2026 notes add an **"Accept scans automatically"** switch: people who scan your code get into a Ring without waiting for you. Two decided rules stand against it, so the badge story cannot take the part until it is decided whether, where, and what the person who gets in sees.

## Notes

- A badge scan never adds anyone to a Ring; Connect then Accept with `{ ringId }` is the only way in ([[BD-18 Badge & QR Backend Delivery]], [[BD-14 Connections Backend Delivery]]).
- Join codes already allow joining without approval (`joinPolicy`, `requireApproval = false`, per Ring) ([[BD-17 Ring Invitations & Join Backend Delivery]]).
- [[D-35 A join code can be shown as a QR]]: "a personal badge never offers a Ring to join". [[D-28 Scan someone in is not in the MVP]]: adding someone without asking can wait.
- [[D-18 Ring names shown when joined knowingly]]: a placed membership hides the Ring's name, a knowing join shows it.
- The prototype's badge (s34) already draws the switch; the app removed it.
- Design: canvas screens 06 and 07.

## Options

1. **A per-Ring switch (and per static code), off by default**; the person who gets in does not see the Ring's name. *Recommended.*
2. The same, and they see the Ring's name.
3. On printed static codes only, never on the phone badge.
4. No: every scan stays a request.

## Responsible

`decider` above: the owner.

## Decision

Fulfilled by [[D-60 Auto-accept is a per-Ring switch, off by default]], decided 2026-12-21 by Omar Fostok: option 1.
