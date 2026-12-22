---
id: F-44
type: feature
module: dashboard
feature: organizers-oversight
release: mvp
screens: []
owner: "Omar Fostok"
depends: ["F-42 Operator Panel", "F-15 Companies"]
affects: ["F-45 Organizer Account & Team"]
related: ["F-46 Event Setup & Publishing"]
created: 2026-11-30
updated: 2026-12-22
tags: [feature, module/dashboard, release/mvp]
---

# Organizers & Events Oversight

> ⚠ Affected by [[D-54 The organizer refunds in full until the event starts]] (2026-12-04): a take-down refunds every paid order in full, automatically (simulated until Stripe). For /pm: the Decisions list

**Backend:** not started · **Priority:** — · **Release:** MVP · **Deadline:** — · **Module:** [[M-10 Dashboard Module|Dashboard]] (Admin Console)

**Layers:** [[S-118 Organizers & Events Oversight Story|Story]] · [[FR-44 Organizers & Events Oversight Frontend Requirements|Frontend Requirements]] · [[BD-44 Organizers & Events Oversight Backend Delivery|Backend Delivery]] · [[Organizers & Events Oversight Backend Integration|Backend Integration]] · [[Organizers & Events Oversight Frontend Delivery|Frontend Delivery]] · [[Organizers & Events Oversight QA Backend|QA Backend]] · [[Organizers & Events Oversight QA Frontend|QA Frontend]]

Social Pin staff, in the Admin Console, decide which companies may organize events and keep watch over the events that run. A company asks to organize; staff approve or decline the request, or make a company an organizer directly without a request. Staff can also pause any event or take it down. It sits beside [[F-42 Operator Panel]] (accounts, roles, audit, stats) as the Admin Console's events side, and nothing an organizer does in the Organizer Workspace starts before this approval.

## Design reference

No prototype screens exist for the Dashboard (decided by Omar Fostok 2026-11-30); the screens are still to be designed.

## Product rules

- Only Social Pin staff approve, decline or make a company an organizer; a company cannot make itself one.
- Staff may pause or take down any event, whoever organizes it.

## Decisions

- [[ND-42 Who may organize events]] → [[D-42 An organizer is an approved company]] (decided 2026-11-30): an organizer is a company a super admin approved, on its request or directly.
- [[ND-76 Licences in the first release]] → [[D-76 Licences come later]] (decided 2026-12-22): replaced the same day by D-78.
- [[ND-78 Revisit licences in the first release]] → [[D-78 Licences in the first release]] (decided 2026-12-22): the licence replaces the approval of a company; the super admin verifies the business and grants the licence by hand, with a reason kept in the audit trail ([[F-62 Licences]]).

## Related

- [[F-42 Operator Panel]] — the Admin Console's staff, roles and audit; this feature is staff work in the same console.
- [[F-15 Companies]] — the company that asks to organize is a Social Pin company.
- [[F-45 Organizer Account & Team]] — the company's side of the request; it waits on the approval given here.
- [[F-46 Event Setup & Publishing]] — the events staff pause or take down.

Project context: [[Ring Access Model]] · [[Architecture]] · [[API Conventions]] · [[Spec Map]]

## Log

- 2026-11-30 · created on Omar Fostok's word, with the Dashboard's Organizer Workspace features F-45 to F-51
- 2026-12-22 · release mvp on Omar Fostok's word: staff must approve a company before it can create events · `/owner`
