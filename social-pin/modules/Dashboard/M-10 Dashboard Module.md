---
id: M-10
type: module
module: dashboard
owner: "Omar Fostok"
created: 2026-11-30
updated: 2026-12-30
tags: [module, module/dashboard]
---

# Dashboard · Module

The web console, used at a desk rather than on the phone. Two kinds of people work here: **Social Pin staff** (the super admin and the operators), who run the platform from the **Admin Console**, and an **approved company**, which creates and runs its events from the **Organizer Workspace**. It is its own module because its people, its screens and its permissions are not the app's: nobody here is acting as a personal user with Rings, and nothing here is reached from the phone.

A module is the sum of its features; a feature is the sum of its cards, and all of its work is a part of its story.

## Features

| Feature | Backend | Story | Frontend req. | Backend | Frontend | QA |
|---|---|---|---|---|---|---|
| [[F-42 Operator Panel]] | 🟡 On `main`, asks pending | [[S-117 Operator Panel Story\|Story]] | [[FR-43 Operator Panel Frontend Requirements\|Req.]] | [[BD-43 Operator Panel Backend Delivery\|Delivery]] · [[BI-30 Operator Panel Backend Integration\|Integration]] | [[Operator Panel Frontend Delivery\|Delivery]] | [[QB-33 Operator Panel QA Backend\|Backend]] · [[Operator Panel QA Frontend\|Frontend]] |
| [[F-44 Organizers & Events Oversight]] | ⬜ To do | [[S-118 Organizers & Events Oversight Story\|Story]] | [[FR-44 Organizers & Events Oversight Frontend Requirements\|Req.]] | [[BD-44 Organizers & Events Oversight Backend Delivery\|Delivery]] · [[Organizers & Events Oversight Backend Integration\|Integration]] | [[Organizers & Events Oversight Frontend Delivery\|Delivery]] | [[Organizers & Events Oversight QA Backend\|Backend]] · [[Organizers & Events Oversight QA Frontend\|Frontend]] |
| [[F-45 Organizer Account & Team]] | ✅ S3–S7 on `main` | [[S-119 Organizer Account & Team Story\|Story]] | [[FR-45 Organizer Account & Team Frontend Requirements\|Req.]] | [[BD-45 Organizer Account & Team Backend Delivery\|Delivery]] · [[BI-29 Organizer Account & Team Backend Integration\|Integration]] | [[FD-31 Organizer Account & Team Frontend Delivery\|Delivery]] | [[QB-28 Organizer Account & Team QA Backend\|Backend]] · [[Organizer Account & Team QA Frontend\|Frontend]] |
| [[F-46 Event Setup & Publishing]] | 🟡 On `main`, asks pending | [[S-120 Event Setup & Publishing Story\|Story]] | [[FR-46 Event Setup & Publishing Frontend Requirements\|Req.]] | [[BD-46 Event Setup & Publishing Backend Delivery\|Delivery]] · [[BI-31 Event Setup & Publishing Backend Integration\|Integration]] | [[Event Setup & Publishing Frontend Delivery\|Delivery]] | [[QB-29 Event Setup & Publishing QA Backend\|Backend]] · [[Event Setup & Publishing QA Frontend\|Frontend]] |
| [[F-47 Tickets & Registration]] | 🟡 On `main`, asks pending | [[S-121 Tickets & Registration Story\|Story]] | [[FR-47 Tickets & Registration Frontend Requirements\|Req.]] | [[BD-47 Tickets & Registration Backend Delivery\|Delivery]] · [[BI-32 Tickets & Registration Backend Integration\|Integration]] | [[Tickets & Registration Frontend Delivery\|Delivery]] | [[QB-31 Tickets & Registration QA Backend\|Backend]] · [[Tickets & Registration QA Frontend\|Frontend]] |
| [[F-48 Attendees]] | ⬜ To do | [[S-122 Attendees Story\|Story]] | [[FR-48 Attendees Frontend Requirements\|Req.]] | [[BD-48 Attendees Backend Delivery\|Delivery]] · [[Attendees Backend Integration\|Integration]] | [[Attendees Frontend Delivery\|Delivery]] | [[Attendees QA Backend\|Backend]] · [[Attendees QA Frontend\|Frontend]] |
| [[F-49 Exhibitors & Booths]] | ⬜ To do | [[S-123 Exhibitors & Booths Story\|Story]] | [[FR-49 Exhibitors & Booths Frontend Requirements\|Req.]] | [[BD-49 Exhibitors & Booths Backend Delivery\|Delivery]] · [[Exhibitors & Booths Backend Integration\|Integration]] | [[Exhibitors & Booths Frontend Delivery\|Delivery]] | [[Exhibitors & Booths QA Backend\|Backend]] · [[Exhibitors & Booths QA Frontend\|Frontend]] |
| [[F-50 Check-in]] | 🟡 On `main`, asks pending | [[S-124 Check-in Story\|Story]] | [[FR-50 Check-in Frontend Requirements\|Req.]] | [[BD-50 Check-in Backend Delivery\|Delivery]] · [[BI-33 Check-in Backend Integration\|Integration]] | [[Check-in Frontend Delivery\|Delivery]] | [[QB-32 Check-in QA Backend\|Backend]] · [[Check-in QA Frontend\|Frontend]] |
| [[F-51 Event Analytics & Reports]] | ⬜ To do | [[S-125 Event Analytics & Reports Story\|Story]] | [[FR-51 Event Analytics & Reports Frontend Requirements\|Req.]] | [[BD-51 Event Analytics & Reports Backend Delivery\|Delivery]] · [[Event Analytics & Reports Backend Integration\|Integration]] | [[Event Analytics & Reports Frontend Delivery\|Delivery]] | [[Event Analytics & Reports QA Backend\|Backend]] · [[Event Analytics & Reports QA Frontend\|Frontend]] |
| [[F-52 Event Settings & Templates]] | 🟡 On `main`, asks pending | [[S-126 Event Settings & Templates Story\|Story]] | [[FR-52 Event Settings & Templates Frontend Requirements\|Req.]] | [[BD-53 Event Settings & Templates Backend Delivery\|Delivery]] · [[BI-35 Event Settings & Templates Backend Integration\|Integration]] | [[Event Settings & Templates Frontend Delivery\|Delivery]] | [[QB-30 Event Settings & Templates QA Backend\|Backend]] · [[Event Settings & Templates QA Frontend\|Frontend]] |
| [[F-53 Event Page & Sharing]] | ⬜ To do | [[S-127 Event Page & Sharing Story\|Story]] | [[FR-53 Event Page & Sharing Frontend Requirements\|Req.]] | [[BD-54 Event Page & Sharing Backend Delivery\|Delivery]] · [[Event Page & Sharing Backend Integration\|Integration]] | [[Event Page & Sharing Frontend Delivery\|Delivery]] | [[Event Page & Sharing QA Backend\|Backend]] · [[Event Page & Sharing QA Frontend\|Frontend]] |
| [[F-54 Promotion]] | ⬜ To do | [[Promotion Story\|Story]] | [[Promotion Frontend Requirements\|Req.]] | [[Promotion Backend Delivery\|Delivery]] · [[Promotion Backend Integration\|Integration]] | [[Promotion Frontend Delivery\|Delivery]] | [[Promotion QA Backend\|Backend]] · [[Promotion QA Frontend\|Frontend]] |
| [[F-55 Messages]] | ⬜ To do | [[S-128 Messages Story\|Story]] | [[FR-54 Messages Frontend Requirements\|Req.]] | [[BD-55 Messages Backend Delivery\|Delivery]] · [[Messages Backend Integration\|Integration]] | [[Messages Frontend Delivery\|Delivery]] | [[Messages QA Backend\|Backend]] · [[Messages QA Frontend\|Frontend]] |
| [[F-56 Activities]] | ⬜ To do | [[Activities Story\|Story]] | [[Activities Frontend Requirements\|Req.]] | [[Activities Backend Delivery\|Delivery]] · [[Activities Backend Integration\|Integration]] | [[Activities Frontend Delivery\|Delivery]] | [[Activities QA Backend\|Backend]] · [[Activities QA Frontend\|Frontend]] |
| [[F-57 Sponsors]] | ⬜ To do | [[Sponsors Story\|Story]] | [[Sponsors Frontend Requirements\|Req.]] | [[Sponsors Backend Delivery\|Delivery]] · [[Sponsors Backend Integration\|Integration]] | [[Sponsors Frontend Delivery\|Delivery]] | [[Sponsors QA Backend\|Backend]] · [[Sponsors QA Frontend\|Frontend]] |
| [[F-58 Meeting Settings]] | ⬜ To do | [[S-133 Meeting Settings Story\|Story]] | [[FR-59 Meeting Settings Frontend Requirements\|Req.]] | [[BD-59 Meeting Settings Backend Delivery\|Delivery]] · [[Meeting Settings Backend Integration\|Integration]] | [[Meeting Settings Frontend Delivery\|Delivery]] | [[Meeting Settings QA Backend\|Backend]] · [[Meeting Settings QA Frontend\|Frontend]] |
| [[F-59 Feedback & Certificates]] | ⬜ To do | [[Feedback & Certificates Story\|Story]] | [[Feedback & Certificates Frontend Requirements\|Req.]] | [[Feedback & Certificates Backend Delivery\|Delivery]] · [[Feedback & Certificates Backend Integration\|Integration]] | [[Feedback & Certificates Frontend Delivery\|Delivery]] | [[Feedback & Certificates QA Backend\|Backend]] · [[Feedback & Certificates QA Frontend\|Frontend]] |
| [[F-60 Exhibitor Workspace]] | ⬜ To do | [[S-131 Exhibitor Workspace Story\|Story]] | [[FR-57 Exhibitor Workspace Frontend Requirements\|Req.]] | [[BD-56 Exhibitor Workspace Backend Delivery\|Delivery]] · [[Exhibitor Workspace Backend Integration\|Integration]] | [[Exhibitor Workspace Frontend Delivery\|Delivery]] | [[Exhibitor Workspace QA Backend\|Backend]] · [[Exhibitor Workspace QA Frontend\|Frontend]] |
| [[F-61 Vouchers]] | ⬜ To do | [[S-132 Vouchers Story\|Story]] | [[FR-58 Vouchers Frontend Requirements\|Req.]] | [[BD-57 Vouchers Backend Delivery\|Delivery]] · [[Vouchers Backend Integration\|Integration]] | [[Vouchers Frontend Delivery\|Delivery]] | [[Vouchers QA Backend\|Backend]] · [[Vouchers QA Frontend\|Frontend]] |
| [[F-62 Licences]] | 🟡 On `main`, asks pending | [[S-129 Licences Story\|Story]] | [[FR-55 Licences Frontend Requirements\|Req.]] | [[BD-52 Licences Backend Delivery\|Delivery]] · [[BI-34 Licences Backend Integration\|Integration]] | [[Licences Frontend Delivery\|Delivery]] | [[QB-27 Licences QA Backend\|Backend]] · [[Licences QA Frontend\|Frontend]] |
| [[F-63 Sub-events]] | ⬜ To do | [[S-130 Sub-events Story\|Story]] | [[FR-56 Sub-events Frontend Requirements\|Req.]] | [[BD-58 Sub-events Backend Delivery\|Delivery]] · [[Sub-events Backend Integration\|Integration]] | [[Sub-events Frontend Delivery\|Delivery]] | [[Sub-events QA Backend\|Backend]] · [[Sub-events QA Frontend\|Frontend]] |

One web app, two workspaces (decided by Omar Fostok 2026-11-30):

- **Admin Console**, for Social Pin staff (super admin and operators): [[F-42 Operator Panel]] (accounts, roles, audit, stats; moved here from [[M-08 Platform & Cross-cutting Module]]) and [[F-44 Organizers & Events Oversight]].
- **Organizer Workspace**, for an approved company: [[F-45 Organizer Account & Team]] → [[F-46 Event Setup & Publishing]] → [[F-47 Tickets & Registration]] → [[F-48 Attendees]], [[F-49 Exhibitors & Booths]] → [[F-50 Check-in]] → [[F-51 Event Analytics & Reports]].
- **The dynamic event model** (2026-12-09, from the [Dynamic Event Model](https://claude.ai/artifact/JfTt7pma6voGDGBNiLt8yU) research): [[F-52 Event Settings & Templates]] gives every event five settings and switches its modules on or off from a template; the modules are the Organizer Workspace features above and [[F-53 Event Page & Sharing]], [[F-54 Promotion]], [[F-55 Messages]], [[F-56 Activities]], [[F-57 Sponsors]], [[F-58 Meeting Settings]], [[F-59 Feedback & Certificates]].
- **Exhibiting**, an area of a company's own workspace, not a third workspace: [[F-60 Exhibitor Workspace]], where a company that exhibits does its setup on the web; a company can organize one event and exhibit at another from the same workspace.

The mobile side of events stays in [[M-05 Events Module]] (F-21 to F-25); the organizer's side of those features is here. No prototype screens exist for the Dashboard yet.

## Product rules

- The Admin Console is for Social Pin staff only; the Organizer Workspace only for a company that staff have approved.

## Cross-cutting rules

- Conventions: [[API Conventions]] · [[Architecture]] · [[Frontend Contract]].

## Log

- 2026-11-30 · created on Omar Fostok's word, after the `modules[]` entry (`09b60ee6`); M-10, since M-09 stays retired. [[F-42 Operator Panel]] moves in next, by `/admin`.
- 2026-11-30 · [[F-42 Operator Panel]] moved in from [[M-08 Platform & Cross-cutting Module]], with [[S-117 Operator Panel Story]]; the name and the code kept · `/admin`
- 2026-11-30 · F-44 to F-51 created on Omar Fostok's word: the Admin Console's organizer oversight and the seven Organizer Workspace features; the module is one web app with two workspaces, and the mobile side of events stays in [[M-05 Events Module]]
- 2026-12-09 · F-52 to F-60 created on khaled's word, from the Dynamic Event Model research: the event settings and templates, seven new modules and the exhibiting area; still one web app with two workspaces
- 2026-12-22 · [[F-61 Vouchers]] created on Omar Fostok's word, release MVP, from [[D-74 Exhibitors publish vouchers, staff scan them]]
- 2026-12-22 · [[F-62 Licences]] and [[F-63 Sub-events]] created on Omar Fostok's word, release MVP, from [[D-78 Licences in the first release]] and [[D-79 Sub-events in the first release]] · `/owner`
