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
| [[F-42 Operator Panel]] | 🟡 In progress | [[S-117 Operator Panel Story\|Story]] | [[Operator Panel Frontend Requirements\|Req.]] | [[Operator Panel Backend Delivery\|Delivery]] · [[Operator Panel Backend Integration\|Integration]] | [[Operator Panel Frontend Delivery\|Delivery]] | [[Operator Panel QA Backend\|Backend]] · [[Operator Panel QA Frontend\|Frontend]] |

[[F-42 Operator Panel]] is the **Admin Console**, moved here from [[M-08 Platform & Cross-cutting Module]] (decided by Omar Fostok 2026-11-30). Next, in the order the product needs it:

- **Organizer Workspace**: not written yet. An approved company creates its events and runs them; it builds on the approval the Admin Console gives.

## Product rules

- The Admin Console is for Social Pin staff only; the Organizer Workspace only for a company that staff have approved.

## Cross-cutting rules

- Conventions: [[API Conventions]] · [[Architecture]] · [[Frontend Contract]].

## Log

- 2026-11-30 · created on Omar Fostok's word, after the `modules[]` entry (`09b60ee6`); M-10, since M-09 stays retired. [[F-42 Operator Panel]] moves in next, by `/admin`.
- 2026-11-30 · [[F-42 Operator Panel]] moved in from [[M-08 Platform & Cross-cutting Module]], with [[S-117 Operator Panel Story]]; the name and the code kept · `/admin`
