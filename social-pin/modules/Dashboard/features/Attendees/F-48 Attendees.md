---
id: F-48
type: feature
module: dashboard
feature: attendees
release: mvp
screens: []
owner: "khaled"
depends: ["F-47 Tickets & Registration"]
affects: ["F-50 Check-in", "F-51 Event Analytics & Reports"]
related: ["F-27 Payments & Orders"]
created: 2026-11-30
updated: 2026-12-22
tags: [feature, module/dashboard, release/mvp]
---

# Attendees

**Backend:** not started · **Priority:** — · **Release:** MVP · **Deadline:** — · **Module:** [[M-10 Dashboard Module|Dashboard]] (Organizer Workspace)

**Layers:** [[S-122 Attendees Story|Story]] · [[FR-48 Attendees Frontend Requirements|Frontend Requirements]] · [[BD-48 Attendees Backend Delivery|Backend Delivery]] · [[Attendees Backend Integration|Backend Integration]] · [[Attendees Frontend Delivery|Frontend Delivery]] · [[Attendees QA Backend|QA Backend]] · [[Attendees QA Frontend|QA Frontend]]

The organizer's list of the people coming to an event. Each attendee shows only what they gave at registration, their payment status and whether they have checked in. From here the organizer gives free tickets and sends invitations, refunds a ticket, and exports the list.

## Design reference

No prototype screens exist for the Dashboard (decided by Omar Fostok 2026-11-30); the screens are still to be designed.

## Product rules

- The organizer sees only what an attendee gave at registration, their payment status and their check-in; nothing else of their Social Pin profile or Rings.
- The export carries the same, and nothing more.

## Decisions

- [[ND-43 What an organizer sees of attendees]] → [[D-43 An organizer sees only what the attendee gave at registration]] (decided 2026-11-30): name, email, ticket, the event's questions, payment and check-in status; never the profile, Rings, connections or other events.
- [[ND-54 Refund rules for paid tickets]] (raised 2026-12-04 from [[S-122 Attendees Story]]) → [[D-54 The organizer refunds in full until the event starts]] (decided 2026-12-04 by khaled, option 1): the organizer refunds a paid order in full until the event starts; a take-down refunds every paid order in full, automatically; simulated and marked so until Stripe is connected.

## Related

- [[F-47 Tickets & Registration]] — the tickets and the registration questions the list comes from.
- [[F-27 Payments & Orders]] — the payment status and refunds.
- [[F-50 Check-in]] — the check-in shown on each attendee.
- [[F-51 Event Analytics & Reports]] — the counts built on this list.

Project context: [[Ring Access Model]] · [[Architecture]] · [[API Conventions]] · [[Spec Map]]

## Log

- 2026-11-30 · created on Omar Fostok's word, with the Dashboard's Organizer Workspace features
