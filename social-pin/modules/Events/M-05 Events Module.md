---
id: M-05
type: module
module: events
created: 2026-10-18
updated: 2026-12-01
tags: [module, module/events]
---

# Events · Module

> ⚠ Affected by [[QB-24 Exhibitor QA Backend]] (2026-12-03): QB-24 is written; the F-24 row's QA Backend link still reads the plain name and should be [[QB-24 Exhibitor QA Backend]] (the build warns). For /pm

Before the event, during, exhibitor tools, post-event.

A module is the sum of its features; a feature is the sum of its tasks. Each feature below is a business note with one child note per layer (story, frontend requirements, backend delivery and integration, frontend delivery, QA backend and frontend). Statuses roll up in [[Docs Tree|the docs tree]].

## Features

| Feature | Backend | Story | Frontend req. | Backend | Frontend | QA |
|---|---|---|---|---|---|---|
| [[F-21 Event Ring Auto-creation]] | 🟡 Partial | [[S-47 Event Ring Auto-creation Story\|Story]] | [[FR-21 Event Ring Auto-creation Frontend Requirements\|Req.]] | [[BD-21 Event Ring Auto-creation Backend Delivery\|Delivery]] · [[BI-25 Event Ring Auto-creation Backend Integration\|Integration]] | [[FD-25 Event Ring Auto-creation Frontend Delivery\|Delivery]] | [[QB-23 Event Ring Auto-creation QA Backend\|Backend]] · [[Event Ring Auto-creation QA Frontend\|Frontend]] |
| [[F-22 Events Before]] | 🟡 Partial | [[S-49 Events Before Story\|Story]] | [[FR-22 Events Before Frontend Requirements\|Req.]] | [[BD-22 Events Before Backend Delivery\|Delivery]] · [[BI-22 Events Before Backend Integration\|Integration]] | [[FD-26 Events Before Frontend Delivery\|Delivery]] | [[QB-22 Events Before QA Backend\|Backend]] · [[Events Before QA Frontend\|Frontend]] |
| [[F-23 Events During]] | ⬜ To do | [[S-53 Events During Story\|Story]] | [[FR-23 Events During Frontend Requirements\|Req.]] | [[BD-23 Events During Backend Delivery\|Delivery]] · [[BI-26 Events During Backend Integration\|Integration]] | [[FD-27 Events During Frontend Delivery\|Delivery]] | [[Events During QA Backend\|Backend]] · [[Events During QA Frontend\|Frontend]] |
| [[F-24 Exhibitor]] | 🟡 Partial | [[S-59 Exhibitor Story\|Story]] | [[FR-24 Exhibitor Frontend Requirements\|Req.]] | [[BD-24 Exhibitor Backend Delivery\|Delivery]] · [[BI-27 Exhibitor Backend Integration\|Integration]] | [[FD-28 Exhibitor Frontend Delivery\|Delivery]] | [[Exhibitor QA Backend\|Backend]] · [[QF-12 Exhibitor QA Frontend\|Frontend]] |
| [[F-25 Post-Event]] | ⬜ To do | [[S-62 Post-Event Story\|Story]] | [[FR-25 Post-Event Frontend Requirements\|Req.]] | [[BD-25 Post-Event Backend Delivery\|Delivery]] · [[BI-28 Post-Event Backend Integration\|Integration]] | [[FD-29 Post-Event Frontend Delivery\|Delivery]] | [[QB-25 Post-Event QA Backend\|Backend]] · [[Post-Event QA Frontend\|Frontend]] |

## Cross-cutting rules

- Every visibility decision goes through `RingAccessService` ([[Ring Access Model]]).
- Conventions: [[API Conventions]] · [[Architecture]] · [[Frontend Contract]].

## Log

- 2026-10-18 · created when the vault moved to layers
