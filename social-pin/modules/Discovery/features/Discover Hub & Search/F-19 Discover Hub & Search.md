---
id: F-19
type: feature
module: discovery
feature: discover-hub
release: mvp
screens: [s38]
owner: "Omar Fostok"
created: 2026-10-15
updated: 2026-11-23
tags: [feature, module/discovery, release/mvp]
---

# Discover Hub & Search

**Backend:** ✅ Done · the exact-name lookup (`GET /views/pin/:pinName`), the search by part of a Pin name (`GET /search/pin-names`) with its per-person limit, and "Let people find me by Pin name" (`findableByPinName` on `/users/me`) are on `main` since 2026-11-23 ([[BD-19 Discover Hub & Search Backend Delivery]], D-41); Gemma and contact matching later (D-37) · **Release:** MVP · **Module:** [[M-04 Discovery Module|Discovery]]

**Layers:** [[S-42 Discover Hub & Search Story|Story]] · [[FR-19 Discover Hub & Search Frontend Requirements|Frontend Requirements]] · [[BD-19 Discover Hub & Search Backend Delivery|Backend Delivery]] · [[BI-19 Discover Hub & Search Backend Integration|Backend Integration]] · [[FD-18 Discover Hub & Search Frontend Delivery|Frontend Delivery]] · [[QB-18 Discover Hub & Search QA Backend|QA Backend]] · [[QF-06 Discover Hub & Search QA Frontend|QA Frontend]]

Discover tab (s38): search by `!pinname`, recent searches, entry points to People, Events, Companies, Exhibitors, PinCast, import contacts.

**In the MVP** (moved into the MVP on 2026-11-11 by Omar Fostok): opening a Pin by its exact Pin name, "This Pin isn't available to you" under the field when it can't be opened, and recent searches kept on the phone. Searching by name, Gemma queries, matching imported contacts and a business Pin opening its company screen come later.

## Design reference

| Screen | Name | Note |
|---|---|---|
| [[Screen Index#s38|s38]] | Discover hub |  |

Wireframe brief sections: [[Wireframe Brief#Discover hub|§6.1 Discover hub]], [[Wireframe Brief#Contacts & Devices|§6.4 Contacts & Devices]]

Prototype: `socialPin-design/.proto2.json` (screen ids above), click-through map in [[Navigation Map]], see [[Design Reference]].

## Work

One story per feature (since 2026-10-27): all of this feature's work is in [[S-42 Discover Hub & Search Story]]. The tasks merged into it on 2026-10-27:

| Was | Title | Status then | Priority | Now in the story |
|---|---|---|---|---|
| T-030 | Discover search by !pinname and recent searches | To do | high | S6 |
| T-031 | Import contacts | Needs a decision | medium | S7 |

### Log of the merged tasks

- T-030 · 2026-10-15 · created from the backend vs design comparison ([[Status Report 2026-10-15]])
- T-030 · 2026-10-18 · created as the backend half of T-030
- T-030 · 2026-10-18 · created as the frontend half of T-030
- T-031 · 2026-10-15 · created from the backend vs design comparison ([[Status Report 2026-10-15]])
- T-031 · 2026-10-18 · created as the backend half of T-031
- T-031 · 2026-10-18 · created as the frontend half of T-031

## Decisions

- [[ND-62 A stranger opening the Core Ring]] — decided, a stranger found in search may open the Core Ring when the owner's switch is on; amends rule 3 of D-41 ([[D-62 Signed-in people may open a stranger's Core Ring|D-62]]); S-42 part to come

## Related

- [[F-12 View As & Pin Views]]
- [[F-20 PinCast & Nearby]]
- [[F-14 Connections]]
- [[F-36 Gemma AI]]

Project context: [[Ring Access Model]] · [[Architecture]] · [[API Conventions]] · [[Spec Map]]
