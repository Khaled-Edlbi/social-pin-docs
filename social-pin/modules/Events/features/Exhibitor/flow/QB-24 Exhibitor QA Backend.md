---
id: QB-24
type: qa-backend
module: events
feature: exhibitor
status: failing
scope: feature
screens: [s63, s64, s65]
depends: ["BD-24 Exhibitor Backend Delivery", "BI-27 Exhibitor Backend Integration", "S-59 Exhibitor Story"]
affects: ["S-59 Exhibitor Story"]
related: ["FR-24 Exhibitor Frontend Requirements", "BI-21 Companies Backend Integration", "BI-26 Events During Backend Integration", "QB-25 Post-Event QA Backend", "D-42 An organizer is an approved company", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-51 A lead is someone who connected or met", "D-52 Each stand team member gets their own Event Ring and pass", "POST /businesses", "PATCH /businesses/:id", "POST /businesses/:id/finish", "GET /businesses/:id", "GET /businesses/:id/events/:eventId/team", "PUT /businesses/:id/events/:eventId/team", "GET /businesses/:id/event-invitations", "POST /businesses/:id/event-invitations/:eventId/accept", "PATCH /businesses/:id/events/:eventId", "GET /businesses/:id/events/:eventId/analytics", E_BUSINESS_01, E_BUSINESS_05, E_BUSINESS_07, E_BUSINESS_08, E_BUSINESS_09, E_EXHIBITOR_01, E_EXHIBITOR_02, E_EXHIBITOR_03, E_EXHIBITOR_04, E_EXHIBITOR_05, E_EVENT_01, E_EVENT_04, E_FILE_04]
pending: []
unmet: ["[[BD-24 Exhibitor Backend Delivery]]: S3 · the story says accepting pays the booth price through the same checkout as tickets (S-69, D-44); delivered: a paid booth's accept is refused 403 E_EVENT_04, no order, payment.status always NONE, until F-27 (B35)"]
created: 2026-12-03
updated: 2026-12-04
tags: [qa-backend, qa-backend/failing, module/events, layer/qa]
---

# 🧪 Exhibitor · QA Backend

> ⚠ Affected by [[BD-53 Event Settings & Templates Backend Delivery]] (2026-12-30): main ca2d955: an event's settings switch its parts on and off (access, levels, speakers, stands, door, badge), which this run predates; no row covers a part that is off. For /qa


**Feature:** [[F-24 Exhibitor]] · **Verifies:** [[BD-24 Exhibitor Backend Delivery]] against [[S-59 Exhibitor Story]] and [[FR-24 Exhibitor Frontend Requirements]], with the shapes and codes of [[BI-27 Exhibitor Backend Integration]] · **Verdict:** Failing on 2026-12-04, on one story part unmet: S3's paid booth (B35, until F-27). Full re-run of B1–B70 on backend `main` `6dfabe5`: every row as written, no bug; B57–B59 re-run on `7b1af11`: deck and video views now counted, S6 met. The one bug, [[B-34 Discoverable switch turns on for any string|B-34]] (B51), fixed and closed

Expected behaviour of the API, as artefacts a person can check a build against: tables and diagrams, **not test code** (the specs live in the backend repo). `status: passing` or `failing` after a run; the verdict tells the PM whether the story can be fulfilled (passing with nothing pending or unmet). A failing row is one of two things: a story part the delivery does not fulfil (not built, or built other than the story says) goes in `unmet` and turns the story's badge ✕; a bug (built as asked, but it breaks) is filed against [[BI-27 Exhibitor Backend Integration]] and goes in `pending`, and leaves the story alone.

## Scope

**Covered:** the exhibitor's side of S-59 as the backend built it, part by part:

| Part | Backend commit | Written up in |
|---|---|---|
| S1 business account setup | `490c16c` (origin `main`) | BD-24, BI-27 |
| S2 the team on the stand | `5ba81b1` (origin `main`) | BD-24, BI-27, BI-26 |
| S3 the booth: invitation, answer, file requests | `056bbe7` (origin `main`) | not yet: the backend report of 2026-12-03 |
| S5 discoverable via Gemma | `86a4826` (local `main`, not pushed) | not yet: the backend report |
| S6 booth analytics and leads | `3f453a7` (local `main`, not pushed) | not yet: the backend report |

A run takes **one build that holds all five**: `3f453a7` or later. The run of 2026-12-03 used `3f453a7` (local `main`).

**Known before the run, and recorded as `unmet` by it** (not built, against the story):

- **S3 paid booth:** the story says accepting pays through the shared checkout (S-69, D-44). The build refuses a paid accept with 403 `E_EVENT_04` and writes nothing until [[F-27 Payments & Orders]] exists; `payment.status` is always `NONE`. Rows B35, B36.
- **S3 organizer side:** inviting, pricing, assigning the booth and requesting files are the Dashboard's ([[F-49 Exhibitors & Booths]]), not built; invitations exist only through the seed. Not this story's part, so not `unmet`: the rows use the seed.
- **S6 deck and video views** read 0: nothing records them (materials are signed links, the video an outside URL). Row B57.
- **S6 "met" leads:** no service creates meetings yet (S-64), so every lead is `CONNECTED`. Row B62 checks the connected half; the met half waits for S-64.

**Not covered here:**

- **S4 incoming meetings:** the Meetings story's (S-64), not built.
- **The exhibitor tools on s49:** the panel is frontend; the stand's own API is [[F-23 Events During]]'s.
- **Smart Match's matcher** (BD-36): nothing fills `match_results`, so S5's effect on a suggestion is checked through the filter the routes apply (B54–B56), not through a real match.
- **The organizer's lead counts** (F-51): not built.
- **What the screens show** (s63 steps, s64 invitation rows, s65 tiles, the share sheet): QA Frontend, after [[FD-28 Exhibitor Frontend Delivery]].

## How to run

- **The build:** export the commit alone with `git archive`, install from the lockfile, `pnpm typecheck` and `pnpm test`, start the built API on a free local port (`API_PREFIX=api`). Routes under `/api/v1`, signed in through the real auth routes.
- **The database:** a fresh local PostgreSQL, `prisma migrate deploy` (the four migrations above among them), `pnpm db:seed` **just before** the S3 rows: the seed puts the two demo invitations back to INVITED each time. Dropped after the run.
- **The people:** Omar (`omar@socialpin.test`, owner of Khalil Freight, business `…031`, paid booth 900.00 USD, booth A07 "Main hall", request "Trade licence" `…051`); Sara (`sara@socialpin.test`, owner of Azzam Trading, business `…032`, free booth, request "Logo for the floor map" `…052`); a third signed-up user with no company (Rami below); a colleague who joins through the card Ring's invitation (Lina below).
- **The event:** TechSummit '26 from the seed. Rows that need the event over or not over say so; set its dates in the scratch database for those.

## Expected behaviour

### Business account setup (S1)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B1 | Rami owns no business | `POST /businesses` `{ name, website }` | 201 `{ businessId, ringId, status: "DRAFT" }`; the company and its card Ring (`CORPORATE`) both exist, Rami owns both | ✅ |
| B2 | Rami owns a draft (B1) | `POST /businesses` again | 409 `E_BUSINESS_07`; nothing new written | ✅ |
| B3 | the step 1 write fails after the company row (forced in the scratch DB) | `POST /businesses` | neither the company nor the Ring is left behind (both or neither) | ✅ |
| B4 | Rami's draft | `PATCH /businesses/:id` with step fields and `setupStep: 3` | 200; the fields saved; `setupStep` 3 | ✅ |
| B5 | `setupStep` is 3 | `PATCH` with `setupStep: 2` | `setupStep` stays 3 (never lowers) | ✅ |
| B6 | Rami's draft | `PATCH` with a logo `fileId` that is not Rami's | 400 `E_FILE_04` | ✅ |
| B7 | Rami's draft, `industry`, `email` or `about` empty | `POST /businesses/:id/finish` | 400 `E_BUSINESS_08`, `missing` names exactly the empty required fields | ✅ |
| B8 | every required field set | `POST …/finish` | 201 `{ businessId, ringId, status: "ACTIVE" }` | ✅ |
| B9 | the company is ACTIVE | `POST …/finish` again | 201, same answer (idempotent) | ✅ |
| B10 | Rami's draft | Rami: `GET /businesses/:id` | 200 with `setup` (the step reached) | ✅ |
| B11 | Rami's draft | Omar: `GET`, `PATCH`, `finish` | 404 `E_BUSINESS_01` on each, same body as an unknown id | ✅ |
| B12 | Rami's company set PENDING_REVIEW, REJECTED or SUSPENDED in the DB | Rami: `GET`, `PATCH`, `finish` | 404 `E_BUSINESS_01` on each; `POST /businesses` still 409 `E_BUSINESS_07`; `GET /businesses/mine` tells Rami it exists | ✅ |
| B13 | an ACTIVE company with a member (Lina, B15) | Lina: `PATCH /businesses/:id` | 403 `E_BUSINESS_05` | ✅ |

### The team on the stand (S2 · D-52)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B14 | Rami's draft company | Lina accepts an invitation to its card Ring | no `BusinessMember` written (only an ACTIVE company takes members) | ✅ |
| B15 | Rami's company ACTIVE | Lina accepts an invitation to its card Ring | `BusinessMember` ACTIVE with `joinedAt`; the company on Lina's `GET /businesses/mine` | ✅ |
| B16 | B15 | Lina reads the card Ring | she sees it as a member does; no membership row of her own is sent | ✅ |
| B17 | Rami's company exhibits at the event, APPROVED | Rami: `GET /businesses/:id/events/:eventId/team` | 200, the stand list with `editable: true` | ✅ |
| B18 | B17 | Rami: `PUT …/team` `{ userIds: [Lina] }` | 200; Lina registered at the event as `EXHIBITOR`, with **her own Event Ring and pass**, no ticket, no order | ✅ |
| B19 | B18 | Lina reads her pass and event mode | `levelLabel` is "Exhibitor · {company}" | ✅ |
| B20 | B18 | `PUT …/team` `{ userIds: [] }` | Lina's registration cancelled; her Event Ring kept | ✅ |
| B21 | — | `PUT` with someone not on the team | 400 `E_BUSINESS_09`, `userIds` names them; nothing written | ✅ |
| B22 | someone on another company's stand at this event, or registered in another role | `PUT` with them | 409 `E_EXHIBITOR_04`, `userIds` names them; nothing written | ✅ |
| B23 | `PUT` with 51 people | — | 400 validation; nothing written | ✅ |
| B24 | the exhibitor is not APPROVED (DRAFT from the seed) | `GET …/team` · `PUT …/team` | `GET` 200 with `editable: false`; `PUT` 409 `E_EXHIBITOR_03` | ✅ |
| B25 | the event is over | `PUT …/team` | 404 `E_EVENT_01` | ✅ |
| B26 | the company has no exhibitor record at the event | `GET …/team` | 404 `E_EXHIBITOR_02` | ✅ |
| B27 | Lina (member, not owner) | `GET …/team` · `PUT …/team` | 403 `E_BUSINESS_05` | ✅ |
| B28 | Omar (not part of Rami's company) | `GET …/team` | 404 `E_BUSINESS_01` | ✅ |

### The booth: invitation, answer, files (S3)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B29 | seeded; Omar | `GET /businesses/:omarCo/event-invitations` | 200 `{ data, meta: { total } }`; the row has `status: INVITED`, `boothPrice: "900.00"`, `currency: "USD"`, `payment.status: NONE`, `booth: { code: "A07", hall: "Main hall" }`, `dates { startsAt, endsAt, timezone }`, one file request with `file: null`, `discoverable: false` | ✅ |
| B30 | seeded; Sara | `GET …/event-invitations` | the free row: `boothPrice: "0.00"`, `booth: null` | ✅ |
| B31 | Sara | `GET /businesses/:omarCo/event-invitations` | 404 `E_BUSINESS_01` | ✅ |
| B32 | an invitation withdrawn (record REJECTED or CANCELLED while INVITED, set in the DB) | the list · accept | not listed · 404 `E_EXHIBITOR_02` | ✅ |
| B33 | a DRAFT company (under review, rejected or suspended are 404 `E_BUSINESS_01`, as B12) | the list · accept · decline · file `PUT` | 200 `{ data: [], meta: { total: 0 } }` · 404 `E_EXHIBITOR_02` on each, nothing written | ✅ |
| B34 | Sara's free invitation | `POST …/event-invitations/:eventId/accept` | 201 the row `ACCEPTED`; the exhibitor `APPROVED`; no order; Sara's stand team `GET` now `editable: true` | ✅ |
| B35 | Omar's paid invitation | `POST …/accept` | 403 `E_EVENT_04`; nothing written (still INVITED, `payment.status: NONE`). **Against S3's "accepting pays through the same checkout"**: `unmet` until F-27 | ✕ unmet: 403 `E_EVENT_04` as written, nothing written, orders 0; the story part not built (the same on `6dfabe5`, 2026-12-04) |
| B36 | — | after B35 | no order exists for the booth; the booth is not sold as a ticket on s50's level list | ✅ |
| B37 | B34 | `POST …/accept` or `…/decline` again | 409 `E_EXHIBITOR_01`; nothing changes | ✅ |
| B38 | two answers at once on one invitation | both sent together | one 201, one 409 `E_EXHIBITOR_01` | ✅ |
| B39 | re-seeded; Omar | `POST …/decline` | 201 `DECLINED`; the exhibitor `CANCELLED`; the booth stays assigned | ✅ |
| B40 | the event over | accept · decline | 404 `E_EVENT_01`; the list still answers 200 | ✅ |
| B41 | re-seeded; Omar uploads a file with `POST /files` | `PUT …/file-requests/:requestId` `{ fileId }` | 200 `{ id, label, dueAt, file: { name, url } }`; `url` a signed link that opens for 15 minutes; no file id sent | ✅ |
| B42 | B41 | `PUT` again with another file | the new file replaces the old; the organizer's review back to `PENDING`, its notes cleared (DB) | ✅ |
| B43 | — | `PUT` with Sara's file id | 400 `E_FILE_04` | ✅ |
| B44 | — | `PUT` with Sara's request id on Omar's invitation | 404 `E_EXHIBITOR_05` | ✅ |
| B45 | the invitation DECLINED (B39) | `PUT …/file-requests/…` | 404 `E_EXHIBITOR_02` | ✅ |
| B46 | B41's file deleted | the list | the request reads `file: null` again; the request itself kept | ✅ |
| B47 | — | any S3 route | no route or field to message the organizer | ✅ |

### Discoverable via Gemma (S5)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B48 | a new exhibitor record | the invitation row | `discoverable: false` (default off) | ✅ |
| B49 | Omar | `PATCH /businesses/:id/events/:eventId` `{ discoverable: true }` | 200 `{ businessId, eventId, discoverable: true }`; only that column written; no exhibitor id sent | ✅ |
| B50 | B49 | the same `PATCH` again | 200, same answer | ✅ |
| B51 | — | `PATCH {}` · `{ discoverable: "yes" }` · an extra field | 400 validation | ✅ on `6dfabe5` (QA re-test, with B48–B56): every non-boolean 400, the column unchanged; `true` / `false` 200. Failed on `3f453a7` (`"yes"`, `"false"`, `"no"`, `"0"`, `1` turned the switch on): [[B-34 Discoverable switch turns on for any string\|B-34]], fixed |
| B52 | the exhibitor DRAFT, CANCELLED, or the event over | `PATCH` | 200 (settable in any status, before or after the event) | ✅ |
| B53 | Lina · Sara · no record at the event | `PATCH` | 403 `E_BUSINESS_05` · 404 `E_BUSINESS_01` · 404 `E_EXHIBITOR_02` | ✅ |
| B54 | a match of the viewer owns an APPROVED stand, `discoverable: false` (match row put in the DB) | `GET /events/:id/smart-match` · `GET /events/:id/exhibitors` | the card's `booth` is `null`; the stand not in the Smart Match group, `isSmartMatch: false`; the person still matched | ✅ |
| B55 | the same, switched on | the same reads, no restart | `booth` names the stand; the stand in the Smart Match group; `discoverable` itself never on these routes | ✅ |
| B56 | the switch on, then off | `meeting_requests` before and after | no meeting request written by the switch or by anything else on its behalf | ✅ |

### Booth analytics and leads (S6 · D-51)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B57 | Sara's stand APPROVED, the event under way; a visitor scans the company card Ring's QR; another opens the stand in event mode; Sara opens it herself; the visitor who opened it reports a deck view and a video view (`POST /events/:id/exhibitors/:exhibitorId/views { kind: "DECK" }`, then `"VIDEO"`, since `7b1af11`); Sara reports a deck view of her own stand | `GET /businesses/:id/events/:eventId/analytics` | `qrScans` 1 and `ringOpens` 1 in the right local hour; Sara's own open not counted; the visitor's two views answer 201 `{ counted: true }`, Sara's 201 `{ counted: false }`; `deckViews` 1 and `videoViews` 1, in the same local hour | ✅ on `7b1af11`: all four counts 1, all in local hour 14; Sara's open and own view wrote nothing. Before: ✕ unmet on `3f453a7` and `6dfabe5` (deck and video views 0, the S6 count not built) |
| B58 | B57 | `analytics_events` rows in the DB | `actor_id` null on every row, the `FILE_DOWNLOADED` and `VIDEO_CLICKED` rows included | ✅ (`7b1af11`: 4 of 4 rows, `QR_SCANNED`, `RING_OPENED`, `FILE_DOWNLOADED`, `VIDEO_CLICKED`, `actor_id` null) |
| B59 | — | the analytics answer | `day`, `timezone`, `days`, the four totals and `byHour` with 24 rows; no field holds a person, an id or a name | ✅ |
| B60 | — | `?day=` omitted before, during, after the event · a day outside it · `?day=2026-02-30` | the first, today's, the last day · zero counts · 400 validation | ✅ |
| B61 | a scan with the stand not APPROVED, or outside the event's hours | analytics | not counted | ✅ |
| B62 | a visitor sends Sara a connection request from event mode (`eventId`) and she accepts; another connects with her outside event mode | `GET …/leads` | one lead, `via: "CONNECTED"`, `at` the accept time; the one outside event mode not a lead | ✅ the connected half; "met" not exercisable until meetings exist (S-64) |
| B63 | a connection between two people on the team | leads | not a lead | ✅ |
| B64 | a lead whose card shows Sara no email | leads · `leads.csv` | no `email` key in the JSON; the CSV's email cell empty | ✅ |
| B65 | — | a lead on the wire | only `name`, `pinName`, `fields` (headline, role, company, location, email, phone, links, each only when the card shows it), `via`, `at`; no user, Ring or link id, no birthdate, gender, bio, avatar | ✅ |
| B66 | 3 leads | `GET …/leads?limit=2` · `?limit=51` | 2 rows, `total: 3`, newest first · 400 validation | ✅ |
| B67 | — | `GET …/leads.csv` | 200 `text/csv; charset=utf-8`, attachment `leads.csv`, header `name,pinName,headline,role,company,location,email,phone,links,via,at`, every lead, CRLF, no BOM | ✅ |
| B68 | a lead's card headline starts with `=` or a phone `+971…` | the CSV | the cell starts with `'`; a cell with a comma or quote is quoted | ✅ |
| B69 | a lead blocked with Sara, or an account not ACTIVE | leads | left out | ✅ |
| B70 | Lina · Omar · no record | analytics, leads, CSV | 403 `E_BUSINESS_05` · 404 `E_BUSINESS_01` · 404 `E_EXHIBITOR_02` | ✅ |

## State diagram

The company (S1):

```mermaid
stateDiagram-v2
  [*] --> DRAFT: POST /businesses (company + card Ring)
  DRAFT --> DRAFT: PATCH (setupStep only rises)
  DRAFT --> ACTIVE: finish, required fields set
  DRAFT --> DRAFT: finish, 400 E_BUSINESS_08
  ACTIVE --> ACTIVE: finish again (idempotent)
```

The invitation and the exhibitor record (S3):

```mermaid
stateDiagram-v2
  [*] --> INVITED: the organizer invites (seed today), exhibitor DRAFT
  INVITED --> ACCEPTED: accept, free booth, exhibitor APPROVED
  INVITED --> INVITED: accept, paid booth, 403 E_EVENT_04
  INVITED --> DECLINED: decline, exhibitor CANCELLED
  ACCEPTED --> ACCEPTED: any answer, 409 E_EXHIBITOR_01
  DECLINED --> DECLINED: any answer, 409 E_EXHIBITOR_01
```

A stand team member at the event (S2): put on the list → `EXHIBITOR` registration with their own Event Ring and pass → taken off the list → registration cancelled, Event Ring kept.

## Error matrix

| Situation | Status | ErrorCode | Same body as |
|---|---|---|---|
| A second business, any status | 409 | `E_BUSINESS_07` | — |
| *Finish* with required fields empty | 400 | `E_BUSINESS_08` (+ `missing`) | — |
| Someone else's draft, a company not part of, unknown id, a company under review / rejected / suspended | 404 | `E_BUSINESS_01` | each other |
| Part of the company, not its owner | 403 | `E_BUSINESS_05` | — |
| A file not mine (logo, setup files, a file request) | 400 | `E_FILE_04` | — |
| Stand team: someone not on the team | 400 | `E_BUSINESS_09` (+ `userIds`) | — |
| Stand team: someone on another stand or in another role | 409 | `E_EXHIBITOR_04` (+ `userIds`) | — |
| Stand team `PUT`: exhibitor not APPROVED | 409 | `E_EXHIBITOR_03` | — |
| An event a visitor cannot open; answering or `PUT` after its end | 404 | `E_EVENT_01` | each other |
| No exhibitor record at the event; an invitation withdrawn; a company not ACTIVE; a file request on a declined invitation | 404 | `E_EXHIBITOR_02` | each other |
| The invitation already answered (also the loser of a race) | 409 | `E_EXHIBITOR_01` | — |
| A paid booth's accept (no checkout yet) | 403 | `E_EVENT_04` | — |
| No such file request on this invitation | 404 | `E_EXHIBITOR_05` | — |

## Privacy and access checks

- **Owner only:** every S2, S3, S5 and S6 route refuses a member (403 `E_BUSINESS_05`) and a stranger (404 `E_BUSINESS_01`, the same body as an unknown company). A draft is nobody's but its owner's.
- **Counts, never names (D-51):** no analytics field holds a person; `analytics_events.actor_id` is null on every booth row; nobody is listed for opening the Ring.
- **Leads show only what the card shows (D-51):** a key absent when the lead's card doesn't show it to the owner; no email unless shown; the allow-list never lets out birthdate, gender, marital status, bio, avatar or any id.
- **No ids out:** no exhibitor id on S3, S5 or S6; no file id on a file request.
- **The switch never acts for the company:** S5 writes one column and no meeting request.

## Verdict

- Run on: 2026-12-03 · build: backend `main` `3f453a7` (local, exported alone with `git archive`; `typecheck` clean, `pnpm test` 80 suites / 1,940 tests passing, `nest build` clean) on a scratch PostgreSQL 17 database (`prisma migrate deploy`, 26 migrations, the four of 2026-12-03 among them; `pnpm db:seed` clean, re-run before each S3 batch; dropped after) · result: **failing** · failing rows: B35 and B57 (story parts unmet); B51 failed, then passed on re-test · story parts unmet: S3 the paid booth's checkout, S6 deck and video views · bugs: [[B-34 Discoverable switch turns on for any string]], closed fixed
- Re-test of B51 on 2026-12-03 · build: backend `main` `6dfabe5` (local; the B-34 fix `84dfb1d`; `pnpm test` 81 suites / 1,953 tests) on a scratch database, migrated, seeded and dropped after · result: **passed**, as recorded on [[B-34 Discoverable switch turns on for any string|B-34]]. The other rows were not re-run on `6dfabe5`; the fix touched only the `discoverable` DTO.
- QA re-test of B51 and S5's rows B48–B56 on 2026-12-03 · build: backend `main` `6dfabe5` (local, exported alone; `typecheck` clean, `pnpm test` 81 suites / 1,953 tests, `nest build` clean) on a fresh scratch PostgreSQL 17 database (26 migrations, seeded, dropped after) · result: **passing**, 9 of 9. B51: `"yes"`, `"false"`, `"true"`, `"no"`, `"0"`, `1`, `0`, `""`, `null`, `{}` each 400 "discoverable must be a boolean value", an extra field 400, the column unchanged every time; `true` and `false` 200 and set it. B48–B56 as on `3f453a7`: off by default, one column written and no exhibitor id, settable in DRAFT, CANCELLED and after the event, member 403 / stranger 404 / no record 404, Smart Match's `booth` and `isSmartMatch` follow the switch with no restart, `meeting_requests` stays 0. No regression.
- **Full re-run on 2026-12-04** · build: backend `main` `6dfabe5` (local `3f453a7` plus the B-34 fix `84dfb1d`, exported alone; `typecheck` clean, `pnpm test` 81 suites / 1,953 tests, `nest build` clean) on a fresh scratch PostgreSQL 17 database (26 migrations, `pnpm db:seed` clean, re-run before each S3 batch; dropped after) · rows: B1–B70 against the note's current text, each once, in order, except B13 after B15, B26 first in S2, and S3 in three seeded batches · result: **failing**, on the two story parts only: B35 and B57 behave as written and stay `unmet`; the other 68 rows ✅, B33 (DRAFT) and B51 (B-34's fix) included · bugs: none.
  - **Differences from `3f453a7`:** B51 now passes; B33 passes as narrowed (and also covers accept, decline and the file `PUT`: 404 `E_EXHIBITOR_02`); test counts 81 / 1,953 instead of 80 / 1,940. Every other row gave the same result; only the seeded event's dates moved a day (the seed places it relative to the day it runs).
  - Local `main` has since moved to `60a52c3` (B-33's connection fixes); that build was not tested.
- **Re-run of B57–B59 on 2026-12-04** · build: backend `main` `7b1af11` (`60a52c3` plus the deck and video views `7749976`, exported alone; `typecheck` clean, `pnpm test` 81 suites / 1,974 tests, `nest build` clean) on a fresh scratch PostgreSQL 17 database (27 migrations, seeded, dropped after) · result: **passing**, 3 of 3. B57: a visitor's deck and video views `{ counted: true }`, the owner's own view `{ counted: false }` with nothing written; `qrScans`, `ringOpens`, `deckViews`, `videoViews` 1 each, all in local hour 14. B58: 4 of 4 booth rows with `actor_id` null. B59: the shape unchanged. **S6's `unmet` line cleared.** Also seen, not rows: a non-attendee's view is 404 `E_RING_ACCESS_01` (the stand read's body), a bad or missing `kind` and an extra `materialId` 400, no token 401, nothing written on any refusal. Not covered: a team member who is not the owner (the new team rule was seen for the owner only).
- **As expected (first run, `3f453a7`):** the other 67 rows, every privacy and access check (member 403, stranger 404 with the unknown company's body on all ten owner routes; no person, id or name in analytics, `actor_id` null; leads only what the card shows; no exhibitor or file id).
- **Not exercisable yet:** the "met" half of the leads (no meetings until S-64); B62 checked the connected half.
- **S-59 is not ready to fulfil:** one part unmet, S3's paid booth (it waits on F-27); S4 has no exhibitor route (S-64's); S-59 also needs a QA Frontend after [[FD-28 Exhibitor Frontend Delivery]].
- **Seen in passing, outside these rows:** `GET /businesses/mine` answers `meta.ownsBusiness: false` while `ownedBusinessId` is set for a company under review: the backend answered that this is [[BI-21 Companies Backend Integration|BI-21]]'s documented contract (true only when `ACTIVE`); the "Exhibitor team" level reads `onSale: true` beside `buyable: false` on `GET /events/:id/levels`.

## Log

- 2026-12-03 · `docs/qa/M-05-events/F-24-exhibitor/BD-24-qb-draft` · written as a draft from S-59 S1, S2, S3, S5, S6, BD-24 and BI-27 (S1, S2) and the backend reports of 2026-12-03 for S3, S5, S6: 70 rows, all ⬜; the paid booth (B35), deck and video views (B57) and the met half of the leads named as known gaps. Not run: the S5 and S6 commits are not on origin and the migrations are not applied.
- 2026-12-03 · flagged [[M-05 Events Module]]: QB-24 is written; the F-24 row's QA Backend link still reads the plain name and should be [[QB-24 Exhibitor QA Backend]] (the build warns). For /pm
- 2026-12-03 · `docs/qa/M-05-events/F-24-exhibitor/QB-24-run-failing` · run on backend `main` `3f453a7` (local, scratch database): **failing**. 67 rows as expected; B51 failed and is filed as [[B-34 Discoverable switch turns on for any string]] (against BI-27, for `/backend`); B35 and B57 recorded in `unmet` (S3 paid booth until F-27, S6 deck and video views); B33 narrowed to a DRAFT company (my row expected too much: under review, rejected and suspended are 404 `E_BUSINESS_01`, as B12 says). The pending migrations and push entries cleared (the run used the local build and a scratch database). Flagged [[BI-21 Companies Backend Integration]].
- 2026-12-03 · flagged [[BI-21 Companies Backend Integration]]: the QB-24 run on backend 3f453a7 saw GET /businesses/mine answer meta.ownsBusiness false while ownedBusinessId and ownedBusinessStatus are set, for a company under review, rejected or suspended. Not a QB-24 row: check whether that is the contract. For /backend
- 2026-12-03 · `docs/qa/M-05-events/F-24-exhibitor/QB-24-b34-closed` · B51 re-tested on backend `main` `6dfabe5` (the B-34 fix): passed. [[B-34 Discoverable switch turns on for any string]] `ready` → `done`, `resolution: fixed`, on khaled's word. `pending` cleared: B-34 closed, and S3, S5, S6 now written up in [[BD-24 Exhibitor Backend Delivery]] and [[BI-27 Exhibitor Backend Integration]] (the backend's flag cleared). Still **failing** on the two `unmet` story parts (B35, B57).
- 2026-12-03 · `docs/qa/M-05-events/F-24-exhibitor/QB-24-b51-retest` · QA's own re-test on backend `main` `6dfabe5`, a fresh scratch database: B51 and the S5 rows B48–B56 **passing**, 9 of 9, no regression. B-34 stays closed. Still **failing** on B35 and B57 (`unmet`).
- 2026-12-04 · `docs/qa/M-05-events/F-24-exhibitor/QB-24-full-rerun` · full re-run of B1–B70 on backend `main` `6dfabe5` (exported alone, a fresh scratch database, `pnpm test` 81 suites / 1,953 tests): 68 rows ✅, no bug; B35 and B57 as written, the two story parts still not built. Stays **failing** on `unmet` alone; `pending` empty. The deck and video views (B57) are being built on backend branch `events/F-24/deck-video-views`; B57 is re-run when it lands.
- 2026-12-04 · `docs/qa/M-05-events/F-24-exhibitor/QB-24-b57-met` · B57 rewritten for the views (`POST /events/:id/exhibitors/:exhibitorId/views`, the owner's own view not counted) and B58 for the view rows; B57–B59 re-run on backend `main` `7b1af11` (exported alone, a fresh scratch database, `pnpm test` 81 suites / 1,974 tests): **3 of 3 passing**. S6's `unmet` line removed; the [[BD-24 Exhibitor Backend Delivery]] flag cleared. Still **failing** on B35 alone (S3's paid booth, until F-27).
