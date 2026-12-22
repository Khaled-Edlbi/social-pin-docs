---
id: F-51
type: feature
module: dashboard
feature: event-analytics
release: mvp
screens: []
owner: "Omar Fostok"
depends: ["F-48 Attendees", "F-50 Check-in", "F-25 Post-Event"]
affects: []
related: ["F-49 Exhibitors & Booths", "F-24 Exhibitor"]
created: 2026-11-30
updated: 2026-12-22
tags: [feature, module/dashboard, release/mvp]
---

# Event Analytics & Reports

**Backend:** not started · **Priority:** — · **Release:** MVP · **Deadline:** — · **Module:** [[M-10 Dashboard Module|Dashboard]] (Organizer Workspace)

**Layers:** [[S-125 Event Analytics & Reports Story|Story]] · [[FR-51 Event Analytics & Reports Frontend Requirements|Frontend Requirements]] · [[BD-51 Event Analytics & Reports Backend Delivery|Backend Delivery]] · [[Event Analytics & Reports Backend Integration|Backend Integration]] · [[Event Analytics & Reports Frontend Delivery|Frontend Delivery]] · [[Event Analytics & Reports QA Backend|QA Backend]] · [[Event Analytics & Reports QA Frontend|QA Frontend]]

How an event went, for its organizer: registrations, attendance, the activity at the event in aggregate, the leads each exhibitor collected, and the post-event report. Everything here is a count; the organizer never sees what one person did.

## Design reference

No prototype screens exist for the Dashboard (decided by Omar Fostok 2026-11-30); the screens are still to be designed.

## Product rules

- Activity is shown as counts only, never per person.
- Leads are counted per exhibitor.

## Decisions

- [[ND-51 What an exhibitor sees of the people at their booth]] → [[D-51 A lead is someone who connected or met]] (decided 2026-11-30): leads per exhibitor count only those who connected or met; scans, Ring opens and deck or video views are counts, never names.
- [[ND-43 What an organizer sees of attendees]] → [[D-43 An organizer sees only what the attendee gave at registration]] (decided 2026-11-30): counts that point to no one; who connected with whom is never shown. Exhibitor leads stay open, with the Exhibitor story.

## Related

- [[F-48 Attendees]] — registrations.
- [[F-50 Check-in]] — attendance.
- [[F-25 Post-Event]] — the app's post-event side; the organizer's report is here now.
- [[F-49 Exhibitors & Booths]], [[F-24 Exhibitor]] — the exhibitors whose leads are counted (the exhibitor's own booth analytics stay in F-24).

Project context: [[Ring Access Model]] · [[Architecture]] · [[API Conventions]] · [[Spec Map]]

## Log

- 2026-11-30 · created on Omar Fostok's word, with the Dashboard's Organizer Workspace features
