---
id: S-130
type: story
module: dashboard
feature: sub-events
status: approved
scope: feature
screens: []
approvedBy: "Omar Fostok"
approvedAt: 2026-12-22
owner: "Omar Fostok"
depends: []
affects: ["F-52 Event Settings & Templates", "F-53 Event Page & Sharing", "F-48 Attendees", "F-22 Events Before"]
related: ["D-79 Sub-events in the first release", "D-55 One level of events only", "D-45 Each attendee owns their own Event Ring", "D-70 Speakers without a Pin get a private invitation", "S-120 Event Setup & Publishing Story", "S-126 Event Settings & Templates Story", "S-127 Event Page & Sharing Story", "S-122 Attendees Story"]
pending: []
created: 2026-12-22
updated: 2026-12-22
tags: [story, story/approved, module/dashboard, layer/business]
---

# Sub-events · User Story

> ⚠ Affected by [[D-79 Sub-events in the first release]] (2026-12-22): No waiting list: a full sub-event shows Full; no own check-in, the Attended column is dropped; for an open-ended event, any day it is open. For /pm

**Feature:** [[F-63 Sub-events]] · **Status:** Approved 2026-12-22 by Omar Fostok (written 2026-12-22 from the Dashboard design) · **Frontend Requirements:** [[FR-56 Sub-events Frontend Requirements]] · **Backend Integration:** [[Sub-events Backend Integration]] · **Verified by:** [[Sub-events QA Backend]], [[Sub-events QA Frontend]]

A **sub-event** is a smaller event inside an event: a **panel**, a **show** or a **forum**, with its own name, time, place and speakers ([[D-79 Sub-events in the first release]]). It can have **its own sign-up with a capacity**, for a part people must reserve. It stays part of the one event: **the ticket, the check-in and the Event Ring are the main event's**, and a sub-event never has its own Ring, ticket or payment ([[D-55 One level of events only]]). It is a module the organizer switches on ([[S-126 Event Settings & Templates Story|Event Settings & Templates · S4]]). The screen is Organizer · Sub-events on the Organizer Workspace page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgSubEvents) (sample data: TechSummit '26, Founders Forum, Women in Tech panel, Startup pitch night, Student day). No backend route exists for any of it yet.

**In the MVP:** S1 to S5.

## Persona

The **owner** or a **staff** member of an organizer's events team, filling in the programme before the event and watching sign-ups ([[D-75 Three team roles across all company events]]). On the app's side, an **attendee** registered for the event who reserves a place in a sub-event ([[F-22 Events Before]]).

## Stories

### S1 · The event's sub-events ([Organizer · Sub-events](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgSubEvents))

**As an** organizer **I want** all the sub-events of my event in one place **so that** I see what runs, when, and how full each is.

Acceptance criteria:
- [ ] "Sub-events" in the sidebar under The programme, when the module is on · "Smaller events inside {event}: a panel, a show or a forum, each with its own name, time, place and speakers."
- [ ] Tiles: **Sub-events** ("{n} today, {n} tomorrow"), **Sign-ups** ("Across {n} with own sign-up"), **Attended** ("—" · "None has started yet" before any starts), **Speakers** ("Across all sub-events").
- [ ] **All sub-events** · "Sign-ups and attendance for each. Pick one to edit it." One row each: name, "{kind} · {when} · {place}", **Sign-ups** ("{n} of {capacity}", or "Open to all" without its own sign-up), **Attended**.
- [ ] "A sub-event is on the event page and in the app under {event}. Its tickets and check-in are the event's own."
- [ ] Not available yet: no route lists an event's sub-events.

### S2 · Add or edit a sub-event ([Organizer · Sub-events](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgSubEvents))

**As an** organizer **I want** to give each sub-event its name, time, place and speakers **so that** people know what it is and where to go.

Acceptance criteria:
- [ ] **+ Add a sub-event**, and selecting a row, open the editor: **Name**, **Description**, **Kind** (panel, show or forum), **Time** (a day of the event, from and to), **Place**.
- [ ] Its time falls within the event's dates.
- [ ] **Speakers** come from the event's speakers ("+ Add from Speakers", [[S-120 Event Setup & Publishing Story|Event Setup & Publishing · S5]]): "A speaker's profile in the app lists every talk and sub-event they are part of."
- [ ] **Save**; **Remove** asks first when people have signed up, and tells them it was cancelled.
- [ ] Not available yet.

### S3 · Its own sign-up ([Organizer · Sub-events](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgSubEvents))

**As an** organizer **I want** people to reserve a place in a sub-event with a limited room **so that** it never holds more people than its place.

Acceptance criteria:
- [ ] **Own sign-up**, an option: "Let people reserve a place in this sub-event, with its own capacity." With it on: **Capacity**.
- [ ] Only people registered for the main event can sign up; the sign-up is free and covered by their ticket: a sub-event never sells a ticket or takes a payment ([[D-79 Sub-events in the first release]]).
- [ ] When it is full, no more sign-ups are taken and the app shows it as full.
- [ ] The design also draws **When full** · "Waiting list"; whether a full sub-event has a waiting list is open ([[D-79 Sub-events in the first release]], still open).
- [ ] Without its own sign-up, a sub-event is "Open to all" registered for the event.
- [ ] Not available yet.

### S4 · What stays the main event's

**As an** organizer **I want** a sub-event to use the event's ticket, check-in and Ring **so that** people get in once and meet everyone in one place.

Acceptance criteria:
- [ ] A sub-event has **no ticket, no payment and no Event Ring** of its own ([[D-55 One level of events only]], [[D-45 Each attendee owns their own Event Ring]]).
- [ ] People get in through the main event's check-in ([[S-124 Check-in Story|Check-in]]). Whether a sub-event also checks people in at its own door (the **Attended** column) is open ([[D-79 Sub-events in the first release]], still open); until it is decided, Attended shows "—".
- [ ] Who signed up for a sub-event is seen by the organizer among the event's attendees ([[S-122 Attendees Story|Attendees]]), with only what they gave at registration.
- [ ] Not available yet.

### S5 · On the event page and in the app

**As an** attendee **I want** to see an event's sub-events with its programme and reserve a place **so that** I plan my day.

Acceptance criteria:
- [ ] The event page lists the sub-events with the agenda: name, kind, time, place and speakers ([[S-127 Event Page & Sharing Story|Event Page & Sharing]]).
- [ ] In the app, a registered attendee reserves a place in a sub-event with its own sign-up, and cancels it ([[F-22 Events Before]]).
- [ ] Not available yet.

## States and motion the design asks for

- State: a sub-event selected and open in the editor (S2); own sign-up on with its capacity, and off (S3).
- State: before any sub-event has started, Attended shows "—" (S1).
- State: no sub-events yet, with **+ Add a sub-event**; loading and couldn't-load as on every Organizer Workspace screen.
- Motion: none asked for.

## Rules the backend already enforces

None yet: no backend work exists for this feature. The rules it must enforce are on [[F-63 Sub-events]] and [[D-79 Sub-events in the first release]]: inside one event; no ticket, payment or Ring of its own; sign-up only for people registered for the event, within its capacity.

## Open questions

- Whether a full sub-event has a waiting list (the design draws "When full · Waiting list"; open on D-79).
- Whether a sub-event checks people in at its own door, which the Attended column needs (open on D-79).
- Whether the sub-events of an event with no end date can fall on any day it is open.

## Log

- 2026-12-22 · `tickets/pm/M-10-dashboard/F-63-sub-events/S-130-written` · written on Omar Fostok's word from Organizer · Sub-events of the Social Pin Dashboard design, to D-79: S1 the list, S2 add or edit, S3 own sign-up, S4 what stays the main event's, S5 on the page and in the app · `/pm`
