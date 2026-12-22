---
id: FR-49
type: frontend-requirements
module: dashboard
feature: exhibitors-booths
status: approved
scope: feature
screens: []
approvedBy: "khaled"
approvedAt: 2026-12-04
blockedBy: []
depends: []
affects: ["backend-delivery"]
related: ["S-123 Exhibitors & Booths Story", "F-24 Exhibitor", "F-23 Events During", "F-15 Companies", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-51 A lead is someone who connected or met", "D-52 Each stand team member gets their own Event Ring and pass", "FR-47 Tickets & Registration Frontend Requirements", "FR-51 Event Analytics & Reports Frontend Requirements", "FR-27 Payments & Orders Frontend Requirements", "Frontend Contract"]
pending: []
created: 2026-12-04
updated: 2026-12-04
tags: [frontend-requirements, frontend-requirements/approved, module/dashboard, layer/frontend]
---

# Exhibitors & Booths · Frontend Requirements

> ⚠ Affected by [[S-123 Exhibitors & Booths Story]] (2026-12-22): S2 an invitation can't be accepted at the exhibitor limit and the organizer is told in the Dashboard; S4 products at company level, reviewed per event; S5 + Add a lounge, Edit, Remove; S14 enquiries and S15 later. For /frontend

> ⚠ Affected by [[D-51 A lead is someone who connected or met]] (2026-12-22): A product enquiry is not a lead; enquiries come later; products at company level. For /frontend

> ⚠ Affected by [[D-75 Three team roles across all company events]] (2026-12-22): Lounges: the organizer's Owner and Staff add and change them. For /frontend

> ⚠ Affected by [[D-74 Exhibitors publish vouchers, staff scan them]] (2026-12-22): exhibitor vouchers (new feature): exhibitors publish, shown at once, organizer can hide, staff scan the visitor's code, one use per person by default, exhibitor pays, counts only

> ⚠ Affected by [[S-123 Exhibitors & Booths Story]] (2026-12-09): S7-S17 added (applications, booth packages, task list, staff passes, pavilions, zones, sectors, product browsing and enquiries, featured products and banners, profile completeness, downloadable floor plan); the story is back to draft. For /frontend

> Blocked by default until [[S-123 Exhibitors & Booths Story]] is `approved` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-49 Exhibitors & Booths]] · **Status:** Approved 2026-12-04 by khaled · **Story:** [[S-123 Exhibitors & Booths Story]] · **Backend Integration:** [[Exhibitors & Booths Backend Integration]]

Written by the **frontend** team, read by the backend: what the organizer's side of exhibitors needs (invitations, halls and booths, catalogue review, lounges, file requests), and whether each need is met today. The screens are Organizer · Exhibitors & booths and Exhibitor dialogs on the Organizer Workspace page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-organizer); they have no ids in [[Screen Index]], so each section links its artboard. The exhibitor's own side is [[F-24 Exhibitor]], what visitors see [[F-23 Events During]]; both read what is set here. Nothing here exists yet.

## Per screen

### [Organizer · Exhibitors & booths](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgExhibitors), Exhibitors tab (S1)

- Needs: the event's exhibitors: company (id, initial, name), booths assigned (names, or none), stand team count, booth payment (paid simulated or real, free, not paid yet), state (invited, setting up, declined, ready); the count tiles; the counts for the Catalogue ("to review") and File requests ("missing") tabs.
- Source today: not yet ([[S-123 Exhibitors & Booths Story|S-123]] S1).

### [Organizer · Exhibitor dialogs](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgExhibitorDialogs): Invite an exhibitor (S2)

- Needs: search Social Pin companies (name, website, owner's Pin name); invite one with a paid booth (price incl. tax) or a free booth, and the file requests to ask for.
- Source today: not yet (S2). Companies are [[F-15 Companies]]'s; the booth payment goes through the checkout of [[FR-27 Payments & Orders Frontend Requirements|FR-27]], simulated until Stripe ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]).

### Floor map and Edit halls and booths (S3)

- Needs: the event's halls (id, name, floor plan image or none, booth count) and their booths (id, name, size: single or double, the exhibitor assigned or free); add a hall; upload or replace a hall's floor plan; add a booth; assign a booth to an exhibitor that accepted, or free it.
- Source today: not yet (S3). The plan upload uses the file upload if the backend wants it so ([[F-04 Files Upload]]).

### Catalogue review (S4)

- Needs: the catalogue items waiting for review: id, exhibitor, kind (product, talk, offer), title and what it holds (photos, price, files); approve; send back with what to change.
- Source today: not yet (S4).

### Lounges (S5)

- Needs: the event's lounges: name, when, where, the levels that get in, how it is bought (not sold separately, or an upgrade price from a level).
- Source today: not yet (S5); who gets in follows the levels of [[FR-47 Tickets & Registration Frontend Requirements|FR-47]]. Read-only here: who may add or change a lounge is an open question on the story.

### File requests (S6)

- Needs: the event's file requests (id, name, kind, due date, how many sent); add one; the grid of exhibitors against requests with each uploaded file (name, link) or missing.
- Source today: not yet (S6); the exhibitor's upload in the app is [[F-24 Exhibitor]]'s.

## Endpoints required

| Need | Endpoint | Available | Story part / decision |
|---|---|---|---|
| The event's exhibitors with booths, team count, payment, state, tab counts | — | ❌ | [[S-123 Exhibitors & Booths Story\|S-123]] S1 |
| Search Social Pin companies for an invitation | — | ❌ | S2 |
| Invite a company (paid or free booth, file requests) | — | ❌ | S2 |
| Halls: list, add, upload or replace the floor plan | — | ❌ | S3 |
| Booths: list per hall, add, assign, free | — | ❌ | S3 |
| Catalogue items to review; approve; send back with a note | — | ❌ | S4 |
| Lounges with who gets in and how bought | — | ❌ | S5 |
| File requests: list, add; the exhibitors-by-requests grid | — | ❌ | S6 |

## Behaviour expectations

- Refetch / realtime: none; each tab on open and after a change; the tab counts refetch with the Exhibitors tab.
- Caching keys: `event:{id}:exhibitors`, `event:{id}:halls`, `hall:{id}:booths`, `event:{id}:catalogue:to-review`, `event:{id}:lounges`, `event:{id}:file-requests`, `companies:search:{q}`.
- Pagination / ordering: exhibitors by name; booths by name within a hall; catalogue items oldest first; short lists unpaged unless the backend says otherwise.
- A catalogue item just approved or sent back keeps its row with the result until the tab is left.
- Amounts: booth prices shown as the server returns them, marked simulated until Stripe.

## Error states the UI must handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract · S4–S8]], [[Frontend Contract]]); branch on status and endpoint until it is.

| Status | ErrorCode | Show |
|---|---|---|
| 401 | `E_AUTH_04` | Sign in again |
| 403 not on the event's team | to be defined by [[S-123 Exhibitors & Booths Story\|S-123]] S1 | Back to the workspace chooser |
| 409 company already invited or exhibiting | to be defined by S2 | Show its current state |
| 409 booth already assigned, or exhibitor has not accepted | to be defined by S3 | Refetch the floor map |
| 409 catalogue item already reviewed | to be defined by S4 | Refetch, show its result |
| 400 invalid floor plan file (type, size) | to be defined by S3 | The upload's error under it |
| network or 5xx | — | "This didn't load" · Try again |

## Blocked by

- No decision card. Open question on [[S-123 Exhibitors & Booths Story|S-123]]: who may add or change a lounge (the lounges row is read-only until it is answered).
- The paid booth waits on the checkout in [[FR-27 Payments & Orders Frontend Requirements|FR-27]].

## Sign-off

- Approved by: khaled · on: 2026-12-04
