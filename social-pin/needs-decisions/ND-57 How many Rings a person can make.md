---
id: ND-57
type: needs-decision
status: open
features: [rings]
blocks: ["S-18 Rings Story"]
decider: "owner"
screens: [s16, s18]
owner: "Omar Fostok"
affects: []
related: ["D-57 Five Rings you made yourself, no paid extra in the MVP", "D-40 The bell count, the tab cross-fade and Go Pro coming soon stay", "D-45 Each attendee owns their own Event Ring", "S-71 Subscription (Free vs Pro) Story", "BD-11 Rings Backend Delivery"]
created: 2026-12-21
updated: 2026-12-21
tags: [needs-decision, needs-decision/open]
---

# ✅ ND-57 · How many Rings a person can make

**Status:** open · **Decider:** owner · **Raised:** 2026-12-21 · **Needed by:** [[S-18 Rings Story]] · **Feature:** [[F-11 Rings]]

> The needs-decision card: `draft` while the question is written, `open` once it is ready for the decider; it shows **Fulfilled** by itself once its decision card (D-NN) is `decided`. The cards in `blocks` are **Blocked · ND-57** while this is `draft` or `open` and return to their own status once it is fulfilled. Nobody edits their `status:` for this, and nobody types `fulfilled` or `decided` here.

## What has to be decided

The 26 Nov 2026 notes ask for a limit on how many Rings a person can have. S-18 cannot add the limit until it says the number, which Rings count, whether more can be bought, and what happens to people already over it.

## Notes

- No limit exists: `POST /rings` checks the type, a name clash, the parent and the profile ([[BD-11 Rings Backend Delivery]]).
- Plans: `User.accountType` (FREE / PRO) and a `Subscription` table exist, with no endpoints; Rings are not in S-71's Pro list ([[S-71 Subscription (Free vs Pro) Story]]).
- [[D-40 The bell count, the tab cross-fade and Go Pro coming soon stay]]: Go Pro stays "coming soon", nothing can be bought in the MVP.
- Event Rings are created automatically, one per registration ([[D-45 Each attendee owns their own Event Ring]]); company (`CORPORATE`) Rings and temporary Rings exist; `MERGE` and `AUTO_DELETE` archive rather than delete.
- Design: canvas screen 05 (*You have 5 of 5 Rings*).

## Options

1. **5 Rings you made yourself**, Core included; Event, company and archived Rings do not count; no paid extra in the MVP; people already over 5 keep theirs but cannot add. *Recommended.*
2. 5, every Ring counts (registering for events would fill it).
3. Another number, same rules as option 1.
4. No limit for now.

## Responsible

`decider` above: the owner, before S-18's limit part is written.

## Decision

Fulfilled by [[D-57 Five Rings you made yourself, no paid extra in the MVP]], decided 2026-12-21 by Omar Fostok: option 1.
