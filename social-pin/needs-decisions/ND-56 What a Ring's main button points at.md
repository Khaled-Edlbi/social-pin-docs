---
id: ND-56
type: needs-decision
status: open
features: [ring-projection]
blocks: ["S-17 Ring Projection Story"]
decider: "owner"
screens: [s24, s37, s44]
owner: "Omar Fostok"
affects: []
related: ["D-56 The main button uses a contact detail on its Ring", "D-03 Links entered once, switched on or off per Ring", "F-13 Widgets", "BD-10 Ring Projection Backend Delivery", "BD-13 Widgets Backend Delivery"]
created: 2026-12-21
updated: 2026-12-21
tags: [needs-decision, needs-decision/open]
---

# ✅ ND-56 · What a Ring's main button points at

**Status:** open · **Decider:** owner · **Raised:** 2026-12-21 · **Needed by:** [[S-17 Ring Projection Story]] · **Feature:** [[F-10 Ring Projection]]

> The needs-decision card: `draft` while the question is written, `open` once it is ready for the decider; it shows **Fulfilled** by itself once its decision card (D-NN) is `decided`. The cards in `blocks` are **Blocked · ND-56** while this is `draft` or `open` and return to their own status once it is fulfilled. Nobody edits their `status:` for this, and nobody types `fulfilled` or `decided` here.

## What has to be decided

The 26 Nov 2026 notes give each Ring one **main button**, the one thing people tap first on that Ring's card (Book a meeting, Connect, Visit my website, Email me, Call or WhatsApp). Ring Projection cannot add the part until it is settled where the button takes its target from, and how it sits next to Connect for someone who is not connected.

## Notes

- No main-button field exists on `Ring` or `RingProfile` ([[BD-10 Ring Projection Backend Delivery]]).
- Contact details are one library of links, switched on or off per Ring ([[D-03 Links entered once, switched on or off per Ring]]); `LINK_TYPE` already has `BOOKING`, `WHATSAPP`, `WHATSAPP_BUSINESS`, `EMAIL` and phone types.
- Widgets: the `RingWidget` table exists, with no endpoints and no Availability type ([[BD-13 Widgets Backend Delivery]]).
- Design: canvas screen 04 (*Main button*) and 10 (a stranger's card with Book a meeting next to Connect).

## Options

1. **A contact detail already switched on in that Ring, or Connect.** If that detail is later switched off in the Ring, the button falls back to Connect. *Recommended.*
2. **Its own value** (a URL, email or phone typed for the button), separate from the Ring's links.
3. **Only Connect or Book a meeting.**

And for who sees what: (a) **next to Connect** for someone not connected, the only button for someone in the Ring *(recommended)*; (b) replaces Connect; (c) shown to members only.

## Responsible

`decider` above: the owner, before S-17's main-button part is written.

## Decision

Fulfilled by [[D-56 The main button uses a contact detail on its Ring]], decided 2026-12-21 by Omar Fostok: option 1, with (a).
