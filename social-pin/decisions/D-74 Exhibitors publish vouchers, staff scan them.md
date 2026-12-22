---
id: D-74
type: decision
status: decided
features: [vouchers, exhibitors-booths, exhibitor-workspace, exhibitor]
decision: ND-74
decidedBy: "Omar Fostok"
decidedAt: 2026-12-22
owner: "Omar Fostok"
affects: ["F-61 Vouchers", "F-49 Exhibitors & Booths", "F-60 Exhibitor Workspace", "F-24 Exhibitor", "F-23 Events During"]
related: ["ND-74 Exhibitor vouchers", "D-73 One downloadable event badge per registration"]
created: 2026-12-22
updated: 2026-12-22
tags: [decision, decision/decided]
---

# ✅ D-74 · Exhibitors publish vouchers, staff scan them

**Answers:** [[ND-74 Exhibitor vouchers]] · **Decided by:** Omar Fostok · **On:** 2026-12-22 · **Feature:** [[F-61 Vouchers]], [[F-49 Exhibitors & Booths]]

> This card is the answer to [[ND-74 Exhibitor vouchers]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-74 Exhibitor vouchers]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 1. Vouchers are a new feature.**

- **Exhibitors publish** vouchers for their stand; a voucher is **shown to visitors at once**, with no approval step.
- The **organizer can hide** any voucher.
- To redeem, the **exhibitor's staff scan the visitor's code** (the visitor's code in event mode, [[F-23 Events During]]).
- **One use per person by default.**
- The **exhibitor pays** for what the voucher gives; Social Pin takes no payment for it.
- The exhibitor sees **counts only** (how many redeemed), never a list of who.
- **Ruled out:** an approval step before a voucher shows (option 2); no vouchers (option 3).

## Why

- On Omar Fostok's word, 2026-12-22 (the event decisions of 22 Dec 2026).
- It brings visitors to stands without turning Social Pin into a payment or a lead list: counts only keeps the visitor's identity out of it.

## What it changes

- [[F-61 Vouchers]]: the new feature, created 2026-12-22 on Omar Fostok's word, release MVP.
- [[F-60 Exhibitor Workspace]]: the exhibitor publishes vouchers and sees their counts.
- [[F-49 Exhibitors & Booths]]: the organizer can hide a voucher.
- [[F-24 Exhibitor]]: visitors see an exhibitor's vouchers in the app; stand staff scan the visitor's code to redeem.
- [[F-23 Events During]]: the visitor's code is what stand staff scan.

## Answered since (2026-12-22, Omar Fostok)

- **The exhibitor sets the uses per person** (**once** by default) and **may set a total limit** for the voucher.
- **Vouchers belong to the Dashboard module**: [[F-61 Vouchers]].
- **A voucher ends no later than the event** ([[S-132 Vouchers Story]] S1).
- **A live voucher can't be edited**: the exhibitor ends it and publishes a new one.
- **Only people registered for the event see its vouchers**; never on the public event page.
- **Turning the Vouchers module off hides every voucher**; their **counts stay in the reports**.

## Still open

- Nothing on this card.

## Log

- 2026-12-22 · flagged [[S-123 Exhibitors & Booths Story]]: exhibitor vouchers (new feature): exhibitors publish, shown at once, organizer can hide, staff scan the visitor's code, one use per person by default, exhibitor pays, counts only
- 2026-12-22 · flagged [[S-59 Exhibitor Story]]: exhibitor vouchers (new feature): exhibitors publish, shown at once, organizer can hide, staff scan the visitor's code, one use per person by default, exhibitor pays, counts only
- 2026-12-22 · flagged [[FR-49 Exhibitors & Booths Frontend Requirements]]: exhibitor vouchers (new feature): exhibitors publish, shown at once, organizer can hide, staff scan the visitor's code, one use per person by default, exhibitor pays, counts only
- 2026-12-22 · flagged [[S-132 Vouchers Story]]: A voucher ends no later than the event; a live voucher can't be edited, only ended and replaced; seen by registered people only; turning the module off hides them, counts stay in reports. For /pm
- 2026-12-22 · flagged [[FR-58 Vouchers Frontend Requirements]]: Ends no later than the event; no editing of a live voucher; registered people only, never the public page; module off hides them, counts stay in reports. For /frontend
