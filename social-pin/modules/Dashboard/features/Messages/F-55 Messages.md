---
id: F-55
type: feature
module: dashboard
feature: messages
screens: []
owner: "khaled"
depends: ["F-48 Attendees", "F-39 Notifications"]
affects: []
related: ["F-52 Event Settings & Templates", "F-59 Feedback & Certificates", "F-45 Organizer Account & Team"]
created: 2026-12-09
updated: 2026-12-09
tags: [feature, module/dashboard]
---

# Messages

**Backend:** not started · **Priority:** — · **Release:** — · **Deadline:** — · **Module:** [[M-10 Dashboard Module|Dashboard]] (Organizer Workspace)

**Layers:** [[Messages Story|Story]] · [[Messages Frontend Requirements|Frontend Requirements]] · [[Messages Backend Delivery|Backend Delivery]] · [[Messages Backend Integration|Backend Integration]] · [[Messages Frontend Delivery|Frontend Delivery]] · [[Messages QA Backend|QA Backend]] · [[Messages QA Frontend|QA Frontend]]

Everything an event sends to people. The organizer edits the automatic messages (confirmation, pending approval, waitlist, declined), schedules reminders before the event (a week, a day, an hour), sends an announcement to everyone or to a group (a ticket level, checked in, not checked in), and schedules a thank-you with the survey link after the event. When the date, time or venue changes, registered people are told automatically. Today the event sends nothing.

## Design reference

No prototype screens exist for the Dashboard (decided by Omar Fostok 2026-11-30); the screens are still to be designed. The model it comes from: the [Dynamic Event Model](https://claude.ai/artifact/JfTt7pma6voGDGBNiLt8yU#modules) research (2026-12-07).

## Product rules

- On in every template. For an open event it reaches the people who tapped "I'm interested".
- Messaging everyone is a sensitive action, granted apart from the module ([[F-45 Organizer Account & Team]]).
- A change of date, time or venue always notifies registered people; the organizer cannot turn that off.

## Decisions

- None yet. Open in the research: which channels Messages may use (push, email, text), with what limits and opt-outs.

## Related

- [[F-39 Notifications]] — the delivery the messages go through.
- [[F-48 Attendees]] — who receives them, and the groups.
- [[F-52 Event Settings & Templates]] — tightening access sends a notice from here.
- [[F-59 Feedback & Certificates]] — the follow-up carries the survey link.
- [[F-45 Organizer Account & Team]] — who may message everyone.

Project context: [[Ring Access Model]] · [[Architecture]] · [[API Conventions]] · [[Spec Map]]

## Log

- 2026-12-09 · created on khaled's word, from the Dynamic Event Model research
