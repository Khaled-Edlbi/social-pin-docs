---
id: F-49
type: feature
module: dashboard
feature: exhibitors-booths
release: mvp
screens: []
owner: "Omar Fostok"
depends: ["F-46 Event Setup & Publishing", "F-24 Exhibitor"]
affects: ["F-51 Event Analytics & Reports"]
related: ["F-23 Events During", "F-15 Companies"]
created: 2026-11-30
updated: 2026-12-22
tags: [feature, module/dashboard, release/mvp]
---

# Exhibitors & Booths

**Backend:** not started · **Priority:** — · **Release:** MVP · **Deadline:** — · **Module:** [[M-10 Dashboard Module|Dashboard]] (Organizer Workspace)

**Layers:** [[S-123 Exhibitors & Booths Story|Story]] · [[FR-49 Exhibitors & Booths Frontend Requirements|Frontend Requirements]] · [[BD-49 Exhibitors & Booths Backend Delivery|Backend Delivery]] · [[Exhibitors & Booths Backend Integration|Backend Integration]] · [[Exhibitors & Booths Frontend Delivery|Frontend Delivery]] · [[Exhibitors & Booths QA Backend|QA Backend]] · [[Exhibitors & Booths QA Frontend|QA Frontend]]

The organizer brings exhibitors to an event: invites exhibitor companies, assigns their booths, draws the floor map, approves what each exhibitor puts in the catalogue, and sets up the lounges. The exhibitor's own tools stay in [[F-24 Exhibitor]], and what visitors see during the event (the exhibitors list, the floor map, the catalogue) in [[F-23 Events During]]; this is the organizer's side of both.

## Design reference

No prototype screens exist for the Dashboard (decided by Omar Fostok 2026-11-30); the screens are still to be designed. What the app shows: [[F-23 Events During]] (s54, s55 exhibitors, s57 floor map and booths, s58 catalogue), [[F-24 Exhibitor]] (s63 to s65).

## Product rules

- An exhibitor's catalogue is shown in the app only once the organizer has approved it.

## Decisions

- [[ND-52 What an exhibitor's stand team gets]] → [[D-52 Each stand team member gets their own Event Ring and pass]] (decided 2026-11-30): each stand team member is registered as an exhibitor of the event, with their own Event Ring and pass ("Exhibitor · {company}"), no ticket bought.
- [[ND-51 What an exhibitor sees of the people at their booth]] → [[D-51 A lead is someone who connected or met]] (decided 2026-11-30): a lead is only someone who connected or met; everything else is a count.

## Related

- [[F-46 Event Setup & Publishing]] — the event the exhibitors take part in.
- [[F-24 Exhibitor]] — the exhibitor's side: its business Ring, stand team and booth analytics; its organizer touchpoints (invitation, booth) are here now.
- [[F-23 Events During]] — the app's exhibitors list, floor map, catalogue and lounges show what is set up here.
- [[F-15 Companies]] — exhibitors are companies.
- [[F-51 Event Analytics & Reports]] — leads per exhibitor.

Project context: [[Ring Access Model]] · [[Architecture]] · [[API Conventions]] · [[Spec Map]]

## Log

- 2026-11-30 · created on Omar Fostok's word, with the Dashboard's Organizer Workspace features
