---
id: BD-45
type: backend-delivery
module: dashboard
feature: organizer-account
status: done
scope: feature
deployedTo: []
screens: []
depends: ["FR-45 Organizer Account & Team Frontend Requirements"]
affects: ["backend-integration"]
related: ["S-119 Organizer Account & Team Story", "FR-45 Organizer Account & Team Frontend Requirements", "BI-29 Organizer Account & Team Backend Integration", "D-42 An organizer is an approved company", "F-15 Companies", "F-24 Exhibitor", "F-02 Auth & Sign-up", "BD-44 Organizers & Events Oversight Backend Delivery", "BD-46 Event Setup & Publishing Backend Delivery", "BD-50 Check-in Backend Delivery"]
pending: ["[[BD-50 Check-in Backend Delivery]]: write lastHereAt (and a scanner's door) on check-in", "[[BD-46 Event Setup & Publishing Backend Delivery]]: set events.business_id when an event is created, so eventsCount counts", "[[FR-45 Organizer Account & Team Frontend Requirements]]: the Door scanner team role (D-75) and the role checked on every organizer route", "[[FR-45 Organizer Account & Team Frontend Requirements]]: the licence in place of the organizer request (plan, licence and verification state in the workspaces, companies with a waiting request included)", "[[FR-45 Organizer Account & Team Frontend Requirements]]: the exhibitor workspaces in the chooser"]
created: 2026-12-04
updated: 2026-12-22
tags: [backend-delivery, backend-delivery/done, module/dashboard, layer/backend]
---

# ✅ Organizer Account & Team · Backend Delivery

**Feature:** [[F-45 Organizer Account & Team]] · **Status:** Done · **Integration guide:** [[BI-29 Organizer Account & Team Backend Integration]] · **Requirements:** [[FR-45 Organizer Account & Team Frontend Requirements]] · **QA:** [[Organizer Account & Team QA Backend]]

Written by the **backend** team: what shipped and how it works, as it **is**. One note per feature: a new part of the story adds its rows here. Work started 2026-12-04, when [[FR-45 Organizer Account & Team Frontend Requirements|FR-45]] was approved. This is the first Dashboard feature the code took up: the other organizer features stand on its workspaces and team roles.

[[S-119 Organizer Account & Team Story|S-119]] S3–S6 is on the backend's `main` since 2026-12-05 (merge `f288a31` of `dashboard/F-45/organizer-workspaces`, commit `0249306`; local `main`, not pushed to a remote). Type check, build and the unit suite (2032 tests) pass on `main`; the migration is applied to the local development database (with the six earlier pending ones, `prisma migrate status` up to date); no e2e test has run. Three asks wait on other cards (`pending:`), so the note shows Partial.

## Endpoints, tables and code

All under `/api/v1`, bearer auth. "Owner only" answers 403 `E_BUSINESS_05` to another member of the company and 404 `E_BUSINESS_01` to anyone outside it.

**Reused as they are:** `POST /auth/login`, `POST /auth/login/verify`, the refresh, logout and current-user routes ([[F-02 Auth & Sign-up]]); `GET /businesses/mine` ([[F-15 Companies]]).

| Method · path | Who | What | Story part |
|---|---|---|---|
| `GET /organizer/workspaces` | any signed-in user | `adminConsoleRole` (`SUPER_ADMIN`, `ADMIN` or null); `workspaces[]`: `{ businessId, name, logoFileId, organizerStatus, eventsCount, myRole: OWNER \| STAFF }`, the approved organizer companies I own or have an events-team place in, A to Z; `ownedCompany`: `{ businessId, name, businessStatus, organizerStatus: NONE \| PENDING \| APPROVED \| DECLINED }` or null. Unpaged | [[S-119 Organizer Account & Team Story\|S-119]] S3, S4 |
| `GET /businesses/:id/organizer-request` | owner only | `{ businessId, name, logoFileId, domain, peopleCount, organizerStatus, requestedAt, decidedAt, note }`; who decided and a decline reason are never sent | S4, S5 |
| `POST /businesses/:id/organizer-request` (changed) | owner only | optional body `{ note }` (trimmed, up to 1000 characters; the app's no-body call still works); answers 201 with the GET's shape (an empty body before); 409 `E_BUSINESS_04` already open, 409 `E_BUSINESS_06` already approved | S5 |
| `GET /businesses/:id/events-team` | owner only | `{ businessId, members[]: { userId, isOwner, role: OWNER \| STAFF, lastHereAt, person: { pinName, displayName, headline, avatarUrl } } }`, owner first, then A to Z. Unpaged | S6 |
| `GET /businesses/:id/events-team/candidates` | owner only | `{ businessId, people[]: { userId, person } }`: the company's active members not on the events team, never the owner. Unpaged | S6 |
| `POST /businesses/:id/events-team` | owner only | `{ userId, role: STAFF }`, answers 201 with the team; 409 `E_BUSINESS_10` not an approved organizer, 409 `E_EVENTS_TEAM_01` already on it, 409 `E_EVENTS_TEAM_02` not on the company's team | S6 |
| `PATCH /businesses/:id/events-team/:userId` | owner only | `{ role }`, answers the team; 404 `E_EVENTS_TEAM_03` no place, 409 `E_EVENTS_TEAM_04` the owner's place is fixed, 409 `E_EVENTS_TEAM_02` | S6 |
| `DELETE /businesses/:id/events-team/:userId` | owner only | answers the team; 404 `E_EVENTS_TEAM_03`, 409 `E_EVENTS_TEAM_04` | S6 |
| `POST /businesses/:id/leave` (changed) | a member | also removes the leaver's events-team place, in the same transaction | S6 |

**Error codes added:** `E_BUSINESS_10` (409, the company does not organize events yet), `E_EVENTS_TEAM_01` (409, already on the events team; the owner always is), `E_EVENTS_TEAM_02` (409, not on the company's team), `E_EVENTS_TEAM_03` (404, not on the events team), `E_EVENTS_TEAM_04` (409, the owner's place is fixed).

**Tables / models:** migration `20261204120000_events_team`: the enum `EVENTS_TEAM_ROLE` (only `STAFF`); the table `events_team_members` (company, person, role, added by, `last_here_at`; unique per company and person; the owner is never a row); `business_organizer_requests.note` (up to 1000 characters); `events.business_id` (nullable, the organizer company of an event). Beside `Business`, `BusinessMember`, `BusinessOrganizerRequest`, `UserRole`.

**Code:** `src/modules/business/` (`organizer.controller.ts`, `organizer-workspace.service.ts`, `organizer-status.service.ts`, `events-team.controller.ts`, `events-team.service.ts`); `RingAccessService` gains the events-team filters.

## How it works

A workspace is an approved company ([[D-42 An organizer is an approved company]]): the company's newest organize request decides its organizer state, read in one place (`organizer-status.service.ts`). Only the owner reads the request, sends it and manages the events team; the owner is always on the team and has no row. A person's place on the events team holds only while they are an active member of the company with no block against the owner; leaving the company deletes it, and any other way off the company hides it from every read. Adding to the events team is refused until the company is an approved organizer; reading and removing are not.

### What exists

- Everything in the table above, on `main`.

### Gaps

- "Last here": `lastHereAt` is returned but nothing writes it until check-in ([[BD-50 Check-in Backend Delivery|BD-50]]); the scanner's door is left out.
- `eventsCount` reads 0 until Event Setup writes `events.business_id` ([[BD-46 Event Setup & Publishing Backend Delivery|BD-46]]).
- The door scanner role is not modelled: a team role (one value added to `EVENTS_TEAM_ROLE`) or the `EVENT_SCANNER` grant is open on [[S-124 Check-in Story|S-124]].
- What the request asks for beyond the note is open on [[D-42 An organizer is an approved company]]; only the note is kept.
- Not pushed to a remote and not deployed: it runs only from the local `main` against the local development database, so `deployedTo` stays empty.

## Log

- 2026-12-04 · `in-progress`: [[FR-45 Organizer Account & Team Frontend Requirements|FR-45]] approved by khaled; gaps listed against S-119; the code starts here, in its own session in the backend repository · `/backend`
- 2026-12-05 · branch `dashboard/F-45/organizer-workspaces`, commit `0249306` (not merged) · S-119 S3–S6 · `GET /organizer/workspaces`, `GET /businesses/:id/organizer-request`, the note on `POST /businesses/:id/organizer-request`, the `/businesses/:id/events-team` routes, the leave side effect; codes `E_BUSINESS_10`, `E_EVENTS_TEAM_01`–`04`; migration `20261204120000_events_team` · FR-45 rows filled with the routes, still ❌ until the merge · `/backend`
- 2026-12-05 · flagged [[S-119 Organizer Account & Team Story]]: the S3-S6 backend is built on the backend branch dashboard/F-45/organizer-workspaces (0249306), not on main yet. Two choices the code made for the story to confirm: adding someone to the events team is refused until the company is an approved organizer (reading and removing are not); only the note is kept on the organize request. The door scanner role is not modelled until S-124 answers team role or EVENT_SCANNER grant. For /pm
- 2026-12-05 · flagged [[S-120 Event Setup & Publishing Story]]: F-45 added a nullable events.business_id (on the backend branch, not on main) so an organizer company can count its events; events belong to a person today (organizer_id). Event Setup should confirm that an event belongs to its organizer company this way and set it on create. For /pm
- 2026-12-05 · `done`: merged to the backend's `main` (`f288a31`, local, not pushed) · S-119 S3–S6 · every route above on `main`; [[BI-29 Organizer Account & Team Backend Integration|BI-29]] written and `current`; the FR-45 rows ✅; three asks left in `pending:` (last here, the events count, the scanner role) · `/backend`
