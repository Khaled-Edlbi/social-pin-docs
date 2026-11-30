---
id: F-24
type: feature
module: events
feature: exhibitor
screens: [s63, s64, s65]
related: ["F-12 View As & Pin Views"]
created: 2026-10-15
updated: 2026-11-30
tags: [feature, module/events]
---

# Exhibitor

> ⚠ Affected by [[D-51 A lead is someone who connected or met]] (2026-11-30): a lead is only an attendee who connected or met; scans, Ring opens, deck and video views are counts, never names; the leads CSV holds the name, Pin name, the fields their card shows the exhibitor, how and when (no email unless shown). For /pm: the Decisions list

> ⚠ Affected by [[D-52 Each stand team member gets their own Event Ring and pass]] (2026-11-30): each stand team member is registered as an exhibitor of the event, with their own Event Ring and pass ("Exhibitor · {company}"), no ticket bought. For /pm: the Decisions list

> ⚠ Affected by [[D-42 An organizer is an approved company]] (2026-11-30): exhibitors are companies, and one company may organize one event and exhibit at another. For /pm: the Decisions list

> ⚠ Affected by [[D-43 An organizer sees only what the attendee gave at registration]] (2026-11-30): an organizer sees only what an attendee gave at registration; exhibitor leads stay open, to be decided with the Exhibitor story. For /pm

**Backend:** TODO · **Module:** [[M-05 Events Module|Events]]

**Layers:** [[S-59 Exhibitor Story|Story]] · [[FR-24 Exhibitor Frontend Requirements|Frontend Requirements]] · [[BD-24 Exhibitor Backend Delivery|Backend Delivery]] · [[Exhibitor Backend Integration|Backend Integration]] · [[Exhibitor Frontend Delivery|Frontend Delivery]] · [[Exhibitor QA Backend|QA Backend]] · [[Exhibitor QA Frontend|QA Frontend]]

Business account setup and business Ring (s63), team on the stand, "Discoverable via Gemma" toggle, booth analytics and leads CSV export (s65), organizer touchpoints (invitation, requested files, booth and payment status).

**Organizer's side:** in [[M-10 Dashboard Module]] since 2026-11-30 (decided by Omar Fostok): inviting exhibitors, booths and catalogue approval in [[F-49 Exhibitors & Booths]], leads per exhibitor in the organizer's reports in [[F-51 Event Analytics & Reports]]. This card keeps the exhibitor's own side.

## Design reference

| Screen | Name | Note |
|---|---|---|
| [[Screen Index#s63|s63]] | Business account |  |
| [[Screen Index#s64|s64]] | Incoming meetings |  |
| [[Screen Index#s65|s65]] | Booth analytics |  |

Wireframe brief sections: [[Wireframe Brief#Exhibitor journeys|§9 Exhibitor journeys]]

Prototype: `socialPin-design/.proto2.json` (screen ids above), click-through map in [[Navigation Map]], see [[Design Reference]].

## Work

One story per feature (since 2026-10-27): all of this feature's work is in [[S-59 Exhibitor Story]]. The tasks merged into it on 2026-10-27:

| Was | Title | Status then | Priority | Now in the story |
|---|---|---|---|---|
| T-048 | Business account setup → business Ring | To do | high | S7 |
| T-048b | Booth analytics and leads CSV export | Blocked | high | S8 |

### Log of the merged tasks

- T-048 · 2026-10-15 · created from the backend vs design comparison ([[Status Report 2026-10-15]])
- T-048 · 2026-10-18 · created as the backend half of T-048
- T-048 · 2026-10-18 · created as the frontend half of T-048
- T-048b · 2026-10-15 · created from the backend vs design comparison ([[Status Report 2026-10-15]])
- T-048b · 2026-10-18 · created as the backend half of T-048b
- T-048b · 2026-10-18 · created as the frontend half of T-048b

## Related

- [[F-15 Companies]]
- [[F-23 Events During]]
- [[F-26 Meetings]]
- [[F-18 Badge & QR]]
- [[F-36 Gemma AI]]

Project context: [[Ring Access Model]] · [[Architecture]] · [[API Conventions]] · [[Spec Map]]
