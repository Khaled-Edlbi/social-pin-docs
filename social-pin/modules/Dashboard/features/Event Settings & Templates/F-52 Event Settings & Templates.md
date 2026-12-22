---
id: F-52
type: feature
module: dashboard
feature: event-settings
release: mvp
screens: []
owner: "khaled"
depends: ["F-46 Event Setup & Publishing"]
affects: ["F-45 Organizer Account & Team", "F-47 Tickets & Registration", "F-48 Attendees", "F-49 Exhibitors & Booths", "F-50 Check-in", "F-51 Event Analytics & Reports", "F-53 Event Page & Sharing", "F-54 Promotion", "F-55 Messages", "F-56 Activities", "F-57 Sponsors", "F-58 Meeting Settings", "F-59 Feedback & Certificates"]
related: ["F-22 Events Before", "F-44 Organizers & Events Oversight"]
created: 2026-12-09
updated: 2026-12-22
tags: [feature, module/dashboard, release/mvp]
---

# Event Settings & Templates

**Backend:** not started · **Priority:** — · **Release:** MVP · **Deadline:** — · **Module:** [[M-10 Dashboard Module|Dashboard]] (Organizer Workspace)

**Layers:** [[Event Settings & Templates Story|Story]] · [[Event Settings & Templates Frontend Requirements|Frontend Requirements]] · [[Event Settings & Templates Backend Delivery|Backend Delivery]] · [[Event Settings & Templates Backend Integration|Backend Integration]] · [[Event Settings & Templates Frontend Delivery|Frontend Delivery]] · [[Event Settings & Templates QA Backend|QA Backend]] · [[Event Settings & Templates QA Frontend|QA Frontend]]

The core of the dynamic event model: it lets one Organizer Workspace fit every kind of event instead of one fixed flow. An organizer picks a **template** for the kind of event (meetup, workshop, conference, trade show, concert, private event, online, hackathon, fundraiser, open community event), which fills in the event's **five settings** and switches its **modules** on or off; the organizer can change any of them afterwards. The five settings are **access** (open, free RSVP, paid tickets, approval required, invite-only), **format** (in person, online, hybrid), **visibility** (public in the app, unlisted link, private), **schedule** (one day, several days, recurring series) and **entry control** (none, guest-list tick-off, QR scan, self check-in). The seventeen modules are the Dashboard's features: those already built ([[F-46 Event Setup & Publishing]] to [[F-51 Event Analytics & Reports]]) and the new ones ([[F-53 Event Page & Sharing]] to [[F-60 Exhibitor Workspace]]). From here an organizer also duplicates an event, sets up a recurring series and saves a finished setup as a company template.

## Design reference

No prototype screens exist for the Dashboard (decided by Omar Fostok 2026-11-30); the screens are still to be designed. The model it comes from, with the ten templates and what each switches on: the [Dynamic Event Model](https://claude.ai/artifact/JfTt7pma6voGDGBNiLt8yU#try) research (2026-12-07).

## Product rules

- A module that is off is invisible: no sidebar entry, no checklist line, no empty screen.
- A template is only a preset: nothing in it is locked.
- Dependencies hold: session check-in needs the agenda; leads and products need exhibitors; meetings and bookable activities need registration, so with open access meetings are off and only drop-in activities work.
- Switching off a module that holds data asks first and archives it, never deletes it.
- After people have registered, access and entry control can loosen freely; tightening them sends registered people a notice.
- A recurring series gives each date its own capacity and attendee list, and shares the page, form and messages.
- Duplicating an event copies its page, form, tickets and messages, never its attendees.

## Decisions

- [[ND-55 Parent and child events]]: decided 2026-12-22 by Omar Fostok, [[D-55 One level of events only]]: no parent or child events; repetition is a recurring series; an event is always one event, and sub-events cover the parts inside it. No longer blocks this feature.
- [[ND-67 One standard event or templates]] → [[D-67 One standard event, templates later]] (decided 2026-12-22): the first release is one standard event whose modules and settings the organizer switches; templates, the recurring series and duplicating come later.
- [[ND-68 Events with no end date]] → [[D-68 An event may have no end date]] (decided 2026-12-22): "no end date" is a setting; such an event stays open until the organizer closes it.

## Related

- [[F-46 Event Setup & Publishing]] — an event is created there; its settings and modules are set here.
- [[F-45 Organizer Account & Team]] — roles reach modules; a module switched off is hidden whatever the role.
- [[F-47 Tickets & Registration]], [[F-48 Attendees]], [[F-50 Check-in]] — access and entry control decide which of their screens show.
- [[F-51 Event Analytics & Reports]] — shows only the figures of modules that are on.
- [[F-22 Events Before]] — the app's event page follows the event's visibility and access.
- [[F-44 Organizers & Events Oversight]] — staff see every event whatever its settings.

Project context: [[Ring Access Model]] · [[Architecture]] · [[API Conventions]] · [[Spec Map]]

## Log

- 2026-12-09 · created on khaled's word, from the Dynamic Event Model research, with F-53 to F-60
