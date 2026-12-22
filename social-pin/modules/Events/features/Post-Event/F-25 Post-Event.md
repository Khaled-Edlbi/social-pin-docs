---
id: F-25
type: feature
module: events
feature: post-event
screens: [s62]
related: ["F-12 View As & Pin Views"]
created: 2026-10-15
updated: 2026-12-03
tags: [feature, module/events]
---

# Post-Event

> ⚠ Affected by [[D-68 An event may have no end date]] (2026-12-22): when an event with no end date closes, the app asks each person to keep, merge or let go of their Event Ring

**Backend:** Done (`main` `b0a41db`, 2026-12-03: the recap's summary, the event's follow-ups and the disposition; see [[BI-28 Post-Event Backend Integration|BI-28]]) · **Module:** [[M-05 Events Module|Events]]

**Layers:** [[S-62 Post-Event Story|Story]] · [[FR-25 Post-Event Frontend Requirements|Frontend Requirements]] · [[BD-25 Post-Event Backend Delivery|Backend Delivery]] · [[BI-28 Post-Event Backend Integration|Backend Integration]] · [[FD-29 Post-Event Frontend Delivery|Frontend Delivery]] · [[QB-25 Post-Event QA Backend|QA Backend]] · [[Post-Event QA Frontend|QA Frontend]]

Summary stats (connections, meetings, scans) and follow-up suggestions (s62). The keep / merge / expire choice for the Event Ring already exists.

**Organizer's side:** in [[M-10 Dashboard Module]] since 2026-11-30 (decided by Omar Fostok): the organizer's post-event report in [[F-51 Event Analytics & Reports]]. This card keeps the app's side.

## Design reference

| Screen | Name | Note |
|---|---|---|
| [[Screen Index#s62|s62]] | Post-event summary | Keep / merge / expire done |

Wireframe brief sections: [[Wireframe Brief#Post-event|§8.5 Post-event]]

Prototype: `socialPin-design/.proto2.json` (screen ids above), click-through map in [[Navigation Map]], see [[Design Reference]].

## Work

One story per feature (since 2026-10-27): all of this feature's work is in [[S-62 Post-Event Story]]. The tasks merged into it on 2026-10-27:

| Was | Title | Status then | Priority | Now in the story |
|---|---|---|---|---|
| T-050 | Post-event summary and follow-ups | Blocked | high | S6 |

### Log of the merged tasks

- T-050 · 2026-10-15 · created from the backend vs design comparison ([[Status Report 2026-10-15]])
- T-050 · 2026-10-18 · created as the backend half of T-050
- T-050 · 2026-10-18 · created as the frontend half of T-050

## Decisions

- [[ND-45 Who owns the Event Ring]] → [[D-45 Each attendee owns their own Event Ring]] (decided 2026-11-30): keep, merge or let go are the attendee's alone, as the Ring's owner ([[S-62 Post-Event Story|S-62]] S3).
- [[ND-51 What an exhibitor sees of the people at their booth]] → [[D-51 A lead is someone who connected or met]] (decided 2026-11-30): the exhibitor's recap counts leads as only who connected or met (S-62 S5).

## Related

- [[F-11 Rings]]
- [[F-23 Events During]]
- [[F-14 Connections]]
- [[F-18 Badge & QR]]
- [[F-36 Gemma AI]]

Project context: [[Ring Access Model]] · [[Architecture]] · [[API Conventions]] · [[Spec Map]]
