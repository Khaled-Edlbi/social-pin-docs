---
id: F-15
type: feature
module: shared-rings
feature: companies
priority: critical
release: mvp
screens: [s72, s73]
owner: "omar"
related: ["F-09 Ring Members", "D-42 An organizer is an approved company", "D-78 Licences in the first release", "F-62 Licences"]
created: 2026-10-15
updated: 2026-12-22
tags: [feature, module/shared-rings, priority/critical, release/mvp]
---

# Companies

**Backend:** Partial (the four `/businesses` routes on backend `main` `5260b55`; nothing creates a business until [[F-24 Exhibitor]]'s setup; the owner's unfinished business on the list's `meta` since `20c596c`, S-29 P13; four entries pending on [[BD-15 Companies Backend Delivery]], among them P14's refusal of a second business, which comes with the setup) · **Priority:** Critical · **Release:** MVP · **Module:** [[M-03 Shared Rings & Companies Module|Shared Rings & Companies]]

**Layers:** [[S-29 Companies Story|Story]] · [[FR-15 Companies Frontend Requirements|Frontend Requirements]] · [[BD-15 Companies Backend Delivery|Backend Delivery]] · [[BI-21 Companies Backend Integration|Backend Integration]] · [[FD-20 Companies Frontend Delivery|Frontend Delivery]] · [[QB-20 Companies QA Backend|QA Backend]] · [[QF-10 Companies QA Frontend|QA Frontend]]

My companies (s72) and company detail (s73): the member's side is on the API (`GET /businesses/mine`, `GET /businesses/:id`, `POST /businesses/:id/leave`, [[BI-21 Companies Backend Integration]]); nothing creates a business yet ([[F-24 Exhibitor]]'s setup). The organizer request also built (`POST /businesses/:id/organizer-request`) is the old model: *Organize events* on s73 becomes the licence request of [[D-78 Licences in the first release]] ([[S-29 Companies Story|S-29 · S15]], [[F-62 Licences]]), not available yet.

## Design reference

| Screen | Name | Note |
|---|---|---|
| [[Screen Index#s72|s72]] | My companies |  |
| [[Screen Index#s73|s73]] | Company detail |  |

Wireframe brief sections: [[Wireframe Brief#Business account setup|§9.1 Business account setup]], [[Wireframe Brief#Organizer touchpoints|§9.3 Organizer touchpoints]]

Prototype: `socialPin-design/.proto2.json` (screen ids above), click-through map in [[Navigation Map]], see [[Design Reference]].

## Product rules

- **Company Rings a member joined knowingly are named** on My companies and Company detail ("Acme Team", "Company"); one the owner placed them in is listed unnamed ([[D-18 Ring names shown when joined knowingly]], the exception to [[D-14 Shared with me lists people, never the Ring]]). The name only: never the Ring's colour, type or place in the company's hierarchy.
- A plain member sees colleagues only where the Ring's "members can see each other" is on ([[D-04 Ring settings at launch and their defaults]]).
- The required work email domain belongs to this feature, not to the launch set of Ring settings.
- **A company organizes events only under a granted Events manager licence** ([[D-78 Licences in the first release]], [[F-62 Licences]]): its owner asks for one from *Organize events* on s73 or in the Dashboard, with a plan and the business details; staff verify the business and grant it. Being an organizer is not a new kind of account, and a company may organize one event and exhibit at another ([[D-42 An organizer is an approved company]]).
- Built: a membership records how it was made (`RingMember.origin`, [[BD-09 Ring Members Backend Delivery]]); My companies (s72) and Company detail (s73) are on the Companies API ([[FD-20 Companies Frontend Delivery]], `social_pin` `main` `b6119d5`). Not built yet: anything that creates a business ([[F-24 Exhibitor]]'s setup).

## Work

One story per feature (since 2026-10-27): all of this feature's work is in [[S-29 Companies Story]]. The tasks merged into it on 2026-10-27:

| Was | Title | Status then | Priority | Now in the story |
|---|---|---|---|---|
| T-029 | My companies and company detail | To do | high | S6 |

### Log of the merged tasks

- T-029 · 2026-10-15 · created from the backend vs design comparison ([[Status Report 2026-10-15]])
- T-029 · 2026-10-18 · created as the backend half of T-029
- T-029 · 2026-10-18 · created as the frontend half of T-029

## Decisions

- [[ND-04 Ring settings]] — decided, six settings at launch; the required work email domain comes later, with Companies ([[D-04 Ring settings at launch and their defaults|D-04]])
- [[ND-18 Company and invited Ring names shown to members]] — decided, company Rings joined knowingly are named ([[D-18 Ring names shown when joined knowingly|D-18]])
- [[D-42 An organizer is an approved company]] — decided 2026-11-30, an organizer is a company staff approved, not a new kind of account
- [[D-78 Licences in the first release]] — decided 2026-12-22, the approval is an Events manager licence; *Organize events* becomes the licence request

## Related

- [[F-17 Ring Invitations & Join]]
- [[F-16 Delegated Admins]]
- [[F-24 Exhibitor]]
- [[F-11 Rings]]

Project context: [[Ring Access Model]] · [[Architecture]] · [[API Conventions]] · [[Spec Map]]
