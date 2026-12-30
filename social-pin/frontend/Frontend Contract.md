---
id: P-08
type: project
layer: frontend
created: 2026-10-15
updated: 2026-10-29
tags: [project]
---

# Frontend Contract

> ⚠ Affected by [[BD-53 Event Settings & Templates Backend Delivery]] (2026-12-30): main ca2d955: seven new routes under /organizer/events/:eventId (settings, modules) and GET /admin/waiting-on-staff; new codes E_EVENT_SETTINGS_01 to _03, E_EVENT_MODULE_01 to _04, E_EVENT_REGISTRATION_06, E_CHECK_IN_05 (BI-35, Frontend API Guide). For /frontend

> ⚠ Affected by [[BI-30 Operator Panel Backend Integration]] (2026-12-28): errorCode is on the wire since BI-18; the line that says it is not yet is out of date. It is absent on validation errors, a plain 401 and the role refusal's 403. For /frontend

> ⚠ Affected by [[BD-11 Rings Backend Delivery]] (2026-12-21): Contract moved on backend local main 312cff2: meta.ringLimit and E_RING_12 (Rings), userId and inMyRings on Shared with me, primaryAction and E_RING_PROFILE_07 (projection, views), coreRingOpenToStrangers on users/me, canOpenCard for strangers (Frontend API Guide)

> ⚠ Affected by [[BD-18 Badge & QR Backend Delivery]] (2026-12-21): Badge contract moved on backend local main b9cdcfa: 60 s codes, autoAccept, PATCH /rings/:ringId/qr, /qr/static routes, E_BADGE_02, E_BADGE_03, expiresAt nullable on GET /views/qr/:token; accept takes rings[]/ringIds[] and answers memberships[] (Frontend API Guide)

> ⚠ Affected by [[BD-24 Exhibitor Backend Delivery]] (2026-12-04): New on backend main 7b1af11 (F-24 S6, BI-27): POST /events/:id/exhibitors/:exhibitorId/views { kind: DECK | VIDEO } answers 201 { counted }; 404 E_RING_ACCESS_01. deckViews and videoViews on the booth analytics now count. The Frontend API Guide's Companies section is updated. For /frontend

> ⚠ Affected by [[BD-24 Exhibitor Backend Delivery]] (2026-12-03): New on backend main up to 6dfabe5 (F-24 S3, S5, S6, BI-27): the invitations, accept, decline and file requests under /businesses/:id/event-invitations, PATCH /businesses/:id/events/:eventId (a JSON boolean only), analytics, leads and leads.csv under /businesses/:id/events/:eventId; codes E_EXHIBITOR_01 (409), E_EXHIBITOR_05 (404), E_EVENT_04 (403, also a paid booth). The Frontend API Guide's Companies section is updated. For /frontend

> ⚠ Affected by [[BD-24 Exhibitor Backend Delivery]] (2026-12-03): New on backend main 5ba81b1 (F-24 S2, BI-27): GET and PUT /businesses/:id/events/:eventId/team; codes E_BUSINESS_09 (400), E_EXHIBITOR_02 (404), E_EXHIBITOR_03 (409), E_EXHIBITOR_04 (409); levelLabel on the pass and event mode. The Frontend API Guide's Companies section is updated. For /frontend

> ⚠ Affected by [[BD-15 Companies Backend Delivery]] (2026-12-03): Three new endpoints on backend main 490c16c (F-24's setup, BI-27): POST /businesses, PATCH /businesses/:id, POST /businesses/:id/finish; GET /businesses/:id adds setup and answers the owner their DRAFT; codes E_BUSINESS_07 (409), E_BUSINESS_08 (400, with missing). The Frontend API Guide's Companies section is updated. For /frontend

> ⚠ Affected by [[BD-23 Events During Backend Delivery]] (2026-12-01): new error code E_EVENT_09 (404, no such session at this event: unknown, another event's, or a lounge) on PUT/DELETE /events/:id/sessions/:sessionId/save; ten F-23 operations on backend main f8b2e2f (BI-26) for the endpoint table; E_RING_ACCESS_01 / E_RING_ACCESS_02 on event mode also before the event starts. For /frontend

> ⚠ Affected by [[BD-22 Events Before Backend Delivery]] (2026-12-01): Five new endpoints on backend main 01de38d (local, not pushed; the reads pushed with ea0648f), F-22 Events Before and F-21 Event Ring: GET /events, GET /events/:id, GET /events/:id/levels, GET /events/:id/questions, POST /events/:id/registrations (the free RSVP, with the attendee's own Event Ring, eventRingId on its answer). New codes E_EVENT_01, E_EVENT_02, E_EVENT_03, E_EVENT_05; a new optional Idempotency-Key header on the registration (API Conventions). Events leave "not yet available" except the team booking and paid orders. Frontend API Guide and BI-22 have the details. For /frontend

> ⚠ Affected by [[BD-16 Delegated Admins Backend Delivery]] (2026-12-01): Backend main ea0648f (F-16): five new endpoints, GET /rings/managed and GET, POST /rings/:ringId/admins, PATCH, DELETE /rings/:ringId/admins/:userId; new codes E_RING_ADMIN_01 (400), _02 (400), _03 (404), _04 (409); GET /rings/:id answers a live admin with myLevel; PATCH /rings/:id by level; the roster is the owner's and a MEMBER_MANAGER's. Shapes in BI-23 and the Frontend API Guide. For /frontend

> ⚠ Affected by [[BD-15 Companies Backend Delivery]] (2026-11-30): Four new endpoints on backend main 5260b55 (F-15 Companies): GET /businesses/mine, GET /businesses/:id, POST /businesses/:id/leave, POST /businesses/:id/organizer-request; codes E_BUSINESS_01 (404), E_BUSINESS_02 (409), E_BUSINESS_04 (409), E_BUSINESS_05 (403), E_BUSINESS_06 (409). The endpoint table and its count need updating; the Frontend API Guide has a Companies section (/frontend)

> ⚠ Affected by [[BD-20 PinCast & Nearby Backend Delivery]] (2026-11-23): /frontend: nine more endpoints on backend main ecd93c0, eight under /pincasts and GET /views/pincast/:token (a PinCast section in the Frontend API Guide), pincastToken on POST /connections/requests, GET /connections/relationship and POST /blocks, and four new codes E_PINCAST_01 (409), E_PINCAST_02 (404), E_PINCAST_03 (400), E_PINCAST_04 (404). The endpoint table, its count, the code list and not yet available: PinCast are out of date

> ⚠ Affected by [[BD-19 Discover Hub & Search Backend Delivery]] (2026-11-23): /frontend: one more endpoint, GET /search/pin-names (a Search section in the Frontend API Guide), findableByPinName on GET and PATCH /users/me, and two new codes, E_SEARCH_01 (400, under 3 letters) and E_SEARCH_02 (429, over 30 searches a minute), on backend branch BD-19/search/pin-name-search (c5bc838), not on main yet. The endpoint table, its count and the code list are out of date once it merges

> ⚠ Affected by [[Frontend API Guide]] (2026-11-09): the Frontend API Guide now has a Connections section: 13 routes on backend main (F-14, 1c460b0), with qrToken on POST /connections/requests, POST /blocks and GET /connections/relationship since ebdca36 (local, not pushed yet); DELETE /users/me ends the account's connections, requests and blocks (D-25). The endpoint count and 'not yet available: connections' are out of date (/frontend)
> ⚠ Affected by [[BD-17 Ring Invitations & Join Backend Delivery]] (2026-11-09): backend main 14c6916 (S-33 S10, S11): four new routes, GET and PUT /rings/:ringId/my-card, POST /rings/:ringId/leave, GET /rings/:ringId/colleagues; Shared with me rows gain myCardRingId and myCardRingName; new ErrorCode E_RING_MEMBER_05 (400, the picked Ring is not one of your own live Rings). The endpoint table, its count and the code list need updating (/frontend)

> ⚠ Affected by [[BD-17 Ring Invitations & Join Backend Delivery]] (2026-11-08): backend main 1c460b0 (F-17): 17 new routes under /rings (invitations, join-codes, join-requests, see BI-17) and new ErrorCodes E_RING_INVITATION_01-07, E_RING_JOIN_CODE_01-06, E_RING_JOIN_REQUEST_01-02 (not in the body until Error Contract ships); RingMemberEntity gains origin

> ⚠ Affected by [[BD-11 Rings Backend Delivery]] (2026-11-08): backend main e483d49: new ErrorCode E_RING_10 (409, disposition on a Ring that is not temporary or whose window has not ended, the default included); a boolean other than true/false and null on a PATCH field that does not clear are now 400 everywhere (/frontend)

> ⚠ Affected by [[BD-11 Rings Backend Delivery]] (2026-11-05): backend main 12172c6: new POST /rings/:id/copy (endpoint count +1), new ErrorCode E_RING_09 (409, temporary Ring as default), GET /rings/shared-with-me now { ringId, pinName, displayName, avatarUrl, expiresAt, ringName, memberCount } per person with no filters (400), the D-04 settings on RingEntity (/frontend)

> ⚠ Affected by [[BD-10 Ring Projection Backend Delivery]] (2026-11-05): LINK_TYPE has 20 values on main a249ab2: BOOKING, BEHANCE, DRIBBBLE, GITHUB, YOUTUBE added (S-17 S5)

> ⚠ Affected by [[Frontend API Guide]] (2026-11-05): new endpoints on backend main @ 80e7fa2: GET /files (the library, with usedBy) and the public GET /files/content/:token behind every signed link; url on files, avatarUrl and attachments[].url on the projection and the view (D-16). The F-04 row and the endpoint count (48) need updating (/frontend)

What a client must get right. The OpenAPI document at `/docs` is the signature; [[Frontend API Guide]] is the full explanation; **each feature's Backend Integration note** (`modules/<Module>/features/<Feature>/flow/BI-NN <Feature> Backend Integration.md`, listed below) has the screens, the calls, the flow and the errors. Base URL `/api/v1`.

> **2026-10-15 — auth is passwordless.** Every sign-up and sign-in is a 6-digit one-time code; `reset-password` and `change-password` are gone. What changed and what the client must do: [[Frontend Passwordless Migration]].

## The one concept

**You never fetch "a user's profile". You fetch a Ring projection.** Consequences:

1. The same Pin name returns a different body to different viewers. Key caches by (viewer, person).
2. A `null` field means *this Ring does not share it*, not *the person left it blank*. Render "not shared".
3. The response never tells you which Ring you are in. There is no `ringId`, and it will not appear later.
4. `GET /views/pin/:pinName` returns the same 404 for "no such name", "not shared with you" and "blocked". Show one message.

## Sessions

Access token 15 min, refresh token 7 days, **single-use and rotating**. Serialise refreshes: two concurrent refreshes kill the session. `401 E_AUTH_04` means sign in again.

Sign-up: `sign-up` → `verify-code` → `complete-registration` (pin name, no password). Sign-in: `login { identifier }` issues a code, `login/verify { identifier, code }` returns the session. `devCode` is returned on every issued code **in every environment** until delivery is wired; pre-fill it for now, but build the code screen as if it did not exist.

## Lists and errors

`{ data, meta: { total } }`, `meta.total` unpaginated, `limit` capped at 50 (a 400 above it, not a clamp). One error body `{ statusCode, message, error, path, timestamp }`; validation failures make `message` a string array; unknown body keys are a 400.

**The stable `ErrorCode` is not on the wire yet.** Services throw it, the filter drops it ([[S-87 Error Contract Story|Error Contract · S4–S8]]). Until that ships, branch on `statusCode` and the endpoint, and keep `message` display-only; the per-feature notes list the codes each endpoint will carry so the switch can be written now.

**No file bytes can be fetched.** `avatarFileId` and attachment ids have no URL ([[S-06 Files Upload Story|Files Upload · showing files]]); render placeholders.

## Endpoints by feature

| Feature | Endpoints | Status |
|---|---|---|
| [[F-02 Auth & Sign-up]] ([[BI-02 Auth & Sign-up Backend Integration\|📱]]) | `POST /auth/sign-up`, `request-code`, `verify-code`, `complete-registration`, `login`, `login/verify`, `refresh`, `logout`, `logout-everywhere` | ✅ |
| [[F-01 Account]] ([[BI-01 Account Backend Integration\|📱]]) | `GET / PATCH / DELETE /users/me` | ✅ |
| [[F-07 Profiles & Pin Name]] ([[BI-04 Profiles & Pin Name Backend Integration\|📱]]) | `GET /profiles/pin-name/:pinName/availability` (public), `GET / POST /profiles`, `GET / PATCH / DELETE /profiles/:id`, `POST /profiles/:id/default` | ✅ |
| [[F-11 Rings]] ([[BI-08 Rings Backend Integration\|📱]]) | `GET /rings`, `GET /rings/shared-with-me`, `POST /rings`, `GET / PATCH / DELETE /rings/:id`, `POST /rings/:id/default`, `POST /rings/:id/disposition` | ✅ |
| [[F-09 Ring Members]] ([[BI-06 Ring Members Backend Integration\|📱]]) | `GET / POST /rings/:ringId/members`, `PATCH / DELETE …/members/:userId`, `POST …/members/:userId/reassign` | ✅ |
| [[F-10 Ring Projection]] ([[BI-07 Ring Projection Backend Integration\|📱]]) | `GET / PATCH /rings/:ringId/projection`, `…/links`, `…/info-blocks`, `…/attachments` | ✅ |
| [[F-12 View As & Pin Views]] ([[BI-09 View As & Pin Views Backend Integration\|📱]]) | `GET /views/pin/:pinName`, `GET /views/ring/:ringId`, `GET /views/user/:userId/perspectives` | ✅ |
| [[F-04 Files Upload]] ([[BI-03 Files Upload Backend Integration\|📱]]) | `POST /files`, `GET / DELETE /files/:id` | ✅ |
| Everything else | see [[Feature Tree]] | 🟡 / ❌ |

48 endpoints in total (re-counted 2026-10-18, after the passwordless change). What is not yet available: connections, events, exhibitors, meetings, PinCast, businesses, payments, notifications, Gemma, QR token issue / resolve, device and interest management, file download by id, `ErrorCode` on the error body.

## Enums worth knowing

`RING_TYPE`: PERSONAL, CORPORATE, EVENT, MINI_EVENT, MEETING · `RING_STATUS`: ACTIVE, EXPIRED, ARCHIVED, DELETED · `RING_DISPOSITION`: UNDECIDED, KEEP, MERGE, AUTO_DELETE · `ACCOUNT_TYPE`: FREE, PRO · `LINK_TYPE`: 15 values. All enums carry stable `enumName`s in `/docs`.
