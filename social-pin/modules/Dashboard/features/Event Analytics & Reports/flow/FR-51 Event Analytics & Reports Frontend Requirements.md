---
id: FR-51
type: frontend-requirements
module: dashboard
feature: event-analytics
status: approved
scope: feature
screens: []
approvedBy: "khaled"
approvedAt: 2026-12-28
blockedBy: []
depends: []
affects: ["backend-delivery"]
related: ["S-125 Event Analytics & Reports Story", "D-68 An event may have no end date", "D-43 An organizer sees only what the attendee gave at registration", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-45 Each attendee owns their own Event Ring", "D-51 A lead is someone who connected or met", "F-24 Exhibitor", "F-25 Post-Event", "F-26 Meetings", "FR-46 Event Setup & Publishing Frontend Requirements", "FR-48 Attendees Frontend Requirements", "FR-49 Exhibitors & Booths Frontend Requirements", "FR-50 Check-in Frontend Requirements", "FR-52 Event Settings & Templates Frontend Requirements", "Frontend Contract", "FR-26 Meetings Frontend Requirements", "FR-59 Meeting Settings Frontend Requirements", "S-133 Meeting Settings Story", "S-124 Check-in Story"]
pending: []
created: 2026-12-04
updated: 2026-12-28
tags: [frontend-requirements, frontend-requirements/approved, module/dashboard, layer/frontend]
---

# Event Analytics & Reports · Frontend Requirements

> Blocked by default until [[S-125 Event Analytics & Reports Story]] is `approved` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-51 Event Analytics & Reports]] · **Status:** Approved 2026-12-28 by khaled after the backend's review; 📨 ready 2026-12-27, brought to the approved S-125 of 2026-12-27 (held meetings without a meeting check-in, departures and inside-now with Exit scan) (earlier approved 2026-12-22 by Omar Fostok; S1–S4 first approved 2026-12-04 by khaled; S4's event with no end date, S5, S6 and S8 added) · **Story:** [[S-125 Event Analytics & Reports Story]] · **Backend Integration:** [[Event Analytics & Reports Backend Integration]]

Written by the **frontend** team, read by the backend: what the organizer's analytics, leads per exhibitor, the PDF and the final report need, and whether each need is met today. The screens are Organizer · Analytics & report, Report of an ended event and Event with no end date on the Organizer Workspace page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-organizer). They have no ids in [[Screen Index]], so each section links its artboard; S5, S6 and S8 have no screen drawn yet, so their sections follow the story. **Everything is a count**: no figure can be narrowed down to one person ([[D-43 An organizer sees only what the attendee gave at registration]], [[D-51 A lead is someone who connected or met]]). Nothing here exists yet.

**Since 2026-12-22** (the story approved by Omar Fostok): an event with **no end date** has live figures while it is open and its final report when the organizer closes it ([[D-68 An event may have no end date]]). The figures shown follow the event's **modules that are on** ([[FR-52 Event Settings & Templates Frontend Requirements]]). S7 activity counts and S9 compare events are **later**: this list asks nothing for them.

## Per screen

### [Organizer · Analytics & report](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgAnalytics) (S1, S2, S3)

- Needs: registered; checked in (today so far); sales total (marked simulated while the checkout is); connections made between attendees at the event; meetings booked; registrations by week (a series); registrations by level (stand teams included); leads per exhibitor (exhibitor, booth, badge scans, connections made, meetings booked); download the report as a PDF with the same figures.
- Source today: not yet ([[S-125 Event Analytics & Reports Story|S-125]] S1–S3).

### [Organizer · Report of an ended event](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgReport) (S4)

- Needs: the event (name, dates, venue, ended); registered, came, sales, connections made, meetings booked; arrivals at the door by hour (a series from the check-ins); by level (level with its price, registered, came, sales); leads per exhibitor as S2; the PDF. The report stays after the event ends or is taken down, unchanged.
- Source today: not yet (S4).

### [Organizer · Event with no end date](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgOpenEvent): live figures and the report on close (S4)

- Needs, while open: the same figures as S1, live, with **in the event now** (joined and not left) and **joined since opening** with how many have left; "as of {time}". The report is not final yet and says so. **Every figure can be read at any time while the event is open**, including the figures by module, the meeting counts and the attendance (S5, S6, S8): each returns the live count so far, never empty waiting for the end; only the final report waits for the close (answered on [[D-68 An event may have no end date]], 2026-12-22).
- Needs, once closed: the final report as above, made "from everything counted since {opening date}", with whether it is still being prepared or ready. The close itself is [[FR-46 Event Setup & Publishing Frontend Requirements|FR-46]]'s (S16).
- Source today: not yet (S4, [[D-68 An event may have no end date]]). Nothing counts who is still in an event.

### Only the figures of modules that are on (S5), no screen drawn

- Needs: with the figures, which modules each tile, chart and table belongs to, or only the figures of the modules that are on; sales with no tickets, leads with no exhibitors and check-ins with entry control None are left out. The PDF follows the same rule.
- Source today: not yet (S5); the modules are [[FR-52 Event Settings & Templates Frontend Requirements]]'s.

### Meeting counts (S6), no screen drawn

- Needs, **only while the event's Meetings module is on** ([[FR-59 Meeting Settings Frontend Requirements|FR-59]]): requested, confirmed, declined and held, with the acceptance rate, in total, per exhibitor and by hour.
- **Held is a confirmed meeting whose time passed without being cancelled** (decided by Omar Fostok 2026-12-27): there is no meeting check-in in the MVP, so the server counts held from the meeting's status and time alone; the client shows the number it gets. (In place of "checked in by a scan or by both people confirming".)
- Counts only: nothing names who met whom.
- Source today: not yet (S6); the meetings themselves are [[FR-26 Meetings Frontend Requirements|FR-26]]'s.

### Attendance report (S8), no screen drawn

- Needs: no-shows (registered and never checked in), arrivals by hour (as S4, during the event too). Attendance per session and online joins are not asked: they need session check-in and join tracking, which are later ([[S-124 Check-in Story|S-124]] S9, S12).
- **Departures and inside now, only when Exit scan is on, as counts** (decided by Omar Fostok 2026-12-27; [[FR-50 Check-in Frontend Requirements|FR-50]] S13): how many left, by hour like arrivals, and how many are inside now during the event; never who. With Exit scan off, neither shows, and the PDF leaves them out too (S5).
- Source today: not yet (S8).

## Endpoints required

| Need | Endpoint | Available | Story part / decision |
|---|---|---|---|
| The event's figures: registered, checked in, sales, connections, meetings, as counts | — | ❌ | [[S-125 Event Analytics & Reports Story\|S-125]] S1 |
| Registrations by week; by level | — | ❌ | S1 |
| Leads per exhibitor, as counts | — | ❌ | S2, [[D-51 A lead is someone who connected or met]] |
| The report as a PDF, generated by the server | — | ❌ | S3 |
| The ended event's final report, arrivals by hour, by level with came and sales | — | ❌ | S4 |
| An open event's live figures: in the event now, joined since opening, left | — | ❌ | S4, [[D-68 An event may have no end date\|D-68]] |
| The final report of a closed event, and whether it is ready | — | ❌ | S4, D-68 |
| Only the figures of the modules that are on (the PDF too) | — | ❌ | S5 |
| Meeting counts, only while Meetings is on: requested, confirmed, declined, held (confirmed and not cancelled once its time passed), acceptance rate; total, per exhibitor, by hour | — | ❌ | S6, [[S-133 Meeting Settings Story\|S-133]] S2 |
| No-shows; arrivals by hour during the event | — | ❌ | S8 |
| Departures by hour and inside now, only while Exit scan is on, counts only | — | ❌ | S8, [[S-124 Check-in Story\|S-124]] S13 |

## Behaviour expectations

- Refetch / realtime: no realtime; figures on open and on return to the tab, with "as of {time}" from the server. A final report never changes, so it can be cached for long; while a closed event's report is being prepared, refetch it on open until it is ready.
- Which tiles, charts and tables show follows what the server returns: the client never draws an empty panel for a module that is off.
- Caching keys: `event:{id}:analytics`, `event:{id}:leads`, `event:{id}:meetings:counts`, `event:{id}:attendance` (with departures and inside now when Exit scan is on), `event:{id}:live`, `event:{id}:report`, `event:{id}:modules` (shared with FR-52).
- Charts: the series come from the server with their buckets (week, hour) and time zone; the client draws them and never re-buckets.
- PDF: a server-made file the browser downloads; the client never assembles it.
- Amounts: sales as the server returns them, with "Simulated · no money moved" while the checkout is simulated ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]).
- Privacy: no filter, drill-down or export by person anywhere on these screens.

## Error states the UI must handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract · S4–S8]], [[Frontend Contract]]); branch on status and endpoint until it is.

| Status | ErrorCode | Show |
|---|---|---|
| 401 | `E_AUTH_04` | Sign in again |
| 403 not on the event's team (a door scanner included) | to be defined by [[S-125 Event Analytics & Reports Story\|S-125]] S1 | Back to the workspace chooser |
| no exhibitors | — (an empty list) | "No exhibitors took part in this event, so there are no leads to count." |
| PDF not ready or failed | to be defined by S3 | "The report couldn't be made" · Try again |
| final report still being prepared | to be defined by S4 | "Its final report is being prepared and stays here." |
| network or 5xx | — | "This didn't load" · Try again |

## Blocked by

- No decision card. The figures wait on the attendees ([[FR-48 Attendees Frontend Requirements|FR-48]]), the check-ins ([[FR-50 Check-in Frontend Requirements|FR-50]]), the exhibitors ([[FR-49 Exhibitors & Booths Frontend Requirements|FR-49]]), the meetings ([[FR-26 Meetings Frontend Requirements|FR-26]], the Meetings switch in [[FR-59 Meeting Settings Frontend Requirements|FR-59]]), the exit scans (FR-50 S13) and the app's connections at the event ([[F-24 Exhibitor]], [[F-25 Post-Event]]).
- The open event's figures wait on the app recording who joined and who left ([[FR-46 Event Setup & Publishing Frontend Requirements|FR-46]], S16).

## Sign-off

- Approved by: khaled · on: 2026-12-04 (S1–S4 as written then)
- 2026-12-22 · set 📨 ready again by the frontend: S4 for an event with no end date (D-68), S5 figures by module, S6 meeting counts, S8 attendance; waiting on the backend's review
- 2026-12-22 · still 📨 ready: S4 every figure readable at any time while an event with no end date is open, only the final report on close (D-68); the D-68 flag cleared
- 2026-12-22 · set 📨 ready again by the frontend, on Omar Fostok's word: the Dashboard's lists go to the backend, which approves them after reading; nothing in the list changed
- 2026-12-22 · approved by khaled after the backend's review against S-125 · `/backend`
- 2026-12-27 · set 📨 ready again by the frontend, to the approved S-125 of 2026-12-27 (decided by Omar Fostok): S6 held is a confirmed meeting whose time passed without being cancelled, no meeting check-in, shown only while Meetings is on; S8 departures by hour and inside now only while Exit scan is on, counts only; rows added; the S-125 flag cleared; waiting on the backend's review
- 2026-12-28 · approved by khaled after the backend's review against S-125 of 2026-12-27 · the meeting counts read 0 until meetings themselves are built ([[FR-26 Meetings Frontend Requirements|FR-26]], still waiting for the backend's review) · `/backend`
