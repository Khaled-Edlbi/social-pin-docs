---
id: ND-59
type: needs-decision
status: open
features: [badge-qr]
blocks: ["S-37 Badge & QR Story"]
decider: "owner"
screens: [s34, s44]
owner: "Omar Fostok"
affects: []
related: ["D-59 The badge code changes every 60 seconds", "D-11 The badge code stays the same for its day", "S-71 Subscription (Free vs Pro) Story", "BD-18 Badge & QR Backend Delivery", "BD-14 Connections Backend Delivery"]
created: 2026-12-21
updated: 2026-12-21
tags: [needs-decision, needs-decision/open]
---

# ✅ ND-59 · How long a badge code lives

**Status:** open · **Decider:** owner · **Raised:** 2026-12-21 · **Needed by:** [[S-37 Badge & QR Story]] · **Feature:** [[F-18 Badge & QR]]

> The needs-decision card: `draft` while the question is written, `open` once it is ready for the decider; it shows **Fulfilled** by itself once its decision card (D-NN) is `decided`. The cards in `blocks` are **Blocked · ND-59** while this is `draft` or `open` and return to their own status once it is fulfilled. Nobody edits their `status:` for this, and nobody types `fulfilled` or `decided` here.

## What has to be decided

The 26 Nov 2026 notes want the badge QR to be temporary with a live countdown, so a photo of the badge stops working. [[D-11 The badge code stays the same for its day]] chose one code all day on purpose. Badge & QR cannot take the part until the code's lifetime is decided, and what happens to Connect when the scanned code has already changed.

## Notes

- Today `POST /rings/:ringId/qr` returns the same code inside a 24 h window (`expiresAt = issuedAt + 24 h`, hard-coded) ([[BD-18 Badge & QR Backend Delivery]]).
- The event pass already uses 60 s codes in the same table (`PASS_CODE_TTL_MS` 60 000, `PASS_REUSE_MIN_LEFT_MS` 15 000).
- Connect, Block and relationship by `{ qrToken }` need a live token ([[BD-14 Connections Backend Delivery]]): with 60 s codes, a Connect tapped a minute after the scan would fail.
- S-37 and FR-18 say "rotates every 24 h"; [[S-71 Subscription (Free vs Pro) Story]] calls the 24 h code the Free behaviour.
- Design: canvas screen 06 (*New code in 0:42*).

## Options

1. **60 s with a countdown, and 10 minutes of grace**: someone who scanned can still Connect for 10 minutes after the scan. *Recommended.*
2. 60 s, no grace: Connect within a minute or scan again.
3. Keep one code a day (D-11 stays).

## Responsible

`decider` above: the owner.

## Decision

Fulfilled by [[D-59 The badge code changes every 60 seconds]], decided 2026-12-21 by Omar Fostok: option 1.
