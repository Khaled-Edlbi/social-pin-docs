---
id: S-133
type: story
module: dashboard
feature: meeting-settings
status: approved
scope: feature
screens: []
approvedBy: "Omar Fostok"
approvedAt: 2026-12-27
owner: "Omar Fostok"
depends: []
affects: ["F-26 Meetings", "F-51 Event Analytics & Reports"]
related: ["S-64 Meetings Story", "S-126 Event Settings & Templates Story", "S-125 Event Analytics & Reports Story", "S-131 Exhibitor Workspace Story", "F-49 Exhibitors & Booths", "F-52 Event Settings & Templates", "F-47 Tickets & Registration"]
pending: []
created: 2026-12-27
updated: 2026-12-27
tags: [story, story/approved, module/dashboard, layer/business]
---

# Meeting Settings · User Story

**Feature:** [[F-58 Meeting Settings]] · **Status:** Approved 2026-12-27 by Omar Fostok (written 2026-12-27) · **Frontend Requirements:** [[FR-59 Meeting Settings Frontend Requirements]] · **Backend Integration:** [[Meeting Settings Backend Integration]] · **Verified by:** [[Meeting Settings QA Backend]], [[Meeting Settings QA Frontend]]

An organizer decides whether people can book meetings at their event. In the app, visitors book exhibitors and exhibitors book each other, from the free slots each exhibitor sets for its booth ([[S-64 Meetings Story]]). The Dashboard's part in the first release is small: **one switch that turns meetings on for an event, and the meeting counts**. Everything else the research describes (meeting hours and slot length set by the organizer, tables and zones, requests per ticket level, meeting breaks, proposed schedules) comes later. No screen is designed for it, and no backend route exists yet.

**In the MVP** (decided by Omar Fostok, 2026-12-27): S1 and S2. **Later:** S3.

## Persona

The **owner** or a **staff** member of an organizer's events team ([[D-75 Three team roles across all company events]]), setting up an event with exhibitors on Modules ([[S-126 Event Settings & Templates Story|Event Settings & Templates · S4]]), then reading how the meetings went on Analytics ([[S-125 Event Analytics & Reports Story|Event Analytics & Reports · S6]]).

## Stories

### S1 · Switch meetings on for an event

**As an** organizer **I want** to switch meetings on for my event **so that** visitors and exhibitors can book time with each other there.

Acceptance criteria:
- [ ] **Meetings** is a module the organizer switches on or off on Modules ([[S-126 Event Settings & Templates Story|Event Settings & Templates · S4]]). **It is off by default** on every event, a new one included, until the organizer switches it on (decided by Omar Fostok, 2026-12-27).
- [ ] **It needs the Exhibitors and booths module and registration**: while Exhibitors and booths is off, or Access is Open, Meetings cannot be switched on and reads "Needs {module}, which is off" (decided by Omar Fostok, 2026-12-27). A meeting needs a registered person, so it is not available with Open access.
- [ ] Once on, the app offers meetings at this event as [[S-64 Meetings Story]] says: visitor with exhibitor, and exhibitor with exhibitor; each exhibitor sets its own free slots for its booth ([[S-131 Exhibitor Workspace Story|Exhibitor Workspace · S12]]). The organizer chooses nothing more about them in the first release.
- [ ] Switched off, the app offers no meetings at this event; what the module holds is archived, never deleted, as every module ([[S-126 Event Settings & Templates Story|Event Settings & Templates · S5]]).
- [ ] Not available yet: no route stores an event's modules.

### S2 · Meeting counts

**As an** organizer **I want** to see how many meetings were booked at my event **so that** I can show exhibitors what the event gave them.

Acceptance criteria:
- [ ] The counts are [[S-125 Event Analytics & Reports Story|Event Analytics & Reports · S6]]'s: requested, confirmed, declined and held, with the acceptance rate, in total, per exhibitor and by hour; they show only while Meetings is on (S1, [[S-125 Event Analytics & Reports Story|S-125 S5]]).
- [ ] **A held meeting is a confirmed meeting whose time passed without being cancelled**; there is no meeting check-in in the first release (decided by Omar Fostok, 2026-12-27).
- [ ] Counts only: the organizer never sees who met whom ([[F-58 Meeting Settings]], product rules).
- [ ] Not available yet.

### S3 · Organizer meeting settings · later

> **Later**, not the MVP (decided by Omar Fostok, 2026-12-27). The criteria are kept for when it comes.

**As an** organizer **I want** to shape when, where and how often people meet at my event **so that** meetings fit the programme and the venue.

Acceptance criteria:
- [ ] **Meeting hours** and **slot length** set by the organizer for the whole event.
- [ ] **Meeting tables** and **zones** on the floor map as meeting places; a table is never booked twice ([[F-49 Exhibitors & Booths]]).
- [ ] **Requests per ticket level** ([[F-47 Tickets & Registration]]).
- [ ] **Agenda breaks** marked as meeting time.
- [ ] **Proposed schedules** started from Smart Match.
- [ ] The rest of [[F-58 Meeting Settings]]'s research is later too: choosing who can meet whom, a cap on requests, video links for online events, recording that a meeting took place.
- [ ] Not available yet.

## States and motion the design asks for

- No screen is designed. State: Meetings off by default; Meetings that cannot be switched on because what it needs is off (S1, as [[S-126 Event Settings & Templates Story|S-126 S4]]).
- Motion: none asked for.

## Rules the backend already enforces

None yet: no backend work exists for this feature. The rules it must enforce are on [[F-58 Meeting Settings]]: off by default; not available with Open access; counts only, never who met whom.

## Open questions

- None for the first release. The research's open points (meetings between attendees, availability for someone who is not an exhibitor) stay with S3.

## Log

- 2026-12-27 · `tickets/pm/M-06-meetings/F-26-meetings/S-64-mvp` · written on Omar Fostok's word, after F-58 moved to release mvp (2026-12-27): S1 the Meetings switch, off by default, needing Exhibitors and booths and registration; S2 the meeting counts, held = confirmed and not cancelled once its time passed; S3 the organizer's meeting settings later. Decided by Omar Fostok, 2026-12-27; approved by Omar Fostok on his word · `/pm`
- 2026-12-27 · flagged [[F-58 Meeting Settings]]: S-133 written (decided by Omar Fostok 2026-12-27): Meetings needs the Exhibitors and booths module and registration, so the intro's 'Meetings also stop depending on exhibitors' and 'who can meet whom' no longer hold for the MVP; who meets whom is fixed (visitor-exhibitor, exhibitor-exhibitor)
