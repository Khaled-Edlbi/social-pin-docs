---
id: F-55
type: feature
module: dashboard
feature: messages
release: mvp
screens: []
owner: "khaled"
depends: ["F-48 Attendees", "F-39 Notifications", "F-32 Code Delivery"]
affects: []
related: ["F-52 Event Settings & Templates", "F-59 Feedback & Certificates", "F-45 Organizer Account & Team"]
created: 2026-12-09
updated: 2026-12-22
tags: [feature, module/dashboard, release/mvp]
---

# Messages

**Backend:** in progress · **Priority:** — · **Release:** MVP · **Deadline:** — · **Module:** [[M-10 Dashboard Module|Dashboard]] (Organizer Workspace)

**Layers:** [[S-128 Messages Story|Story]] · [[FR-54 Messages Frontend Requirements|Frontend Requirements]] · [[BD-55 Messages Backend Delivery|Backend Delivery]] · [[Messages Backend Integration|Backend Integration]] · [[Messages Frontend Delivery|Frontend Delivery]] · [[Messages QA Backend|QA Backend]] · [[Messages QA Frontend|QA Frontend]]

Everything an event sends to people, **by email only** ([[D-71 Event messages go by email only]]): no push, no text messages. By default the event sends the **confirmation** and **reminders one day and one hour before** it opens; the organizer can change the reminders, edit the automatic messages (confirmation, pending approval, waitlist, declined), **send emails** to everyone or to a group (a ticket level, checked in, not checked in) and schedule a thank-you after the event. When the date, time or venue changes, registered people are told automatically. Reminders go only before the opening, so an event with no end date gets none after it ([[D-68 An event may have no end date]]). Today the event sends nothing.

## Design reference

No prototype screens exist for the Dashboard (decided by Omar Fostok 2026-11-30); the screens are still to be designed. The model it comes from: the [Dynamic Event Model](https://claude.ai/artifact/JfTt7pma6voGDGBNiLt8yU#modules) research (2026-12-07).

## Product rules

- On in every event. For an open event it reaches the people who tapped "I'm interested".
- Email is the only channel.
- Reminders, the thank-you and organizer emails carry an unsubscribe link.
- The confirmation and a change of date, time or venue always go; the organizer cannot turn the change notice off.
- Organizer emails are limited: at most one a day before the event, three a day during it, and one a day for an event with no end date.
- Who may email everyone follows the three team roles ([[D-75 Three team roles across all company events]]); "messaging everyone" as a separately granted action comes with roles built from modules ([[F-45 Organizer Account & Team]]).

## Decisions

- [[ND-71 Message channels and limits]] → [[D-71 Event messages go by email only]] (decided 2026-12-22): email only; confirmation and reminders a day and an hour before by default; unsubscribe on reminders, the thank-you and organizer emails; organizer emails limited to one a day before, three a day during, one a day with no end date.
- [[ND-68 Events with no end date]] → [[D-68 An event may have no end date]] (decided 2026-12-22): reminders only before the opening.

## Related

- [[F-32 Code Delivery]] — the email sending messages depend on: every event email goes out through it.
- [[F-39 Notifications]] — the app's push notifications; event messages do not use them.
- [[F-48 Attendees]] — who receives them, and the groups.
- [[F-52 Event Settings & Templates]] — tightening access sends a notice from here.
- [[F-59 Feedback & Certificates]] — later: the thank-you will carry its survey link.
- [[F-45 Organizer Account & Team]] — who may message everyone.

Project context: [[Ring Access Model]] · [[Architecture]] · [[API Conventions]] · [[Spec Map]]

## Log

- 2026-12-09 · created on khaled's word, from the Dynamic Event Model research
- 2026-12-22 · business side rewritten to match D-71, D-68 and D-75 on Omar Fostok's word: email only; default reminders a day and an hour before; unsubscribe link; daily limits on organizer emails; who may email everyone follows the three roles
- 2026-12-22 · depends on [[F-32 Code Delivery]] on Omar Fostok's word: messages need email sending · `/owner`
