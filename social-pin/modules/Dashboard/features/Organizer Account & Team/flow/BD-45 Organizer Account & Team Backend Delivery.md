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
related: ["S-119 Organizer Account & Team Story", "FR-45 Organizer Account & Team Frontend Requirements", "BI-29 Organizer Account & Team Backend Integration", "D-42 An organizer is an approved company", "F-15 Companies", "F-24 Exhibitor", "F-02 Auth & Sign-up", "BD-44 Organizers & Events Oversight Backend Delivery", "BD-46 Event Setup & Publishing Backend Delivery", "BD-50 Check-in Backend Delivery", "BD-52 Licences Backend Delivery", "D-75 Three team roles across all company events", "D-78 Licences in the first release"]
pending: []
created: 2026-12-04
updated: 2026-12-28
tags: [backend-delivery, backend-delivery/done, module/dashboard, layer/backend]
---

# ✅ Organizer Account & Team · Backend Delivery

> ⚠ Affected by [[QB-28 Organizer Account & Team QA Backend]] (2026-12-30): QA passing: run on main dd01990, B42 re-run on 068654e. B-41 fixed (ec5de2c), to record in the Log. For /backend

**Feature:** [[F-45 Organizer Account & Team]] · **Status:** Done · **Integration guide:** [[BI-29 Organizer Account & Team Backend Integration]] · **Requirements:** [[FR-45 Organizer Account & Team Frontend Requirements]] · **QA:** [[QB-28 Organizer Account & Team QA Backend]]

Written by the **backend** team: what shipped and how it works, as it **is**. One note per feature: a new part of the story adds its rows here. Work started 2026-12-04, when [[FR-45 Organizer Account & Team Frontend Requirements|FR-45]] was approved. This is the first Dashboard feature the code took up: the other organizer features stand on its workspaces and team roles.

[[S-119 Organizer Account & Team Story|S-119]] S3–S7 is on the backend's `main` (`929242b`, pushed 2026-12-28): the first part since 2026-12-05 (merge `f288a31`), and with the first wave of the Dashboard the licence in place of the organize request, the Door scanner role, the last door and the exhibitor workspaces in the chooser. Type check and the unit suite (3304 tests) pass on that code.

## Endpoints, tables and code

All under `/api/v1`, bearer auth. "Owner only" answers 403 `E_BUSINESS_05` to another member of the company and 404 `E_BUSINESS_01` to anyone outside it.

**Reused as they are:** `POST /auth/login`, `POST /auth/login/verify`, the refresh, logout and current-user routes ([[F-02 Auth & Sign-up]]); `GET /businesses/mine` ([[F-15 Companies]]).

| Method · path | Who | What | Story part |
|---|---|---|---|
| `GET /organizer/workspaces` | any signed-in user | `adminConsoleRole` (`SUPER_ADMIN`, `ADMIN` or null); `workspaces[]`: `{ businessId, name, logoFileId, licence, eventsCount, myRole: OWNER \| STAFF \| DOOR_SCANNER }`, the companies with a licence or a request waiting for one that I own or have an events-team place in, A to Z; `exhibitorWorkspaces[]`: `{ businessId, name, logoFileId, myRole, booth, invitationsToAnswer }`, those of my companies that exhibit; `ownedCompany`: `{ businessId, name, businessStatus, licence }` or null. `licence` is `{ state, verification, plan, endsAt, suspendedReason }`. Unpaged | [[S-119 Organizer Account & Team Story\|S-119]] S3, S4, S7 |
| `GET /businesses/:id/events-team` | owner only | `{ businessId, members[]: { userId, isOwner, role: OWNER \| STAFF \| DOOR_SCANNER, lastHereAt, lastDoor, person: { pinName, displayName, headline, avatarUrl } } }`, owner first, then A to Z. Unpaged | S6 |
| `GET /businesses/:id/events-team/candidates` | owner only | `{ businessId, people[]: { userId, person } }`: the company's active members not on the events team, never the owner. Unpaged | S6 |
| `POST /businesses/:id/events-team` | owner only | `{ userId, role: STAFF \| DOOR_SCANNER }`, answers 201 with the team; 409 `E_BUSINESS_10` never granted a licence, 409 `E_EVENTS_TEAM_01` already on it, 409 `E_EVENTS_TEAM_02` not on the company's team | S6 |
| `PATCH /businesses/:id/events-team/:userId` | owner only | `{ role }`, answers the team; 404 `E_EVENTS_TEAM_03` no place, 409 `E_EVENTS_TEAM_04` the owner's place is fixed, 409 `E_EVENTS_TEAM_02` | S6 |
| `DELETE /businesses/:id/events-team/:userId` | owner only | answers the team; 404 `E_EVENTS_TEAM_03`, 409 `E_EVENTS_TEAM_04` | S6 |
| `POST /businesses/:id/leave` (changed) | a member | also removes the leaver's events-team place, in the same transaction | S6 |

**Error codes added:** `E_BUSINESS_10` (409, the company does not organize events yet), `E_EVENTS_TEAM_01` (409, already on the events team; the owner always is), `E_EVENTS_TEAM_02` (409, not on the company's team), `E_EVENTS_TEAM_03` (404, not on the events team), `E_EVENTS_TEAM_04` (409, the owner's place is fixed), `E_EVENTS_TEAM_05` (403, sent by other organizer routes to a door scanner). `E_BUSINESS_04` and `E_BUSINESS_06` are retired with the organize request.

**Removed:** `GET` and `POST /businesses/:id/organizer-request`. A company asks for a licence instead ([[BD-52 Licences Backend Delivery|BD-52]]).

**Tables / models:** migration `20261204120000_events_team`: the enum `EVENTS_TEAM_ROLE`; the table `events_team_members` (company, person, role, added by, `last_here_at`; unique per company and person; the owner is never a row); `events.business_id` (nullable, the organizer company of an event). Migration `20261222130000_door_scanner_role`: `DOOR_SCANNER` in the enum, `events_team_members.last_door`. The licence tables are [[BD-52 Licences Backend Delivery|BD-52]]'s.

**Code:** `src/modules/business/` (`organizer.controller.ts`, `organizer-workspace.service.ts`, `events-team.controller.ts`, `events-team.service.ts`); `src/modules/licence/licence-state.service.ts` for the licence state; `src/modules/exhibitor/exhibitor-workspace.service.ts` for the exhibitor cards; `RingAccessService` holds the events-team filters.

## How it works

A company is an organizer workspace once it asked for a licence, because it makes drafts at once ([[D-78 Licences in the first release]]), and stays one while its licence is suspended or ended. With no licence and no open request it is not listed; only its owner sees it, on `ownedCompany`, for **Get a licence**. An exhibiting company needs no licence, and can be in both lists.

Only the owner manages the events team; the owner is always on it and has no row. Everyone else has one role across all the company's events ([[D-75 Three team roles across all company events]]): `STAFF`, or `DOOR_SCANNER`, whom every organizer route except Check-in refuses. A person's place holds only while they are an active member of the company with no block against the owner; leaving the company deletes it, and any other way off the company hides it from every read. Adding to the events team is refused until the company was granted a licence, and allowed while that licence is suspended or ended; reading and removing are always allowed.

"Last here" is written by the person's work at the door ([[BD-50 Check-in Backend Delivery|BD-50]]), the time and the door together; the owner has neither.

### What exists

- Everything in the table above, on `main`.

### Gaps

- Whether people can be added to the events team before the licence is granted is open on [[S-119 Organizer Account & Team Story|S-119]]; the code refuses it.
- The deploy of `929242b` to the dev server is not confirmed, so `deployedTo` stays empty.

## Log

- 2026-12-04 · `in-progress`: [[FR-45 Organizer Account & Team Frontend Requirements|FR-45]] approved by khaled; gaps listed against S-119; the code starts here, in its own session in the backend repository · `/backend`
- 2026-12-05 · branch `dashboard/F-45/organizer-workspaces`, commit `0249306` (not merged) · S-119 S3–S6 · `GET /organizer/workspaces`, `GET /businesses/:id/organizer-request`, the note on `POST /businesses/:id/organizer-request`, the `/businesses/:id/events-team` routes, the leave side effect; codes `E_BUSINESS_10`, `E_EVENTS_TEAM_01`–`04`; migration `20261204120000_events_team` · FR-45 rows filled with the routes, still ❌ until the merge · `/backend`
- 2026-12-05 · flagged [[S-119 Organizer Account & Team Story]]: the S3-S6 backend is built on the backend branch dashboard/F-45/organizer-workspaces (0249306), not on main yet. Two choices the code made for the story to confirm: adding someone to the events team is refused until the company is an approved organizer (reading and removing are not); only the note is kept on the organize request. The door scanner role is not modelled until S-124 answers team role or EVENT_SCANNER grant. For /pm
- 2026-12-05 · flagged [[S-120 Event Setup & Publishing Story]]: F-45 added a nullable events.business_id (on the backend branch, not on main) so an organizer company can count its events; events belong to a person today (organizer_id). Event Setup should confirm that an event belongs to its organizer company this way and set it on create. For /pm
- 2026-12-05 · `done`: merged to the backend's `main` (`f288a31`, local, not pushed) · S-119 S3–S6 · every route above on `main`; [[BI-29 Organizer Account & Team Backend Integration|BI-29]] written and `current`; the FR-45 rows ✅; three asks left in `pending:` (last here, the events count, the scanner role) · `/backend`
- 2026-12-28 · the backend's `main` pushed (`929242b`) · S-119 S3–S7 · the licence state in the workspaces, the exhibitor workspaces, the Door scanner role, last here with its door, and `eventsCount` counting; the organize-request routes removed; every `pending:` ask cleared; [[BI-29 Organizer Account & Team Backend Integration|BI-29]] rewritten to match · `/backend`
