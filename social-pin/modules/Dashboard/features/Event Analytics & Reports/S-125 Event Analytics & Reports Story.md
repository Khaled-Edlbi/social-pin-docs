---
id: S-125
type: story
module: dashboard
feature: event-analytics
status: approved
scope: feature
screens: []
approvedBy: "khaled"
approvedAt: 2026-12-04
owner: "khaled"
depends: []
affects: []
related: ["D-51 A lead is someone who connected or met", "D-43 An organizer sees only what the attendee gave at registration", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-45 Each attendee owns their own Event Ring", "S-123 Exhibitors & Booths Story", "S-120 Event Setup & Publishing Story", "F-24 Exhibitor", "S-122 Attendees Story", "S-124 Check-in Story", "F-25 Post-Event"]
pending: []
created: 2026-12-04
updated: 2026-12-04
tags: [story, story/approved, module/dashboard, layer/business]
---

# Event Analytics & Reports · User Story

**Feature:** [[F-51 Event Analytics & Reports]] · **Status:** Approved 2026-12-04 by khaled · **Frontend Requirements:** [[FR-51 Event Analytics & Reports Frontend Requirements]] · **Backend Integration:** [[Event Analytics & Reports Backend Integration]] · **Verified by:** [[Event Analytics & Reports QA Backend]], [[Event Analytics & Reports QA Frontend]]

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
