---
id: BD-45
type: backend-delivery
module: dashboard
feature: organizer-account
status: in-progress
scope: feature
deployedTo: []
screens: []
depends: ["FR-45 Organizer Account & Team Frontend Requirements"]
affects: ["backend-integration"]
related: ["S-119 Organizer Account & Team Story", "FR-45 Organizer Account & Team Frontend Requirements", "D-42 An organizer is an approved company", "F-15 Companies", "F-24 Exhibitor", "F-02 Auth & Sign-up", "BD-44 Organizers & Events Oversight Backend Delivery", "BD-50 Check-in Backend Delivery"]
pending: []
created: 2026-12-04
updated: 2026-12-05
tags: [backend-delivery, backend-delivery/in-progress, module/dashboard, layer/backend]
---

# 🟡 Organizer Account & Team · Backend Delivery

**Feature:** [[F-45 Organizer Account & Team]] · **Status:** In progress · **Integration guide:** [[Organizer Account & Team Backend Integration]] · **Requirements:** [[FR-45 Organizer Account & Team Frontend Requirements]] · **QA:** [[Organizer Account & Team QA Backend]]

Written by the **backend** team: what shipped and how it works, as it **is**. One note per feature: a new part of the story adds its rows here. Work started 2026-12-04, when [[FR-45 Organizer Account & Team Frontend Requirements|FR-45]] was approved. This is the first Dashboard feature the code takes up: the other organizer features stand on its workspaces and team roles.

**The S3–S6 code is built but not on `main`:** it is commit `0249306` on the backend branch `dashboard/F-45/organizer-workspaces`, not pushed, not merged. Type check, build and the unit suite (2032 tests) pass; the migration has not been applied to a database and no e2e test has run. Nothing below the *On the branch* heading is available to a client until the merge.

## Endpoints, tables and code

**Endpoints** on `main` that the Dashboard reuses as they are: `POST /auth/login`, `POST /auth/login/verify`, the refresh, logout and current-user routes ([[F-02 Auth & Sign-up]]); `GET /businesses/mine`, `POST /businesses/:id/organizer-request` with no body ([[F-15 Companies]]).

**On the branch, not on `main`** (under `/api/v1`, bearer auth; "owner only" answers 403 `E_BUSINESS_05` to another member of the company and 404 `E_BUSINESS_01` to anyone outside it):

| Method · path | Who | What | Story part |
|---|---|---|---|
| `GET /organizer/workspaces` | any signed-in user | `adminConsoleRole` (`SUPER_ADMIN`, `ADMIN` or null); `workspaces[]`: `{ businessId, name, logoFileId, organizerStatus, eventsCount, myRole: OWNER \| STAFF }`, the approved organizer companies I own or have an events-team place in, A to Z; `ownedCompany`: `{ businessId, name, businessStatus, organizerStatus: NONE \| PENDING \| APPROVED \| DECLINED }` or null. Unpaged | [[S-119 Organizer Account & Team Story\|S-119]] S3, S4 |
| `GET /businesses/:id/organizer-request` | owner only | `{ businessId, name, logoFileId, domain, peopleCount, organizerStatus, requestedAt, decidedAt, note }`; who decided and a decline reason are never sent | S4, S5 |
| `POST /businesses/:id/organizer-request` (changed) | owner only | optional body `{ note }` (trimmed, up to 1000 characters); answers 201 with the GET's shape (it answered an empty body before); 409 `E_BUSINESS_04` already open, 409 `E_BUSINESS_06` already approved | S5 |
| `GET /businesses/:id/events-team` | owner only | `{ businessId, members[]: { userId, isOwner, role: OWNER \| STAFF, lastHereAt, person: { pinName, displayName, headline, avatarUrl } } }`, owner first, then A to Z. Unpaged | S6 |
| `GET /businesses/:id/events-team/candidates` | owner only | `{ businessId, people[]: { userId, person } }`: the company's active members not on the events team, never the owner. Unpaged | S6 |
| `POST /businesses/:id/events-team` | owner only | `{ userId, role: STAFF }`, answers 201 with the team; 409 `E_BUSINESS_10` not an approved organizer, 409 `E_EVENTS_TEAM_01` already on it, 409 `E_EVENTS_TEAM_02` not on the company's team | S6 |
| `PATCH /businesses/:id/events-team/:userId` | owner only | `{ role }`, answers the team; 404 `E_EVENTS_TEAM_03` no place, 409 `E_EVENTS_TEAM_04` the owner's place is fixed, 409 `E_EVENTS_TEAM_02` | S6 |
| `DELETE /businesses/:id/events-team/:userId` | owner only | answers the team; 404 `E_EVENTS_TEAM_03`, 409 `E_EVENTS_TEAM_04` | S6 |
| `POST /businesses/:id/leave` (changed) | a member | also removes the leaver's events-team place, in the same transaction | S6 |

**Error codes added on the branch:** `E_BUSINESS_10` (409, the company does not organize events yet), `E_EVENTS_TEAM_01` (409, already on the events team; the owner always is), `E_EVENTS_TEAM_02` (409, not on the company's team), `E_EVENTS_TEAM_03` (404, not on the events team), `E_EVENTS_TEAM_04` (409, the owner's place is fixed).

**Tables / models:** `Business`, `BusinessMember`, `BusinessOrganizerRequest`, `UserRole` on `main`. On the branch, migration `20261204120000_events_team`: the enum `EVENTS_TEAM_ROLE` (only `STAFF`); the table `events_team_members` (company, person, role, added by, `last_here_at`; unique per company and person; the owner is never a row); `business_organizer_requests.note` (up to 1000 characters); `events.business_id` (nullable, the organizer company of an event).

**Code:** `src/modules/business/` (`organizer.controller.ts`, `organizer-workspace.service.ts`, `organizer-status.service.ts`, `events-team.controller.ts`, `events-team.service.ts`); `RingAccessService` gains the events-team filters.

## How it works

A workspace is an approved company ([[D-42 An organizer is an approved company]]): the company's newest organize request decides its organizer state, read in one place (`organizer-status.service.ts`). Only the owner reads the request, sends it and manages the events team; the owner is always on the team and has no row. A person's place on the events team holds only while they are an active member of the company with no block against the owner; leaving the company deletes it, and any other way off the company hides it from every read. Adding to the events team is refused until the company is an approved organizer; reading and removing are not.

### What exists

- On `main`: sign-in by code, the session and the current user; a company, its members and its organize request, from the app side.
- On the branch only: everything in the table above.

### Gaps

- Merge `dashboard/F-45/organizer-workspaces` into `main` and apply the migration; until then every row above stays ❌ in [[FR-45 Organizer Account & Team Frontend Requirements|FR-45]].
- "Last here": `lastHereAt` is returned but nothing writes it until check-in ([[BD-50 Check-in Backend Delivery|BD-50]]); the scanner's door is left out.
- `eventsCount` reads 0 until Event Setup writes `events.business_id` ([[BD-46 Event Setup & Publishing Backend Delivery|BD-46]]).
- The door scanner role is not modelled: a team role (one value added to `EVENTS_TEAM_ROLE`) or the `EVENT_SCANNER` grant is open on [[S-124 Check-in Story|S-124]].
- What the request asks for beyond the note is open on [[D-42 An organizer is an approved company]]; only the note is kept.
- The [[Organizer Account & Team Backend Integration]] note, written once the code is on `main`.

## Log

- 2026-12-04 · `in-progress`: [[FR-45 Organizer Account & Team Frontend Requirements|FR-45]] approved by khaled; gaps listed against S-119; the code starts here, in its own session in the backend repository · `/backend`
- 2026-12-05 · branch `dashboard/F-45/organizer-workspaces`, commit `0249306` (not merged) · S-119 S3–S6 · `GET /organizer/workspaces`, `GET /businesses/:id/organizer-request`, the note on `POST /businesses/:id/organizer-request`, the `/businesses/:id/events-team` routes, the leave side effect; codes `E_BUSINESS_10`, `E_EVENTS_TEAM_01`–`04`; migration `20261204120000_events_team` · FR-45 rows filled with the routes, still ❌ until the merge · `/backend`
- 2026-12-05 · flagged [[S-119 Organizer Account & Team Story]]: the S3-S6 backend is built on the backend branch dashboard/F-45/organizer-workspaces (0249306), not on main yet. Two choices the code made for the story to confirm: adding someone to the events team is refused until the company is an approved organizer (reading and removing are not); only the note is kept on the organize request. The door scanner role is not modelled until S-124 answers team role or EVENT_SCANNER grant. For /pm
- 2026-12-05 · flagged [[S-120 Event Setup & Publishing Story]]: F-45 added a nullable events.business_id (on the backend branch, not on main) so an organizer company can count its events; events belong to a person today (organizer_id). Event Setup should confirm that an event belongs to its organizer company this way and set it on create. For /pm
