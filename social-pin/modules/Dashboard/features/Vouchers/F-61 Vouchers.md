---
id: F-61
type: feature
module: dashboard
feature: vouchers
release: mvp
screens: []
owner: "Omar Fostok"
depends: ["F-49 Exhibitors & Booths", "F-60 Exhibitor Workspace", "F-23 Events During"]
affects: ["F-24 Exhibitor", "F-51 Event Analytics & Reports"]
related: ["D-74 Exhibitors publish vouchers, staff scan them", "F-52 Event Settings & Templates"]
created: 2026-12-22
updated: 2026-12-22
tags: [feature, module/dashboard, release/mvp]
---

# Vouchers

**Backend:** in progress · **Priority:** — · **Release:** MVP · **Deadline:** — · **Module:** [[M-10 Dashboard Module|Dashboard]] (Organizer Workspace, exhibiting)

**Layers:** [[S-132 Vouchers Story|Story]] · [[FR-58 Vouchers Frontend Requirements|Frontend Requirements]] · [[BD-57 Vouchers Backend Delivery|Backend Delivery]] · [[Vouchers Backend Integration|Backend Integration]] · [[Vouchers Frontend Delivery|Frontend Delivery]] · [[Vouchers QA Backend|QA Backend]] · [[Vouchers QA Frontend|QA Frontend]]

An exhibitor offers visitors something at their stand, a discount or a gift, as a **voucher** ([[D-74 Exhibitors publish vouchers, staff scan them]]). The exhibitor **publishes** it from their workspace ([[F-60 Exhibitor Workspace]]) and it **shows to visitors at once** with the exhibitor in the app ([[F-24 Exhibitor]]); the **organizer can hide** any voucher ([[F-49 Exhibitors & Booths]]). A visitor redeems it at the stand: the **exhibitor's staff scan the visitor's code** ([[F-23 Events During]]), and by default each person can use a voucher **once**. The **exhibitor pays** for what it gives; Social Pin handles no money for it. Afterwards the exhibitor sees **how many** redeemed it, never who. Nothing of this exists yet.

## Design reference

The [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6): Booth and vouchers and On the day in the exhibitor's workspace, Organizer · Vouchers; the story is [[S-132 Vouchers Story]] (2026-12-22). The visitor's view in the app is still to be designed.

## Product rules

- An exhibitor's voucher shows to visitors as soon as it is published; there is no approval step.
- The organizer can hide any voucher at their event; a hidden voucher cannot be redeemed.
- Redeeming is a scan of the visitor's code by the exhibitor's stand staff; a visitor cannot redeem on their own.
- The exhibitor sets the uses per person, once by default, and may set a total limit for the voucher.
- The exhibitor pays for what the voucher gives; no payment passes through Social Pin.
- The exhibitor sees counts only; a redemption never gives the exhibitor the visitor's name, contact or profile.
- It is a module of the event ([[F-52 Event Settings & Templates]]) and needs exhibitors.

## Decisions

- [[ND-74 Exhibitor vouchers]] → [[D-74 Exhibitors publish vouchers, staff scan them]] (decided 2026-12-22): exhibitors publish, shown at once, organizer can hide, staff scan the visitor's code, one use per person by default, exhibitor pays, counts only.
- Answered on D-74 (2026-12-22): the exhibitor sets the uses per person (once by default) and may set a total limit; vouchers belong to the Dashboard module, this feature.

## Related

- [[F-60 Exhibitor Workspace]] — where the exhibitor publishes vouchers and reads their counts.
- [[F-49 Exhibitors & Booths]] — the organizer's side: hiding a voucher.
- [[F-24 Exhibitor]] — the app's exhibitor page, where visitors see vouchers.
- [[F-23 Events During]] — the visitor's code that stand staff scan.
- [[F-51 Event Analytics & Reports]] — redemption counts.

Project context: [[Ring Access Model]] · [[Architecture]] · [[API Conventions]] · [[Spec Map]]

## Log

- 2026-12-22 · created on Omar Fostok's word, release MVP, from [[D-74 Exhibitors publish vouchers, staff scan them]]
