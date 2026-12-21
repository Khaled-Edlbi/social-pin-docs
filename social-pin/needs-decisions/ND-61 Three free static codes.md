---
id: ND-61
type: needs-decision
status: open
features: [badge-qr, subscription]
blocks: ["S-37 Badge & QR Story", "S-71 Subscription (Free vs Pro) Story"]
decider: "owner"
screens: [s34]
owner: "Omar Fostok"
affects: []
related: ["D-61 Three free static codes on socialpin.me links", "D-12 The badge QR is a socialpin.me link", "D-35 A join code can be shown as a QR", "D-40 The bell count, the tab cross-fade and Go Pro coming soon stay", "BD-18 Badge & QR Backend Delivery", "BD-17 Ring Invitations & Join Backend Delivery"]
created: 2026-12-21
updated: 2026-12-21
tags: [needs-decision, needs-decision/open]
---

# ✅ ND-61 · Three free static codes

**Status:** open · **Decider:** owner · **Raised:** 2026-12-21 · **Needed by:** [[S-37 Badge & QR Story]], [[S-71 Subscription (Free vs Pro) Story]] · **Feature:** [[F-18 Badge & QR]]

> The needs-decision card: `draft` while the question is written, `open` once it is ready for the decider; it shows **Fulfilled** by itself once its decision card (D-NN) is `decided`. The cards in `blocks` are **Blocked · ND-61** while this is `draft` or `open` and return to their own status once it is fulfilled. Nobody edits their `status:` for this, and nobody types `fulfilled` or `decided` here.

## What has to be decided

The 26 Nov 2026 notes add **static codes**: codes that never change, for printing (a business card, a stand sign), a limited number free. The docs make a permanent code Pro-only and wait on the socialpin.me domain, so Badge & QR and Subscription cannot take the part until it is decided how many are free, what each one does, and whether they wait for the domain.

## Notes

- A permanent code is Pro-only: [[S-71 Subscription (Free vs Pro) Story]], [[F-28 Subscription (Free vs Pro)]], S-37 ("A permanent code … is part of Pro"); nothing can be bought in the MVP ([[D-40 The bell count, the tab cross-fade and Go Pro coming soon stay]]).
- [[D-12 The badge QR is a socialpin.me link]]: printed codes wait on the domain and app links; the `/q/<token>` route and the app-link files do not exist yet.
- Ring join codes come close (QR, turn off, use count, 10 per Ring), but use `socialpin://join/<CODE>`, count joins not scans, and a knowing join shows the Ring's name ([[BD-17 Ring Invitations & Join Backend Delivery]], [[D-35 A join code can be shown as a QR]]).
- `ring_qr_tokens` has no "never expires" row ([[BD-18 Badge & QR Backend Delivery]]).
- Design: canvas screens 07 (*Make a static code*) and 08 (*Static codes*).

## Options

1. **3 free badge codes that never change**, each opening a chosen Ring, with auto-accept, turn off and a scan count, on socialpin.me links, **built now as if the link is ready**.
2. 3 free, shipped only once the socialpin.me link works. *Recommended.*
3. 3 free, app-only links first.
4. Keep them Pro-only.

## Responsible

`decider` above: the owner.

## Decision

Fulfilled by [[D-61 Three free static codes on socialpin.me links]], decided 2026-12-21 by Omar Fostok: option 1.
