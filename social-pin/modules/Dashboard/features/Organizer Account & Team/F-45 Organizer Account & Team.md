---
id: F-45
type: feature
module: dashboard
feature: organizer-account
release: mvp
screens: []
owner: "Omar Fostok"
depends: ["F-15 Companies", "F-44 Organizers & Events Oversight"]
affects: ["F-46 Event Setup & Publishing", "F-50 Check-in"]
related: []
created: 2026-11-30
updated: 2026-12-22
tags: [feature, module/dashboard, release/mvp]
---

# Organizer Account & Team

**Backend:** S3–S6 on `main` 2026-12-05 ([[BD-45 Organizer Account & Team Backend Delivery|BD-45]], [[BI-29 Organizer Account & Team Backend Integration|BI-29]]); last here, the events count and the scanner role pending · **Priority:** — · **Release:** MVP · **Deadline:** — · **Module:** [[M-10 Dashboard Module|Dashboard]] (Organizer Workspace)

**Layers:** [[S-119 Organizer Account & Team Story|Story]] · [[FR-45 Organizer Account & Team Frontend Requirements|Frontend Requirements]] · [[BD-45 Organizer Account & Team Backend Delivery|Backend Delivery]] · [[BI-29 Organizer Account & Team Backend Integration|Backend Integration]] · [[Organizer Account & Team Frontend Delivery|Frontend Delivery]] · [[Organizer Account & Team QA Backend|QA Backend]] · [[Organizer Account & Team QA Frontend|QA Frontend]]

The way into the Organizer Workspace. A company owner turns on "Organize events" for their company and signs in to the Dashboard with the same Social Pin account they use in the app; there is no second account. The company's team is then given roles for its events: **owner**, **staff** and **door scanner**. Every other Organizer Workspace feature works inside this company and these roles.

## Design reference

No prototype screens exist for the Dashboard (decided by Omar Fostok 2026-11-30); the screens are still to be designed.

## Product rules

- One account: the Dashboard signs in with the person's Social Pin account.
- A company organizes only once staff have approved it ([[F-44 Organizers & Events Oversight]]).
- The team's roles are owner, staff and door scanner; the door scanner role is defined here and used at the door ([[F-50 Check-in]]).

## Decisions

- [[ND-42 Who may organize events]] → [[D-42 An organizer is an approved company]] (decided 2026-11-30): "Organize events" is turned on for an existing company; no separate organizer account.
- [[ND-76 Licences in the first release]] → [[D-76 Licences come later]] (decided 2026-12-22): replaced the same day by D-78.
- [[ND-78 Revisit licences in the first release]] → [[D-78 Licences in the first release]] (decided 2026-12-22): licences in the first release ([[F-62 Licences]]); asking to organize becomes asking for a licence with a plan and business details; drafts at once, publishing and payouts after staff verify the business.

## Related

- [[F-15 Companies]] — the company that turns on "Organize events" and whose team gets the roles.
- [[F-44 Organizers & Events Oversight]] — the approval this waits on.
- [[F-46 Event Setup & Publishing]] — the first thing the team does once in.
- [[F-50 Check-in]] — where the door scanner role is used.

Project context: [[Ring Access Model]] · [[Architecture]] · [[API Conventions]] · [[Spec Map]]

## Log

- 2026-11-30 · created on Omar Fostok's word, with the Dashboard's Organizer Workspace features
