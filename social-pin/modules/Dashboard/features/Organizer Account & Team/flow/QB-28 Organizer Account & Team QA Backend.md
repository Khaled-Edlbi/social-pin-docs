---
id: QB-28
type: qa-backend
module: dashboard
feature: organizer-account
status: passing
scope: feature
screens: []
depends: ["BD-45 Organizer Account & Team Backend Delivery", "BI-29 Organizer Account & Team Backend Integration", "S-119 Organizer Account & Team Story"]
affects: ["S-119 Organizer Account & Team Story"]
related: ["FR-45 Organizer Account & Team Frontend Requirements", "D-01 Code-only login", "D-75 Three team roles across all company events", "D-78 Licences in the first release", "BI-02 Auth & Sign-up Backend Integration", "BI-34 Licences Backend Integration", "POST /auth/login", "POST /auth/login/verify", "GET /organizer/workspaces", "GET /businesses/:id/events-team", "GET /businesses/:id/events-team/candidates", "POST /businesses/:id/events-team", "PATCH /businesses/:id/events-team/:userId", "DELETE /businesses/:id/events-team/:userId", "POST /businesses/:id/leave", "E_AUTH_03", "E_AUTH_04", "E_AUTH_05", "E_AUTH_06", "E_BUSINESS_01", "E_BUSINESS_05", "E_BUSINESS_10"]
pending: []
unmet: []
created: 2026-12-30
updated: 2026-12-30
tags: [qa-backend, qa-backend/passing, module/dashboard, layer/qa]
---

# 🧪 Organizer Account & Team · QA Backend

**Feature:** [[F-45 Organizer Account & Team]] · **Verifies:** [[BD-45 Organizer Account & Team Backend Delivery]] against [[S-119 Organizer Account & Team Story]] and [[FR-45 Organizer Account & Team Frontend Requirements]], with the shapes and codes of [[BI-29 Organizer Account & Team Backend Integration]] · **Verdict:** Passing (2026-12-30): run on backend `main` `dd01990`, B42 re-run on `068654e` with B-41's fix

Expected behaviour of the API, as artefacts a person can check a build against: tables and diagrams, **not test code** (the specs live in the backend repo). `status: passing` or `failing` after a run; the verdict tells the PM whether the story can be fulfilled (passing with nothing pending or unmet). A failing row is one of two things: a story part the delivery does not fulfil (not built, or built other than the story says) goes in `unmet` and turns the story's badge ✕; a bug (built as asked, but it breaks) is filed against [[BI-29 Organizer Account & Team Backend Integration]] and goes in `pending`, and leaves the story alone.

## Scope

**Covered:** [[S-119 Organizer Account & Team Story|S-119]] S1 to S7: signing in, the workspaces a person has, the company's licence state on them, the events team and its three roles.

**Not covered here:**

- **S8 to S12** (roles from modules, a role per event, sensitive actions, an owner per module, the activity log): later, by [[D-75 Three team roles across all company events]].
- **The words on the screens**, the 60 seconds before a new code, and which entries the sidebar shows (S1, S2, S4, S7): QA Frontend.
- **The licence request itself** (S5: its fields, its refusals, publishing held until the business is verified): [[QB-27 Licences QA Backend]]. Here only what the chooser says of it.
- **The door** (S6): [[QB-32 Check-in QA Backend]]. Here only who reaches it and what it writes on the team.

**Recorded only**, without a verdict on the story:

- **Adding people before a licence is granted** (B18): an open question on S-119. The build refuses it.
- **"Last here" of the owner** (B35): S6 gives the column to the whole table, and [[BD-45 Organizer Account & Team Backend Delivery|BD-45]] says the owner never has one.

## How to run

- **The build:** the commit alone, installed from the lockfile, type check and unit tests first, then the built API on a free local port. Routes under `/api/v1`.
- **The database:** a fresh local PostgreSQL with PostGIS, every migration applied, dropped after the run.
- **People:** SA a super admin, AD an operator (`ADMIN`). Company K, active, never asked for a licence: owner O; M1, M2, M3 and M4 active members, on no events team. Company L, active, with a licence: owner LO, and M3 a member of it too. Company E, active, no licence, an exhibitor: owner EO. DO owns a company still in `DRAFT`. X has an account with an email and a phone, and no company.
- **Fixtures:** the plan granted to K is `STANDARD`, so that five events fit. Three published events of K on today, two with entry control `QR_SCAN` and one with `NONE`, with one person registered at the first. E's invitation and booth are written in the database.
- **Time** (a code's expiry, a licence's end date) is moved in the database.
- Rows run in order; later rows build on earlier ones.

## Expected behaviour

### Signing in (S1, S2)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B1 | X | `POST /auth/login { identifier }` with the email, then with the phone | 201 each, with `destination`, `channel` (`EMAIL`, `PHONE`) and `expiresAt` | ✅ |
| B2 | B1 | X `POST /auth/login/verify { identifier, code }`, then `GET /organizer/workspaces` with the token | 201 with `accessToken` and `refreshToken`; 200 | ✅ |
| B3 | an address with no account | login, then verify with any code | 201 with the same fields, but for the `devCode` this build returns until codes are delivered ([[QB-04 Account QA Backend\|QB-04]] B16); 400 `E_AUTH_05`. No account is created | ✅ |
| B4 | a fresh code | X sends five wrong codes, then the right one | 400 `E_AUTH_05` four times, 429 `E_AUTH_06` on the fifth; the right one is refused | ✅ |
| B5 | a code past its `expiresAt` | X verifies it; asks `POST /auth/request-code { destination, purpose: "LOGIN" }`; verifies the new one | 400 `E_AUTH_05`; 201 with a new `expiresAt`; 201 | ✅ |
| B6 | X signed in | `POST /auth/refresh`, the same refresh token again, then `POST /auth/logout` and a refresh | a new pair; 401 `E_AUTH_04`; after signing out 401 `E_AUTH_04` | ✅ |
| B7 | X signed in | SA suspends X; X calls `GET /organizer/workspaces`; X signs in again with a right code | 401 `E_AUTH_03`; 403 `E_AUTH_03`. SA reactivates X for the next rows | ✅ |

### Choosing a workspace (S3, S4)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B8 | no token | `GET /organizer/workspaces`, and the five events-team routes | 401 each | ✅ |
| B9 | X, no company | `GET /organizer/workspaces` | 200: `adminConsoleRole` null, `workspaces` and `exhibitorWorkspaces` empty, `ownedCompany` null | ✅ |
| B10 | — | SA, AD and O read their workspaces | `adminConsoleRole` `SUPER_ADMIN`, `ADMIN`, null | ✅ |
| B11 | K never asked | O reads the workspaces | `workspaces` empty; `ownedCompany` is K, `businessStatus` `ACTIVE`, `licence.state` `NONE`, with `verification`, `plan` and `endsAt` null | ✅ |
| B12 | B11 | M1, not the owner, reads theirs | both lists empty, `ownedCompany` null: no **Get a licence** | ✅ |
| B13 | DO's company is a draft | DO reads theirs, then asks for a licence | `ownedCompany.businessStatus` `DRAFT`; 404 `E_BUSINESS_01` | ✅ |
| B14 | — | O `GET /businesses/K` | the card's line (S5): `name`, `domain`, `peopleCount`, `myBadge` `OWNER` | ✅ |

### The licence on the chooser (S3, S5)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B15 | B11 | M1, then O, `POST /businesses/K/licence/requests` with plan `STANDARD` and the four details | 403 `E_BUSINESS_05`; 201 | ✅ |
| B16 | B15 | O reads the workspaces | K is listed: `state` `WAITING`, `verification` `PENDING`, `plan` `STANDARD`, `endsAt` null, `eventsCount` 0, `myRole` `OWNER`; `ownedCompany` has the same licence | ✅ |
| B17 | B16 | O `POST /organizer/workspaces/K/events`, then reads the workspaces | 201, a draft; `eventsCount` 1 | ✅ |
| B18 | B16 | O reads the events team, then adds M1 | 200 with O alone; the add is recorded only: 409 `E_BUSINESS_10` in this build (see *Scope*) | recorded |
| B19 | — | O `GET` and `POST /businesses/K/organizer-request` | 404 each: asking to organize is gone (S5) | ✅ |
| B20 | B16 | SA declines with a reason; O reads the workspaces, then asks again | K left `workspaces`; `ownedCompany.licence.state` `NOT_GRANTED`, the reason nowhere in the body; 201 | ✅ |
| B21 | B20 | SA grants K with `verified` false; O reads; SA verifies; O reads | `ACTIVE` and `PENDING`, `endsAt` one year from now; then `ACTIVE` and `VERIFIED` | ✅ |

### The events team (S6)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B22 | B21 | O `GET /businesses/K/events-team` and `…/candidates` | one member: `isOwner` true, `role` `OWNER`; candidates M1, M2, M3 and M4, never O or X | ✅ |
| B23 | — | M1, then X, then SA, on the five events-team routes of K; X on an unknown company | M1 403 `E_BUSINESS_05`; X and SA 404 `E_BUSINESS_01`, the same body as the unknown company | ✅ |
| B24 | — | O adds with a `userId` that is not a UUID, with no role, with `OWNER`, with an unknown role | 400 each, no `errorCode`; the team is unchanged | ✅ |
| B25 | B22 | O `POST …/events-team { userId: M1, role: STAFF }` | 201 with the whole team, the owner first, then A to Z; M1 is no longer a candidate | ✅ |
| B26 | B25 | O adds M2 as `DOOR_SCANNER` twice at the same moment | one 201, one 409 `E_EVENTS_TEAM_01`; M2 is on the team once | ✅ |
| B27 | B25 | O adds O, then M1 again, then X | 409 `E_EVENTS_TEAM_01` twice; 409 `E_EVENTS_TEAM_02` | ✅ |
| B28 | B26 | M1 and M2 read the team, add M4, change and remove each other | 403 `E_BUSINESS_05` each: only the owner gives roles | ✅ |
| B29 | — | O changes, then removes, O; then M4, who has no place | 409 `E_EVENTS_TEAM_04` twice; 404 `E_EVENTS_TEAM_03` twice | ✅ |
| B30 | O adds M3 as `STAFF`, LO adds M3 to L as `DOOR_SCANNER` | M1, M2 and M3 read their workspaces | K with `STAFF`, K with `DOOR_SCANNER`; M3 has two cards, A to Z, each with its own `myRole`; `ownedCompany` null for all | ✅ |
| B31 | B26 | M1, then M2, call `GET /organizer/workspaces/K/events`, `GET /organizer/events/:eventId` on K's draft, `GET /businesses/K/licence` | M1 200 each; M2 403 `E_ORGANIZER_01`, 403 `E_EVENT_MANAGE_01`, 403 `E_EVENTS_TEAM_05` | ✅ |
| B32 | B31 | O changes M1 to `DOOR_SCANNER`, M1 lists K's events; O changes back, M1 lists again | 200 with the whole team each time; 403 `E_ORGANIZER_01`, then 200 | ✅ |
| B33 | the three events of K on today | M1, M2 and O `GET /organizer/check-in/today` | the two `QR_SCAN` events for each, with `myRole` `STAFF`, `DOOR_SCANNER`, `OWNER`: one role on all events. The `NONE` event is not listed; M2 is still a door scanner on the team | ✅ |
| B34 | B33 | M2 checks the registered person in by name (`POST /events/:id/check-in/attendees/:attendeeId`) with `door` "Door 1"; O reads the team; M2 undoes it; O reads again | M2 has `lastHereAt` now and `lastDoor` "Door 1"; M1 has null in both; after the undo `lastHereAt` is newer and `lastDoor` null | ✅ |
| B35 | B34 | O checks the same person in, then reads the team | recorded only: O's `lastHereAt` and `lastDoor` stay null in this build (see *Scope*) | recorded |
| B36 | B26 | SA `GET /admin/users/:id` on M2; M1 `GET /rings/managed` | M2 has `role` `USER` and no `roleAssignments`: the team role is not a platform grant; none of K's Rings is in M1's list | ✅ |
| B37 | B34 | O reads the team and the candidates | each `person` holds `pinName`, `displayName`, `headline` and `avatarUrl` only: no email, phone or Ring | ✅ |

### Leaving the team (S6)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B38 | B25 | M1 `POST /businesses/K/leave`; O reads the team and the candidates; M1 reads their workspaces and K's events | 201; M1 is in neither list; K is gone; 404 `E_BUSINESS_01` | ✅ |
| B39 | B38 | M1 joins K again; O reads both lists | M1 is a candidate, not on the team | ✅ |
| B40 | M3 on K's team | M3 blocks O (`POST /blocks { userId }`); O reads the team; M3 reads their workspaces | M3 is not on the team; K is gone, L stays | ✅ |
| B41 | M4 a member with no place | O adds M4 and M4 leaves K, at the same moment | whatever the two answers, afterwards M4 is not on the team and K is not in M4's workspaces | ✅ |
| B42 | B26 | O removes M2 twice at the same moment; M2 reads their workspaces, today's events and `GET /businesses/K` | one 200 with the team, one 404 `E_EVENTS_TEAM_03`; no K; `events` empty; 200: still in the company, and a candidate again | ✅ on `068654e` (failed on `dd01990`: [[B-41 Two removals of one team member at once answer 500\|B-41]], fixed) |

### Suspended, ended, exhibiting (S3, S6)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B43 | SA suspends K's licence with a reason | O adds M1 as `STAFF` and M2 as `DOOR_SCANNER`; O, M1 and M2 read their workspaces | 201 each; K is listed with `SUSPENDED` for all three; `suspendedReason` is set for O and M1, null for M2 | ✅ |
| B44 | the licence restored, then its end date past | O reads the workspaces, then removes M2 | K is listed with `ENDED` and the past `endsAt`; 200 | ✅ |
| B45 | E invited to an event of K, not answered, no booth | EO reads the workspaces | `exhibitorWorkspaces` has E: `myRole` `OWNER`, `booth` null, `invitationsToAnswer` 1; E is not in `workspaces`; `ownedCompany.licence.state` `NONE` | ✅ |
| B46 | E given a booth; K exhibiting at an event of L | EO, then O, read the workspaces | E's `booth` has `eventId`, `eventName` and `code`; K is in both lists | ✅ |

## State diagram

A person's place on a company's events team. The owner is always on it and never moves.

```mermaid
stateDiagram-v2
  [*] --> Outside
  Outside --> Candidate: joins the company
  Candidate --> STAFF: owner adds
  Candidate --> DOOR_SCANNER: owner adds
  STAFF --> DOOR_SCANNER: owner changes the role
  DOOR_SCANNER --> STAFF: owner changes the role
  STAFF --> Candidate: owner removes
  DOOR_SCANNER --> Candidate: owner removes
  STAFF --> Outside: leaves the company
  DOOR_SCANNER --> Outside: leaves the company
  Candidate --> Outside: leaves the company
```

Adding needs a licence that was granted once, even if it is suspended or ended now.

## Error matrix

| Situation | Status | ErrorCode | Same body as |
|---|---|---|---|
| wrong code · expired code · no account | 400 | `E_AUTH_05` | each other |
| the fifth wrong code | 429 | `E_AUTH_06` | — |
| suspended: at sign-in · on an open session | 403 · 401 | `E_AUTH_03` | — |
| a refresh token used twice, or signed out | 401 | `E_AUTH_04` | each other |
| not of the company, or no such company | 404 | `E_BUSINESS_01` | each other |
| of the company, not its owner (staff and door scanner too) | 403 | `E_BUSINESS_05` | each other |
| adding before a licence was ever granted | 409 | `E_BUSINESS_10` | — |
| already on the team, or the owner | 409 | `E_EVENTS_TEAM_01` | each other |
| not on the company's team | 409 | `E_EVENTS_TEAM_02` | — |
| changing or removing someone with no place | 404 | `E_EVENTS_TEAM_03` | — |
| changing or removing the owner | 409 | `E_EVENTS_TEAM_04` | — |
| a door scanner on another organizer route | 403 | `E_ORGANIZER_01` · `E_EVENT_MANAGE_01` · `E_EVENTS_TEAM_05` | — |
| a bad `userId` or role | 400 | — | — |

## Privacy and access checks

- Signing in never says whether an account exists (B3).
- A stranger, staff of Social Pin included, cannot tell a company with a team from one that does not exist (B23).
- Only the owner reads the team and the company's people to add (B23, B28).
- The reason of a declined request never reaches the company (B20); a suspension's reason never reaches a door scanner (B43).
- The team and the candidates carry a person's card only, never a contact or a Ring (B37).
- A team role gives no right on the company's Rings and no platform role (B36).

## Verdict

- Re-run on: 2026-12-30 · build: backend `main` `068654e` (built alone, fresh database) · row: B42 · result: **passing** · as expected 20 times of 20. The other rows were not run again; their results are those of `dd01990` below.
- Run on: 2026-12-30 · build: backend `main` `dd01990` (cloned alone; type check and build clean, unit tests 3,490/3,490; 46 migrations on an empty database, PostgreSQL 17.4 with PostGIS 3.6.2; the built API on a local port) · result: failing · failing rows: B42 · story parts unmet: none · bugs: [[B-41 Two removals of one team member at once answer 500|B-41]], fixed since
- **As expected:** B1–B17, B19–B34, B36–B41, B43–B46. B1–B7 signed in through the real routes, the rest with signed tokens.
- **B3:** the two answers can be told apart by `devCode` until codes are delivered: a known caveat ([[S-78 Code Delivery Story]]), not a finding of this run. The row now says so.
- **Recorded only:** B18, adding people before a licence is refused; B35, the owner has no "last here". Both questions stay with the PM.
- **Written directly in the database:** dates, E's invitation and booth.

The backend side of S-119 has nothing pending; the story still waits on QA Frontend.

## Log

- 2026-12-30 · `docs/qa/M-10-dashboard/dashboard-backend-run` · written as a draft, B1–B46, from S-119 S1–S7, BD-45 and BI-29; not run
- 2026-12-30 · `docs/qa/M-10-dashboard/dashboard-backend-run` · first run on backend `main` `dd01990`: B42 failing ([[B-41 Two removals of one team member at once answer 500|B-41]]); re-run on `068654e` with its fix: as expected. B3 reworded (`devCode`). `draft` → `passing`
- 2026-12-30 · flagged [[BD-45 Organizer Account & Team Backend Delivery]]: QA passing: run on main dd01990, B42 re-run on 068654e. B-41 fixed (ec5de2c), to record in the Log. For /backend
