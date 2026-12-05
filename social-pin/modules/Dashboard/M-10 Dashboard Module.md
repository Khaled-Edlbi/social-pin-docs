---
id: M-10
type: module
module: dashboard
owner: "Omar Fostok"
created: 2026-11-30
updated: 2026-11-30
tags: [module, module/dashboard]
---

# Dashboard · Module

The web console, used at a desk rather than on the phone. Two kinds of people work here: **Social Pin staff** (the super admin and the operators), who run the platform from the **Admin Console**, and an **approved company**, which creates and runs its events from the **Organizer Workspace**. It is its own module because its people, its screens and its permissions are not the app's: nobody here is acting as a personal user with Rings, and nothing here is reached from the phone.

A module is the sum of its features; a feature is the sum of its cards, and all of its work is a part of its story.

## Features

| Feature | Backend | Story | Frontend req. | Backend | Frontend | QA |
|---|---|---|---|---|---|---|
| [[F-42 Operator Panel]] | 🟡 In progress | [[S-117 Operator Panel Story\|Story]] | [[FR-43 Operator Panel Frontend Requirements\|Req.]] | [[BD-43 Operator Panel Backend Delivery\|Delivery]] · [[Operator Panel Backend Integration\|Integration]] | [[Operator Panel Frontend Delivery\|Delivery]] | [[Operator Panel QA Backend\|Backend]] · [[Operator Panel QA Frontend\|Frontend]] |

| [[F-44 Organizers & Events Oversight]] | ⬜ To do | [[S-118 Organizers & Events Oversight Story\|Story]] | [[FR-44 Organizers & Events Oversight Frontend Requirements\|Req.]] | [[BD-44 Organizers & Events Oversight Backend Delivery\|Delivery]] · [[Organizers & Events Oversight Backend Integration\|Integration]] | [[Organizers & Events Oversight Frontend Delivery\|Delivery]] | [[Organizers & Events Oversight QA Backend\|Backend]] · [[Organizers & Events Oversight QA Frontend\|Frontend]] |
| [[F-45 Organizer Account & Team]] | 🟡 S3–S6 on `main`, three asks pending | [[S-119 Organizer Account & Team Story\|Story]] | [[FR-45 Organizer Account & Team Frontend Requirements\|Req.]] | [[BD-45 Organizer Account & Team Backend Delivery\|Delivery]] · [[BI-29 Organizer Account & Team Backend Integration\|Integration]] | [[Organizer Account & Team Frontend Delivery\|Delivery]] | [[Organizer Account & Team QA Backend\|Backend]] · [[Organizer Account & Team QA Frontend\|Frontend]] |
| [[F-46 Event Setup & Publishing]] | ⬜ To do | [[S-120 Event Setup & Publishing Story\|Story]] | [[FR-46 Event Setup & Publishing Frontend Requirements\|Req.]] | [[BD-46 Event Setup & Publishing Backend Delivery\|Delivery]] · [[Event Setup & Publishing Backend Integration\|Integration]] | [[Event Setup & Publishing Frontend Delivery\|Delivery]] | [[Event Setup & Publishing QA Backend\|Backend]] · [[Event Setup & Publishing QA Frontend\|Frontend]] |
| [[F-47 Tickets & Registration]] | ⬜ To do | [[S-121 Tickets & Registration Story\|Story]] | [[FR-47 Tickets & Registration Frontend Requirements\|Req.]] | [[BD-47 Tickets & Registration Backend Delivery\|Delivery]] · [[Tickets & Registration Backend Integration\|Integration]] | [[Tickets & Registration Frontend Delivery\|Delivery]] | [[Tickets & Registration QA Backend\|Backend]] · [[Tickets & Registration QA Frontend\|Frontend]] |
| [[F-48 Attendees]] | ⬜ To do | [[S-122 Attendees Story\|Story]] | [[FR-48 Attendees Frontend Requirements\|Req.]] | [[BD-48 Attendees Backend Delivery\|Delivery]] · [[Attendees Backend Integration\|Integration]] | [[Attendees Frontend Delivery\|Delivery]] | [[Attendees QA Backend\|Backend]] · [[Attendees QA Frontend\|Frontend]] |
| [[F-49 Exhibitors & Booths]] | ⬜ To do | [[S-123 Exhibitors & Booths Story\|Story]] | [[FR-49 Exhibitors & Booths Frontend Requirements\|Req.]] | [[BD-49 Exhibitors & Booths Backend Delivery\|Delivery]] · [[Exhibitors & Booths Backend Integration\|Integration]] | [[Exhibitors & Booths Frontend Delivery\|Delivery]] | [[Exhibitors & Booths QA Backend\|Backend]] · [[Exhibitors & Booths QA Frontend\|Frontend]] |
| [[F-50 Check-in]] | ⬜ To do | [[S-124 Check-in Story\|Story]] | [[FR-50 Check-in Frontend Requirements\|Req.]] | [[BD-50 Check-in Backend Delivery\|Delivery]] · [[Check-in Backend Integration\|Integration]] | [[Check-in Frontend Delivery\|Delivery]] | [[Check-in QA Backend\|Backend]] · [[Check-in QA Frontend\|Frontend]] |
| [[F-51 Event Analytics & Reports]] | ⬜ To do | [[S-125 Event Analytics & Reports Story\|Story]] | [[FR-51 Event Analytics & Reports Frontend Requirements\|Req.]] | [[BD-51 Event Analytics & Reports Backend Delivery\|Delivery]] · [[Event Analytics & Reports Backend Integration\|Integration]] | [[Event Analytics & Reports Frontend Delivery\|Delivery]] | [[Event Analytics & Reports QA Backend\|Backend]] · [[Event Analytics & Reports QA Frontend\|Frontend]] |

One web app, two workspaces (decided by Omar Fostok 2026-11-30):

- **Admin Console**, for Social Pin staff (super admin and operators): [[F-42 Operator Panel]] (accounts, roles, audit, stats; moved here from [[M-08 Platform & Cross-cutting Module]]) and [[F-44 Organizers & Events Oversight]].
- **Organizer Workspace**, for an approved company: [[F-45 Organizer Account & Team]] → [[F-46 Event Setup & Publishing]] → [[F-47 Tickets & Registration]] → [[F-48 Attendees]], [[F-49 Exhibitors & Booths]] → [[F-50 Check-in]] → [[F-51 Event Analytics & Reports]].

The mobile side of events stays in [[M-05 Events Module]] (F-21 to F-25); the organizer's side of those features is here. No prototype screens exist for the Dashboard yet.

## Product rules

- The Admin Console is for Social Pin staff only; the Organizer Workspace only for a company that staff have approved.

## Cross-cutting rules

- Conventions: [[API Conventions]] · [[Architecture]] · [[Frontend Contract]].

## Log

- 2026-11-30 · created on Omar Fostok's word, after the `modules[]` entry (`09b60ee6`); M-10, since M-09 stays retired. [[F-42 Operator Panel]] moves in next, by `/admin`.
- 2026-11-30 · [[F-42 Operator Panel]] moved in from [[M-08 Platform & Cross-cutting Module]], with [[S-117 Operator Panel Story]]; the name and the code kept · `/admin`
- 2026-11-30 · F-44 to F-51 created on Omar Fostok's word: the Admin Console's organizer oversight and the seven Organizer Workspace features; the module is one web app with two workspaces, and the mobile side of events stays in [[M-05 Events Module]]
