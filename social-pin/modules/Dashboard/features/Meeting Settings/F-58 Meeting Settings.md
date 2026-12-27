---
id: F-58
type: feature
module: dashboard
feature: meeting-settings
release: mvp
screens: []
owner: "khaled"
depends: ["F-26 Meetings", "F-46 Event Setup & Publishing"]
affects: ["F-26 Meetings", "F-51 Event Analytics & Reports"]
related: ["F-49 Exhibitors & Booths", "F-47 Tickets & Registration", "F-57 Sponsors", "F-52 Event Settings & Templates"]
created: 2026-12-09
updated: 2026-12-27
tags: [feature, module/dashboard, release/mvp]
---

# Meeting Settings

> ⚠ Affected by [[S-133 Meeting Settings Story]] (2026-12-27): S-133 written (decided by Omar Fostok 2026-12-27): Meetings needs the Exhibitors and booths module and registration, so the intro's 'Meetings also stop depending on exhibitors' and 'who can meet whom' no longer hold for the MVP; who meets whom is fixed (visitor-exhibitor, exhibitor-exhibitor)

**Backend:** not started · **Priority:** — · **Release:** MVP · **Deadline:** — · **Module:** [[M-10 Dashboard Module|Dashboard]] (Organizer Workspace)

**Layers:** [[S-133 Meeting Settings Story|Story]] · [[FR-59 Meeting Settings Frontend Requirements|Frontend Requirements]] · [[Meeting Settings Backend Delivery|Backend Delivery]] · [[Meeting Settings Backend Integration|Backend Integration]] · [[Meeting Settings Frontend Delivery|Frontend Delivery]] · [[Meeting Settings QA Backend|QA Backend]] · [[Meeting Settings QA Frontend|QA Frontend]]

The organizer's control over the meetings people book at an event. The app already lets visitors and exhibitors book time slots, each with a temporary meeting Ring ([[F-26 Meetings]]); the Dashboard only shows a count. Here the organizer switches meetings on and chooses who can meet whom (visitors with exhibitors, exhibitors with each other, attendees with each other, speakers, sponsors), sets meeting hours, slot length and a cap on requests, chooses where meetings happen (at the booth, at meeting tables or zones, on a video link for online events), sets how many requests each ticket level includes, marks agenda breaks as meeting time, records that a meeting took place, and can start a proposed schedule from Smart Match. Meetings also stop depending on exhibitors, so a networking event can use them.

**In the MVP** (at the client's request, 23 Dec 2026, on Omar Fostok's word): only the switch that turns meetings on for an event, and the meeting counts. Meetings are between visitors and exhibitors, and between exhibitors; the exhibitor sets its own free slots ([[F-26 Meetings]]). Everything else above (who can meet whom, meeting hours and slot length set by the organizer, request caps, tables, zones and video links, requests per ticket level, meeting breaks, recording that a meeting took place, proposed schedules) stays later.

## Design reference

No prototype screens exist for the Dashboard (decided by Omar Fostok 2026-11-30); the screens are still to be designed. What the app shows: [[F-26 Meetings]] (s59, s61, s64, s66, s67). The model it comes from: the [Dynamic Event Model](https://claude.ai/artifact/JfTt7pma6voGDGBNiLt8yU#modules) research (2026-12-07).

## Product rules

- Off by default on every event, until the organizer switches it on (decided by Omar Fostok, 2026-12-27); not available with open access, since a meeting needs a registered person.
- The organizer never sees who met whom: only counts.
- A meeting table is never booked twice, and a slot never overlaps a session the person has reserved.

## Decisions

- Decided by Omar Fostok, 2026-12-27, written in [[S-133 Meeting Settings Story]] (no decision card): only the Meetings switch and the meeting counts are MVP, off by default; Meetings needs the Exhibitors and booths module and registration (not with Open access); a held meeting is a confirmed one whose time passed without being cancelled; organizer meeting hours, slot length, tables, zones, requests per ticket level, breaks and proposed schedules later.
- Open in the research, for later: whether attendees can request meetings with each other and what Smart Match suggests then; who provides availability when the person being met is not an exhibitor.

## Related

- [[F-26 Meetings]] — the meetings in the app that this sets up.
- [[F-49 Exhibitors & Booths]] — booths and floor map zones as meeting places.
- [[F-47 Tickets & Registration]] — meeting requests per ticket level.
- [[F-57 Sponsors]] — meeting capacity in sponsor tiers and booth packages.
- [[F-51 Event Analytics & Reports]] — meeting counts.

Project context: [[Ring Access Model]] · [[Architecture]] · [[API Conventions]] · [[Spec Map]]

## Log

- 2026-12-09 · created on khaled's word, from the Dynamic Event Model research
- 2026-12-27 · release later → mvp on Omar Fostok's word: only the meetings switch and the counts are in the MVP; meetings are off by default until the organizer switches them on
