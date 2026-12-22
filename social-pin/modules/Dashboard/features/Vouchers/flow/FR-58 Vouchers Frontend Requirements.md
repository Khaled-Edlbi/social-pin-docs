---
id: FR-58
type: frontend-requirements
module: dashboard
feature: vouchers
status: approved
scope: feature
screens: []
approvedBy: "khaled"
approvedAt: 2026-12-22
blockedBy: []
depends: []
affects: ["backend-delivery"]
related: ["S-132 Vouchers Story", "D-74 Exhibitors publish vouchers, staff scan them", "D-75 Three team roles across all company events", "FR-57 Exhibitor Workspace Frontend Requirements", "FR-49 Exhibitors & Booths Frontend Requirements", "FR-51 Event Analytics & Reports Frontend Requirements", "FR-52 Event Settings & Templates Frontend Requirements", "FR-24 Exhibitor Frontend Requirements", "FR-23 Events During Frontend Requirements", "Frontend Contract"]
pending: []
created: 2026-12-22
updated: 2026-12-22
tags: [frontend-requirements, frontend-requirements/approved, module/dashboard, layer/frontend]
---

# Vouchers · Frontend Requirements

> Blocked by default until [[S-132 Vouchers Story]] is `approved` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-61 Vouchers]] · **Status:** Approved 2026-12-22 by khaled, brought to the approved S-132 and D-74 (ends by the event, no Edit, registered people only, the module off; approved 2026-12-22 by Omar Fostok) · **Story:** [[S-132 Vouchers Story]] · **Backend Integration:** [[Vouchers Backend Integration]]

Written by the **frontend** team, read by the backend: what exhibitor vouchers need (publish, the exhibitor's list, using one at the stand, the organizer's hide, visitors finding and saving one) and whether each need is met today. The screens are Booth and vouchers and On the day in the exhibitor's workspace, and Organizer · Vouchers, in the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6); they have no ids in [[Screen Index]]. The rules are [[D-74 Exhibitors publish vouchers, staff scan them]]: **live at once**, no approval; the **organizer can hide** one; used **only by the stand team's scan** of the visitor's code; **uses per person** set by the exhibitor (**once** by default) and an optional **total**; the exhibitor pays, **no payment** in Social Pin; **counts only**, never who saved or used. Vouchers are a module of the event ([[FR-52 Event Settings & Templates Frontend Requirements|FR-52]] S4). Nothing here exists yet.

## Per screen

### [Booth and vouchers](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-ExhBooth): publish (S1)

- Needs: create a voucher for one event: offer (required), terms, ends (a date **no later than the event's last day**; a later one is refused: "A voucher ends no later than {event}."), total limit (a whole number, or none), uses per person (once, up to {n} times, as often as they like; once by default). Live at once; the answer is the voucher. **A live voucher can't be edited**: to change it, the owner ends it (S2) and publishes a new one; there is no edit route.
- Owner of the exhibiting company only ([[D-75 Three team roles across all company events]]); only when the event's Vouchers module is on and the company exhibits there.
- Source today: not yet ([[S-132 Vouchers Story|S-132]] S1).

### Booth and vouchers: the exhibitor's vouchers (S2)

- Needs: the company's vouchers at the event: offer, ends, uses per person, saved count, used count, state (live, hidden by the organizer, ended, used up). **End now** (owner); a used voucher is never deleted. No Edit (S1).
- Source today: not yet (S2).

### [On the day](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-ExhDay): use a voucher (S3)

- Needs: scan the visitor's code (the event-mode code, [[FR-23 Events During Frontend Requirements|FR-23]]) against one of the company's live vouchers; when more than one is live, the client asks which and sends its id. The answer: used, with the voucher's used count; or refused with the reason (already used as often as allowed, hidden, ended, used up, not a visitor of this event).
- **The answer carries no name, Pin name or profile of the visitor** (D-74); the client shows the offer and the count only.
- Any member of the company's team may scan (Owner, Staff, Door scanner). The web scans with a webcam or a hand scanner; the app does the same ([[FR-24 Exhibitor Frontend Requirements|FR-24]]).
- The **Vouchers used** tile: used and saved, for the company at the event.
- Source today: not yet (S3).

### [Organizer · Vouchers](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgOffers): hide a voucher (S4)

- Needs: whether the Vouchers module is on (the sidebar entry under Partners shows only then). Every voucher at the event: offer, uses per person, exhibitor name and booth code, ends, saved, used, hidden or showing; hide and show (owner and staff of the events team).
- The tiles: vouchers showing and how many hidden, used of saved, exhibitors with a voucher of all exhibitors. **Visits to exhibitors** is the stand scans of [[FR-57 Exhibitor Workspace Frontend Requirements|FR-57]] S11 counted for the event ([[FR-51 Event Analytics & Reports Frontend Requirements|FR-51]]).
- A hidden voucher leaves the app at once and cannot be used; the exhibitor sees it as hidden (S2).
- **Switching the Vouchers module off** ([[FR-52 Event Settings & Templates Frontend Requirements|FR-52]] S5) hides every voucher from the app and the stands at once; their saved and used counts stay in the reports ([[FR-51 Event Analytics & Reports Frontend Requirements|FR-51]]).
- Source today: not yet (S4).

### Visitors find and save a voucher (S5), the routes the app shares

- Needs: an exhibitor's live vouchers on its page and in the exhibitors list (offer, terms, ends, uses per person); save and unsave one in the visitor's event. **Only people registered for the event** see vouchers, in the app; never on the public event page or its web version ([[D-74 Exhibitors publish vouchers, staff scan them]], [[FR-53 Event Page & Sharing Frontend Requirements|FR-53]]). The app's screens are the app's requirements ([[FR-24 Exhibitor Frontend Requirements|FR-24]], [[FR-23 Events During Frontend Requirements|FR-23]]); this list names the data they share.
- A visitor cannot mark a voucher used.
- Source today: not yet (S5).

## Endpoints required

| Need | Endpoint | Available | Story part / decision |
|---|---|---|---|
| Publish a voucher (offer, terms, ends no later than the event, total, uses per person); no edit once live | — | ❌ | [[S-132 Vouchers Story\|S-132]] S1, [[D-74 Exhibitors publish vouchers, staff scan them\|D-74]] |
| The company's vouchers at an event with saved and used counts and state | — | ❌ | S2 |
| End a voucher now | — | ❌ | S2 |
| Use a voucher: scan the visitor's code; used or refused with the reason; no identity in the answer | — | ❌ | S3, D-74 |
| Vouchers used and saved for the company (the tile) | — | ❌ | S3 |
| Every voucher at the event with counts; the tiles (organizer) | — | ❌ | S4 |
| Hide and show a voucher (organizer) | — | ❌ | S4 |
| An exhibitor's live vouchers for people registered for the event only; save and unsave | — | ❌ | S5, D-74 |
| The module off: vouchers hidden, their counts kept for the reports | — | ❌ | S4, [[FR-52 Event Settings & Templates Frontend Requirements\|FR-52]] S5 |

## Behaviour expectations

- Counts only: no route returns who saved or used a voucher, to the exhibitor, the organizer or the stand team.
- Refetch / realtime: none. The lists on open and after each change; the used count after each scan; the exhibitor's list on focus (the organizer may hide a voucher at any time).
- Scan: one request in flight; the result stays until the next scan; a refused scan counts nothing.
- Role-aware UI: publish and end for the exhibitor's Owner; scan for every team role; hide and show for the organizer's owner and staff. The server refuses on its own.
- Dates: ends shown in the event's time zone.
- Caching keys: `business:{id}:events:{eventId}:vouchers`, `business:{id}:events:{eventId}:vouchers:counts`, `event:{id}:vouchers`, `event:{id}:vouchers:counts`, `event:{id}:exhibitors:{exhibitorId}:vouchers`.
- Ordering: live first, then by end date; unpaged (an event has few).

## Error states the UI must handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract · S4–S8]], [[Frontend Contract]]); branch on status and endpoint until it is.

| Status | ErrorCode | Show |
|---|---|---|
| 401 | `E_AUTH_04` | Sign in again |
| 403 not the company's owner (publish, end) or not in the team (scan) | to be defined by [[S-132 Vouchers Story\|S-132]] S1, S3 | Hide the action; on a refusal, "Your role can't do this." |
| 403 not the organizer's owner or staff (hide, show) | to be defined by S4 | Hide the action |
| 404 the Vouchers module is off | to be defined by S1, S4 | Back to the event's setup |
| 400 an empty offer, an end after the event's last day, a total below the uses already made | to be defined by S1 | The field's error under it |
| 403 not registered for the event (see or save a voucher) | to be defined by S5 | No vouchers shown |
| 409 already used as often as allowed | to be defined by S3 | "Already used." |
| 409 voucher hidden, ended or used up | to be defined by S3 | "This voucher can't be used: {reason}." |
| 404 a code that is not a visitor of this event | to be defined by S3 | "This code isn't for {event}." |
| network or 5xx | — | "This didn't load" · Try again; nothing is counted on a failed call |

## Blocked by

- No decision card and no open question: the end date, no edit, registered people only and the module off are answered on [[D-74 Exhibitors publish vouchers, staff scan them]].

## Sign-off

- Approved by: — · on: —
- 2026-12-22 · written and set 📨 ready by the frontend from the approved [[S-132 Vouchers Story|S-132]] (S1–S5), to D-74; waiting on the backend's review
- 2026-12-22 · set 📨 ready again by the frontend, to the approved S-132 and D-74: S1 ends no later than the event, no edit once live; S2 no Edit; S4 the module off hides vouchers, counts stay; S5 registered people only, never the public page; the open questions answered; the S-132 and D-74 flags cleared; waiting on the backend's review
- 2026-12-22 · approved by khaled after the backend's review against S-132 · `/backend`
