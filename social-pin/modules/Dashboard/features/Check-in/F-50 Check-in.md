---
id: F-50
type: feature
module: dashboard
feature: check-in
release: mvp
screens: []
owner: "Omar Fostok"
depends: ["F-48 Attendees", "F-23 Events During"]
affects: ["F-51 Event Analytics & Reports"]
related: ["F-45 Organizer Account & Team"]
created: 2026-11-30
updated: 2026-12-28
tags: [feature, module/dashboard, release/mvp]
---

# Check-in

**Backend:** in progress: S1, S2, S3, S10 and S11 on `main` 2026-12-28 ([[BD-50 Check-in Backend Delivery|BD-50]], [[BI-33 Check-in Backend Integration|BI-33]]); entry control, walk-ins, the headcount and the exit scan pending · **Priority:** — · **Release:** MVP · **Deadline:** — · **Module:** [[M-10 Dashboard Module|Dashboard]] (Organizer Workspace)

**Layers:** [[S-124 Check-in Story|Story]] · [[FR-50 Check-in Frontend Requirements|Frontend Requirements]] · [[BD-50 Check-in Backend Delivery|Backend Delivery]] · [[BI-33 Check-in Backend Integration|Backend Integration]] · [[Check-in Frontend Delivery|Frontend Delivery]] · [[Check-in QA Backend|QA Backend]] · [[Check-in QA Frontend|QA Frontend]]

At the door, the organizer's door scanners scan each attendee's event pass, the 60-second rotating code the app shows ([[F-23 Events During]], s56), and let them in. The organizer watches live counts of who has arrived.

## Design reference

No prototype screens exist for the Dashboard (decided by Omar Fostok 2026-11-30); the screens are still to be designed. The pass being scanned: [[F-23 Events During]] (s56).

## Product rules

- The door scanner role, given in [[F-45 Organizer Account & Team]], is what lets a team member scan.
- The pass is the attendee's 60-second rotating code; an old code does not let anyone in.

## Decisions

- [[ND-43 What an organizer sees of attendees]] → [[D-43 An organizer sees only what the attendee gave at registration]] (decided 2026-11-30): the door sees the ticket and the check-in, nothing of the profile.

## Related

- [[F-48 Attendees]] — the attendee checked in, and the check-in shown on the list.
- [[F-23 Events During]] — the event pass with its rotating code.
- [[F-45 Organizer Account & Team]] — the door scanner role.
- [[F-51 Event Analytics & Reports]] — attendance built on the check-ins.

Project context: [[Ring Access Model]] · [[Architecture]] · [[API Conventions]] · [[Spec Map]]

## Log

- 2026-11-30 · created on Omar Fostok's word, with the Dashboard's Organizer Workspace features
