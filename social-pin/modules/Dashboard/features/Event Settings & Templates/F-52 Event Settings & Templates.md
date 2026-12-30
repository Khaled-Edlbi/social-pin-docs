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
updated: 2026-12-30
tags: [feature, module/dashboard, release/mvp]
---

# Event Settings & Templates

**Backend:** S1–S6 on `main` 2026-12-30, with gaps: no email or notice sent, no approval of people waiting, no exit scan ([[BD-53 Event Settings & Templates Backend Delivery|BD-53]], [[BI-35 Event Settings & Templates Backend Integration|BI-35]]) · **Priority:** — · **Release:** MVP · **Deadline:** — · **Module:** [[M-10 Dashboard Module|Dashboard]] (Organizer Workspace)

**Layers:** [[S-126 Event Settings & Templates Story|Story]] · [[FR-52 Event Settings & Templates Frontend Requirements|Frontend Requirements]] · [[BD-53 Event Settings & Templates Backend Delivery|Backend Delivery]] · [[BI-35 Event Settings & Templates Backend Integration|Backend Integration]] · [[Event Settings & Templates Frontend Delivery|Frontend Delivery]] · [[QB-30 Event Settings & Templates QA Backend|QA Backend]] · [[Event Settings & Templates QA Frontend|QA Frontend]]

The core of the dynamic event model: it lets one Organizer Workspace fit every kind of event instead of one fixed flow. Every event starts as **one standard event** ([[D-67 One standard event, templates later]]); the organizer then sets its **five settings** and switches its **modules** on or off, and can change any of them afterwards. The five settings are **access** (open, free RSVP, paid tickets, approval required, invite-only), **format** (in person, online, hybrid), **visibility** (public in the app, unlisted link, private), **schedule** (one day, several days, or **no end date**: open until the organizer closes it, [[D-68 An event may have no end date]]) and **entry control** (none, guest-list tick-off, QR scan of the event badge, self check-in). The modules are the Dashboard's features: those in the MVP ([[F-46 Event Setup & Publishing]] to [[F-51 Event Analytics & Reports]], [[F-53 Event Page & Sharing]], [[F-55 Messages]], [[F-60 Exhibitor Workspace]] and [[F-61 Vouchers]]) and those that come later ([[F-54 Promotion]], [[F-56 Activities]], [[F-57 Sponsors]], [[F-58 Meeting Settings]], [[F-59 Feedback & Certificates]]). An event is always one event; the parts inside it are sub-events ([[D-55 One level of events only]]).

**Later, not in the MVP** ([[D-67 One standard event, templates later]]): the ten **templates** that fill in the settings and modules for a kind of event (meetup, workshop, conference, trade show, concert, private event, online, hackathon, fundraiser, open community event), the **recurring series**, **duplicating** an event and saving a setup as a company template.

## Design reference

No prototype screens exist for the Dashboard (decided by Omar Fostok 2026-11-30); the screens are still to be designed. The model it comes from, with the ten templates and what each switches on: the [Dynamic Event Model](https://claude.ai/artifact/JfTt7pma6voGDGBNiLt8yU#try) research (2026-12-07).

## Product rules

- Every event starts as the one standard event; the organizer switches its modules and settings by hand. The standard event is Free RSVP, In person, Public in the app, One day and QR scan, with Details, Event page, Analytics, Registration form, Tickets and Messages on ([[D-67 One standard event, templates later]]).
- A module that is off is invisible: no sidebar entry, no checklist line, no empty screen. A module whose release is later is not offered yet.
- Dependencies hold: session check-in needs the agenda; leads, products and vouchers need exhibitors; meetings and bookable activities need registration, so with open access meetings are off and only drop-in activities work.
- Switching off a module that holds data asks first and archives it, never deletes it.
- After people have registered, access and entry control can loosen freely; tightening them sends registered people a notice.
- An event with no end date stays open until the organizer closes it; closing it ends it and makes its final report ([[D-68 An event may have no end date]]).
- An event never belongs to another event; its parts are sub-events ([[D-55 One level of events only]]). Sub-events are in the first release ([[D-79 Sub-events in the first release]], [[F-63 Sub-events]]): the Sub-events module is an MVP switch; a sub-event never has its own Ring, ticket or payment.
- Later, with templates: a template is only a preset, nothing in it locked; a recurring series gives each date its own capacity and attendee list and shares the page, form and messages; duplicating copies the page, form, tickets and messages, never the attendees.

## Decisions

- [[ND-55 Parent and child events]]: decided 2026-12-22 by Omar Fostok, [[D-55 One level of events only]]: no parent or child events; repetition is a recurring series; an event is always one event, and sub-events cover the parts inside it. No longer blocks this feature.
- [[ND-67 One standard event or templates]] → [[D-67 One standard event, templates later]] (decided 2026-12-22): the first release is one standard event whose modules and settings the organizer switches; templates, the recurring series and duplicating come later.
- [[ND-68 Events with no end date]] → [[D-68 An event may have no end date]] (decided 2026-12-22): "no end date" is a setting; such an event stays open until the organizer closes it.
- [[ND-77 Sub-events in the first release]] → [[D-77 Sub-events come later]] (decided 2026-12-22): replaced the same day by D-79.
- [[ND-79 Revisit sub-events in the first release]] → [[D-79 Sub-events in the first release]] (decided 2026-12-22): the Sub-events module is offered in the first release ([[F-63 Sub-events]]).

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
- 2026-12-22 · business side rewritten to match D-55, D-67 and D-68 on Omar Fostok's word: one standard event; no end date as a schedule; templates, the recurring series and duplicating later; the MVP and later modules named, Vouchers added
- 2026-12-22 · on Omar Fostok's word: the standard event's five settings and starting modules named (D-67) · `/owner`
