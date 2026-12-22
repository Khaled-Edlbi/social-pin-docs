---
id: F-59
type: feature
module: dashboard
feature: feedback-certificates
release: later
screens: []
owner: "khaled"
depends: ["F-50 Check-in", "F-25 Post-Event"]
affects: ["F-51 Event Analytics & Reports"]
related: ["F-55 Messages", "F-46 Event Setup & Publishing", "F-53 Event Page & Sharing"]
created: 2026-12-09
updated: 2026-12-22
tags: [feature, module/dashboard, release/later]
---

# Feedback & Certificates

**Backend:** not started · **Priority:** — · **Release:** Later · **Deadline:** — · **Module:** [[M-10 Dashboard Module|Dashboard]] (Organizer Workspace)

**Layers:** [[Feedback & Certificates Story|Story]] · [[Feedback & Certificates Frontend Requirements|Frontend Requirements]] · [[Feedback & Certificates Backend Delivery|Backend Delivery]] · [[Feedback & Certificates Backend Integration|Backend Integration]] · [[Feedback & Certificates Frontend Delivery|Frontend Delivery]] · [[Feedback & Certificates QA Backend|QA Backend]] · [[Feedback & Certificates QA Frontend|QA Frontend]]

What happens after the event ends, for the people who came. The organizer sends an event survey and per-session ratings and reads the results as counts and averages, issues certificates of attendance to people who checked in or attended set sessions, and turns the event page into a recap with photos, slides and recordings. Today the organizer has only the final report ([[F-51 Event Analytics & Reports]]); the attendee's own summary is the app's ([[F-25 Post-Event]]).

## Design reference

No prototype screens exist for the Dashboard (decided by Omar Fostok 2026-11-30); the screens are still to be designed. The model it comes from: the [Dynamic Event Model](https://claude.ai/artifact/JfTt7pma6voGDGBNiLt8yU#modules) research (2026-12-07).

## Product rules

- On by default for workshops, conferences and online events; the organizer can switch it on for any event.
- Survey results are counts and averages, never one person's answers.
- A certificate needs check-in or join tracking ([[F-50 Check-in]]).

## Decisions

- None yet.

## Related

- [[F-50 Check-in]] — who attended, for certificates.
- [[F-25 Post-Event]] — the attendee's summary in the app.
- [[F-55 Messages]] — the follow-up message carries the survey.
- [[F-53 Event Page & Sharing]] — the page becomes the recap.
- [[F-51 Event Analytics & Reports]] — survey figures beside the report.

Project context: [[Ring Access Model]] · [[Architecture]] · [[API Conventions]] · [[Spec Map]]

## Log

- 2026-12-09 · created on khaled's word, from the Dynamic Event Model research
