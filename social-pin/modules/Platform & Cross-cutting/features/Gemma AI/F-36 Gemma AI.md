---
id: F-36
type: feature
module: platform
feature: gemma
screens: [s13, s60]
owner: "omar"
created: 2026-10-15
updated: 2026-12-27
tags: [feature, module/platform]
---

# Gemma AI

**Backend:** TODO · **Module:** [[M-08 Platform & Cross-cutting Module|Platform & Cross-cutting]]

**Layers:** [[S-89 Gemma AI Story|Story]] · [[FR-36 Gemma AI Frontend Requirements|Frontend Requirements]] · [[BD-36 Gemma AI Backend Delivery|Backend Delivery]] · [[Gemma AI Backend Integration|Backend Integration]] · [[Gemma AI Frontend Delivery|Frontend Delivery]] · [[Gemma AI QA Backend|QA Backend]] · [[Gemma AI QA Frontend|QA Frontend]]

The cross-cutting assistant: assistant sheet (s13), Smart Match (s60), and suggestions everywhere (Pin name, Ring name, which Ring on accept, bio rewrite, meeting agenda).

## Product rules

- Smart Match at events is for every attendee, not only Pro (decided by Omar Fostok 2026-12-27, as [[S-53 Events During Story|S-53 S6]]).
- Smart Match uses the registration form's industry (one choice from a fixed app-wide list) and goal (several choices); only Smart Match sees them ([[D-69 One registration form for every event|D-69]]).
- Gemma never sends meeting requests by itself in the first release: automatic meeting requests are later (decided by Omar Fostok 2026-12-27).

## Design reference

| Screen | Name | Note |
|---|---|---|
| [[Screen Index#s13|s13]] | Gemma sheet |  |
| [[Screen Index#s60|s60]] | Smart Match |  |

Wireframe brief sections: [[Wireframe Brief#Smart Match|§8.4 Smart Match]], [[Wireframe Brief#Gemma|§13 Gemma]]

Prototype: `socialPin-design/.proto2.json` (screen ids above), click-through map in [[Navigation Map]], see [[Design Reference]].

## Work

One story per feature (since 2026-10-27): all of this feature's work is in [[S-89 Gemma AI Story]]. The tasks merged into it on 2026-10-27:

| Was | Title | Status then | Priority | Now in the story |
|---|---|---|---|---|
| T-051 | Gemma assistant sheet and suggestions | Needs a decision | medium | S7 |
| T-052 | Smart Match | Blocked | medium | S8 |

### Log of the merged tasks

- T-051 · 2026-10-15 · created from the backend vs design comparison ([[Status Report 2026-10-15]])
- T-051 · 2026-10-18 · created as the backend half of T-051
- T-051 · 2026-10-18 · created as the frontend half of T-051
- T-052 · 2026-10-15 · created from the backend vs design comparison ([[Status Report 2026-10-15]])
- T-052 · 2026-10-18 · created as the backend half of T-052
- T-052 · 2026-10-18 · created as the frontend half of T-052

## Decisions

- [[ND-06 Pin name rules]] — decided, yearly rename, old name freed, case-insensitive; suggestions only from the person's own name ([[D-06 Yearly rename, old name freed, case-insensitive|D-06]])

## Related

- [[F-14 Connections]]
- [[F-26 Meetings]]
- [[F-37 Interests]]
- [[F-28 Subscription (Free vs Pro)]]
- [[F-08 Ring Access Engine]]
- [[F-30 Audit Log]]

Project context: [[Ring Access Model]] · [[Architecture]] · [[API Conventions]] · [[Spec Map]]
