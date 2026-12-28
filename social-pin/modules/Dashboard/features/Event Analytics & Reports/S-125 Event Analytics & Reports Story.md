---
id: S-125
type: story
module: dashboard
feature: event-analytics
status: approved
scope: feature
screens: []
approvedBy: "Omar Fostok"
approvedAt: 2026-12-27
owner: "Omar Fostok"
depends: []
affects: []
related: ["D-68 An event may have no end date", "D-67 One standard event, templates later", "D-51 A lead is someone who connected or met", "D-43 An organizer sees only what the attendee gave at registration", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-45 Each attendee owns their own Event Ring", "S-123 Exhibitors & Booths Story", "S-120 Event Setup & Publishing Story", "F-24 Exhibitor", "S-122 Attendees Story", "S-124 Check-in Story", "F-25 Post-Event", "F-26 Meetings", "S-133 Meeting Settings Story", "F-58 Meeting Settings", "S-64 Meetings Story"]
pending: []
created: 2026-12-04
updated: 2026-12-27
tags: [story, story/approved, module/dashboard, layer/business]
---

# Event Analytics & Reports · User Story

**Feature:** [[F-51 Event Analytics & Reports]] · **Status:** Approved 2026-12-27 by Omar Fostok (S6 held meetings without a meeting check-in, S8 departures and inside-now with Exit scan; earlier approved 2026-12-22 by Omar Fostok; S1–S4 first approved 2026-12-04 by khaled; S4's event with no end date, S5, S6 and S8 added; S7 and S9 later) · **Frontend Requirements:** [[FR-51 Event Analytics & Reports Frontend Requirements]] · **Backend Integration:** [[Event Analytics & Reports Backend Integration]] · **Verified by:** [[Event Analytics & Reports QA Backend]], [[Event Analytics & Reports QA Frontend]]

How an event went, for its organizer: registrations, attendance, sales, the activity at the event, the leads each exhibitor collected, and the final report once it has ended. Everything here is a count; the organizer never sees what one person did, or who connected with whom ([[D-43 An organizer sees only what the attendee gave at registration]], [[D-51 A lead is someone who connected or met]]). The screens are Organizer · Analytics & report and Report of an ended event on the Organizer Workspace page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-organizer) (sample data throughout). No backend route exists for any of it yet.

## Persona

The **owner** or a **staff** member of an organizer's events team: during the event, checking how the day is going (TechSummit '26, day 1); after it, taking the report to their partners and sponsors (TechSummit Workshop Day, ended 14 Nov).

## Stories

### S1 · Analytics during an event ([Organizer · Analytics & report](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgAnalytics))

**As an** organizer **I want** my event's figures on one page **so that** I can see how it is going without seeing anyone's activity.

Acceptance criteria:
- [ ] "Analytics and report" · "Everything here is a count. You never see what one person did, or who connected with whom." · **Download the report (PDF)** (S3).
- [ ] Tiles: **Registered**; **Checked in** ("Day 1 so far", [[S-124 Check-in Story|Check-in]]); sales ("Simulated · no money moved" while the checkout is simulated, [[D-44 Paid tickets use a simulated checkout until Stripe is connected]]); **Connections made at the event** ("Between attendees, in total"); **Meetings booked** ("With exhibitors and attendees").
- [ ] **Registrations by week**, as a chart.
- [ ] **By level**: registrations per ticket level, exhibitor stand teams included.
- [ ] No figure can be narrowed down to one person: no filter, drill-down or export by person.
- [ ] Not available yet: no route returns an event's figures.

### S2 · Leads per exhibitor ([Organizer · Analytics & report](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgAnalytics))

**As an** organizer **I want** to know how many people each booth met **so that** I can show exhibitors what the event gave them.

Acceptance criteria:
- [ ] **Leads per exhibitor** · "How many people each booth met, as counts. Who they were stays between the exhibitor and those people."
- [ ] The table: Exhibitor, Booth, **Badge scans**, **Connections made**, **Meetings booked**, one row per exhibitor ([[S-123 Exhibitors & Booths Story|Exhibitors & Booths · S1]]).
- [ ] A lead is only someone who connected or met; scans are a count, never names ([[D-51 A lead is someone who connected or met]]).
- [ ] The exhibitor's own booth analytics stay in the app ([[F-24 Exhibitor]]).
- [ ] With no exhibitors: "No exhibitors took part in this event, so there are no leads to count."
- [ ] Not available yet.

### S3 · The report (PDF) ([Organizer · Analytics & report](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgAnalytics))

**As an** organizer **I want** the figures as a PDF **so that** I can send them to partners who have no Dashboard.

Acceptance criteria:
- [ ] **Download the report (PDF)** on Analytics and on an ended event's report holds the same figures as the screen, and only counts.
- [ ] After the event: "When {event} ends, attendees get their summary in the app and their own Event Rings end. Your report fills in attendance and the final counts, and stays here." ([[D-45 Each attendee owns their own Event Ring]], [[F-25 Post-Event]].)
- [ ] Not available yet.

### S4 · The report of an ended event ([Organizer · Report of an ended event](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgReport))

**As an** organizer **I want** a final report that stays once the event is over **so that** I keep its record after the app has moved on.

Acceptance criteria:
- [ ] "← All events", the event's name, **Ended**, "{date} · {venue} · the final report. Everything here is a count." · **Download the report (PDF)**.
- [ ] The notice: "This event is over. Its setup, tickets and attendee list can be read but no longer changed. Attendees got their summary in the app on {date}, and their own Event Rings ended with the event. This report stays here." ([[S-120 Event Setup & Publishing Story|Event Setup & Publishing · S8]].)
- [ ] Tiles: Registered, came, sales ("Simulated · no money moved"), **Connections made** ("Between attendees, in total"), **Meetings booked** ("At the event, in total").
- [ ] **Arrivals at the door, by hour**, as a chart, from the check-ins.
- [ ] **By level**: Level (with its price, "Workshop pass · $40", "Community pass · free"), Registered, Came, Sales.
- [ ] **Leads per exhibitor** as S2.
- [ ] The report stays after the event ends, after it is taken down by staff, and is never edited.
- [ ] **An event with no end date** ([[D-68 An event may have no end date]], [Organizer · Event with no end date](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgOpenEvent)): while it is open its figures are live ("Live for as long as it is open. The final report is prepared when you close it."), with **In the event now** ("Joined and not left") and **Joined since opening** ("{n} have left"); the final report is prepared when the organizer closes it, "from everything counted since {opening date}" ([[S-120 Event Setup & Publishing Story|Event Setup & Publishing · S16]]), and then reads as above.
- [ ] While an event with no end date is open, **its analytics can be read at any time**: every figure on this screen shows the live count so far, never a blank waiting for the end; only the **final report** waits until the organizer closes it (answered on [[D-68 An event may have no end date]], 2026-12-22).
- [ ] Not available yet.

S5 to S9 come from the [Dynamic Event Model](https://claude.ai/artifact/JfTt7pma6voGDGBNiLt8yU#modules) research (2026-12-07): an event switches modules on and off, so its figures follow the modules it uses, and new modules bring new counts. Everything stays a count ([[D-43 An organizer sees only what the attendee gave at registration]]). No screens are designed for them yet.

### S5 · Only the figures of modules that are on

**As an** organizer of a small event **I want** analytics to show only what my event uses **so that** a free meetup has no empty sales or leads panels.

Acceptance criteria:
- [ ] Each tile, chart and table belongs to a module; one whose module is switched off on the event is not shown (sales with no tickets, leads with no exhibitors, check-ins with entry control None).
- [ ] The PDF (S3) follows the same rule.
- [ ] Which modules are on is the event's setting, held by [[F-52 Event Settings & Templates]].
- [ ] Not available yet.

### S6 · Meeting counts

**As an** organizer **I want** to see how meetings went **so that** I can tell exhibitors and sponsors what the event gave them.

Acceptance criteria:
- [ ] Shown only while the event's Meetings module is on ([[S-133 Meeting Settings Story|Meeting Settings · S1]], S5).
- [ ] Requested, confirmed, declined and held, with the acceptance rate, in total, per exhibitor and by hour.
- [ ] **A held meeting is a confirmed meeting whose time passed without being cancelled**; there is no meeting check-in in the MVP (decided by Omar Fostok, 2026-12-27), in place of "checked in by a scan or by both people confirming".
- [ ] Counts only: the organizer never sees who met whom.
- [ ] Not available yet; the meetings themselves are [[F-26 Meetings]]'s.

### S7 · Activity counts · later

> **Later**, not the MVP (Omar Fostok, 2026-12-22). The criteria are kept for when it comes.

**As an** organizer **I want** booked, attended, no-shows and waitlist for each activity **so that** I know which activities to run again.

Acceptance criteria:
- [ ] Per activity and per host: seats or slots offered, booked, attended, no-shows, waitlist.
- [ ] Counts only.
- [ ] Not available yet; activities are the owner's Activities feature, not created yet.

### S8 · Attendance report

**As an** organizer **I want** no-shows, arrivals by hour and attendance per session **so that** I plan capacity and staffing for the next edition.

Acceptance criteria:
- [ ] No-shows (registered and never checked in), arrivals by hour (as S4, during the event too), and attendance per session when session check-in is on ([[S-124 Check-in Story|Check-in · S9]]).
- [ ] For online and hybrid events, online joins beside venue check-ins ([[S-124 Check-in Story|Check-in · S12]]).
- [ ] **Departures and inside-now show only when Exit scan is on, and only as counts** (decided by Omar Fostok, 2026-12-27; [[S-124 Check-in Story|Check-in · S13]]): how many left and how many are inside now, never who.
- [ ] Counts only.
- [ ] Not available yet.

### S9 · Compare events · later

> **Later**, not the MVP (Omar Fostok, 2026-12-22; recurring series come later, [[D-67 One standard event, templates later]]). The criteria are kept for when it comes.

**As an** organizer who runs an event every year or every month **I want** to put two events, or two dates of a series, side by side **so that** I see what changed.

Acceptance criteria:
- [ ] Pick two events of the company, or two dates of a recurring series; the same tiles and tables shown in two columns, with the difference.
- [ ] Only figures both events have (S5).
- [ ] Not available yet.

## States and motion the design asks for

- State: an event with no exhibitors shows the leads line of S2 instead of the table.
- State: loading and couldn't-load as on every Organizer Workspace screen.
- Motion: none asked for.

## Rules the backend already enforces

None yet: no backend work exists for this feature. The rules it must enforce: activity is counts only, never per person; leads are counted per exhibitor and are only those who connected or met ([[F-51 Event Analytics & Reports]], [[D-51 A lead is someone who connected or met]]).

## Open questions

- None raised from the design.

## Log

- 2026-12-04 · written from Organizer · Analytics & report and Report of an ended event of the Social Pin Dashboard design · `/pm`
- 2026-12-04 · the cards it builds on moved from `depends` to `related`, so the story is not held until they are done and can be approved now · `/pm`
- 2026-12-09 · S5 to S9 added from the Dynamic Event Model research: figures by module, meeting counts, activity counts, attendance report, compare events; new scope, so the story is back to draft for approval on khaled's word · `/pm`
- 2026-12-09 · flagged [[FR-51 Event Analytics & Reports Frontend Requirements]]: S5-S9 added (figures by module, meeting counts, activity counts, attendance report, compare events); the story is back to draft. For /frontend
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-51-event-analytics/S-125-dec-22-decisions` · updated to the 22 Dec decisions on Omar Fostok's word: S4 gains the event with no end date, live figures while open and the final report on close (D-68, from Organizer · Event with no end date); S7 and S9 marked later; S5 points to F-52; the D-55 and D-68 flags handled and cleared · `/pm`
- 2026-12-22 · flagged [[FR-51 Event Analytics & Reports Frontend Requirements]]: 22 Dec decisions: S4 adds the event with no end date (live figures, final report on close); S7 and S9 later. For /frontend
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-51-event-analytics/S-125-dec-22-answers` · the status line reads approved (approved 2026-12-22 by Omar Fostok) · `/pm`
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-51-event-analytics/S-125-open-answers` · S4: while an event with no end date is open its analytics can be read at any time, live; only the final report waits for the close, from D-68's answer; the D-68 flag cleared. The story stays approved: the change records the owner's decision · `/pm`
- 2026-12-27 · `tickets/pm/M-06-meetings/F-26-meetings/S-64-mvp` · decided by Omar Fostok, 2026-12-27: S6 a held meeting is a confirmed meeting whose time passed without being cancelled (no meeting check-in in the MVP), shown only while Meetings is on; S8 departures and inside-now only when Exit scan is on, counts only. Approved by Omar Fostok on his word · `/pm`
- 2026-12-27 · flagged [[FR-51 Event Analytics & Reports Frontend Requirements]]: decided by Omar Fostok 2026-12-27: S6 a held meeting is a confirmed meeting whose time passed without being cancelled (no meeting check-in), shown only while Meetings is on; S8 departures and inside-now only when Exit scan is on, counts only
