---
id: F-54
type: feature
module: dashboard
feature: promotion
release: later
screens: []
owner: "khaled"
depends: ["F-47 Tickets & Registration"]
affects: ["F-51 Event Analytics & Reports"]
related: ["F-53 Event Page & Sharing", "F-27 Payments & Orders"]
created: 2026-12-09
updated: 2026-12-22
tags: [feature, module/dashboard, release/later]
---

# Promotion

**Backend:** not started · **Priority:** — · **Release:** Later · **Deadline:** — · **Module:** [[M-10 Dashboard Module|Dashboard]] (Organizer Workspace)

**Layers:** [[Promotion Story|Story]] · [[Promotion Frontend Requirements|Frontend Requirements]] · [[Promotion Backend Delivery|Backend Delivery]] · [[Promotion Backend Integration|Backend Integration]] · [[Promotion Frontend Delivery|Frontend Delivery]] · [[Promotion QA Backend|QA Backend]] · [[Promotion QA Frontend|QA Frontend]]

Tools to bring people to an event and see what worked. The organizer creates promo codes (a percentage or a fixed discount, with a limit and an end date), makes a tracking link per channel and sees registrations by source, gives each attendee a referral link and sees who brought how many, and lowers the price automatically from a number of seats (group discount). Today the only way to bring people is to invite them by Pin name ([[F-48 Attendees]]).

## Design reference

No prototype screens exist for the Dashboard (decided by Omar Fostok 2026-11-30); the screens are still to be designed. The model it comes from: the [Dynamic Event Model](https://claude.ai/artifact/JfTt7pma6voGDGBNiLt8yU#modules) research (2026-12-07).

## Product rules

- On by default for paid, public events; the organizer can switch it on for any event.
- Sources and referrals are counts: the organizer never sees which person came through which link.
- A discount applies through the same checkout as tickets, simulated until Stripe is connected ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]).

## Decisions

- None yet.

## Related

- [[F-47 Tickets & Registration]] — codes and discounts apply to its levels.
- [[F-27 Payments & Orders]] — the checkout that applies them.
- [[F-53 Event Page & Sharing]] — tracking links point to the event page.
- [[F-51 Event Analytics & Reports]] — registrations by source.

Project context: [[Ring Access Model]] · [[Architecture]] · [[API Conventions]] · [[Spec Map]]

## Log

- 2026-12-09 · created on khaled's word, from the Dynamic Event Model research
