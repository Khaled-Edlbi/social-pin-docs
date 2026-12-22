---
id: F-56
type: feature
module: dashboard
feature: activities
release: later
screens: []
owner: "khaled"
depends: ["F-46 Event Setup & Publishing", "F-48 Attendees"]
affects: ["F-51 Event Analytics & Reports"]
related: ["F-49 Exhibitors & Booths", "F-60 Exhibitor Workspace", "F-26 Meetings", "F-50 Check-in", "F-52 Event Settings & Templates"]
created: 2026-12-09
updated: 2026-12-22
tags: [feature, module/dashboard, release/later]
---

# Activities

**Backend:** not started · **Priority:** — · **Release:** Later · **Deadline:** — · **Module:** [[M-10 Dashboard Module|Dashboard]] (Organizer Workspace)

**Layers:** [[Activities Story|Story]] · [[Activities Frontend Requirements|Frontend Requirements]] · [[Activities Backend Delivery|Backend Delivery]] · [[Activities Backend Integration|Backend Integration]] · [[Activities Frontend Delivery|Frontend Delivery]] · [[Activities QA Backend|QA Backend]] · [[Activities QA Frontend|QA Frontend]]

Optional things to do next to the main agenda, which attendees book or skip. Four kinds: a **group activity** (one time, one room, limited seats: a workshop, a roundtable), **one-to-one slots** (a host offers many short slots, first to book gets each: mock interviews, office hours), a **drop-in station** (open for set hours, no booking: a CV clinic, a headshot lounge) and an **attendee-led topic** (attendees post a topic and others join at tables the organizer provides). The organizer adds activities, chooses a host (staff, a speaker or an exhibitor), sets seats or slots, decides who may book and when, runs a waitlist, and follows bookings and attendance. Exhibitors can propose an activity at their booth; a passport rewards people who complete a set of activities.

## Design reference

No prototype screens exist for the Dashboard (decided by Omar Fostok 2026-11-30); the screens are still to be designed. The model it comes from, with how Cvent, Whova and Handshake run activities: the [Dynamic Event Model](https://claude.ai/artifact/JfTt7pma6voGDGBNiLt8yU#activities) research (2026-12-07).

## Product rules

- On by default for conferences, trade shows, career fairs and hackathons; the organizer can switch it on for any event.
- Booking needs a registered person: with open access only drop-in stations work.
- An activity cannot overlap a session or a meeting the person has already booked.
- Each host sees only their own bookings.
- One slot per person with each host.
- Attendance is reported as counts.

## Decisions

- None yet. Open in the research: whether booking a one-to-one activity creates a temporary Ring between attendee and host, as a meeting does; whether attending an exhibitor-run activity makes the attendee a lead for that booth.

## Related

- [[F-46 Event Setup & Publishing]] — the agenda activities sit beside.
- [[F-48 Attendees]] — who may book, by ticket level or answer.
- [[F-49 Exhibitors & Booths]] — floor map zones are activity places.
- [[F-60 Exhibitor Workspace]] — where an exhibitor proposes an activity.
- [[F-26 Meetings]] — one-to-one slots work like meetings.
- [[F-50 Check-in]] — activity check-in.
- [[F-51 Event Analytics & Reports]] — activity counts.

Project context: [[Ring Access Model]] · [[Architecture]] · [[API Conventions]] · [[Spec Map]]

## Log

- 2026-12-09 · created on khaled's word, from the Dynamic Event Model research
