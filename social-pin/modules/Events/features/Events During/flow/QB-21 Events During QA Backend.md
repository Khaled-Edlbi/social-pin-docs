---
id: QB-21
type: qa-backend
module: events
feature: events-during
status: passing
scope: feature
screens: [s53, s54, s55, s56, s58, s60]
depends: ["BD-23 Events During Backend Delivery", "BI-26 Events During Backend Integration", "S-53 Events During Story"]
affects: ["S-53 Events During Story"]
related: ["FR-23 Events During Frontend Requirements", "BD-18 Badge & QR Backend Delivery", "QB-16 Badge & QR QA Backend", "D-40 The bell count, the tab cross-fade and Go Pro coming soon stay", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-45 Each attendee owns their own Event Ring", "D-51 A lead is someone who connected or met", "Ring Access Model", "GET /events/:id/mode", "POST /rings/:eventRingId/pass", "GET /events/:id/exhibitors", "GET /events/:id/exhibitors/:exhibitorId", "DELETE /events/:id/exhibitors/:exhibitorId/save", "GET /events/:id/catalogue", "DELETE /events/:id/sessions/:sessionId/save", "GET /events/:id/smart-match", "BD-24 Exhibitor Backend Delivery", "BI-27 Exhibitor Backend Integration", "PATCH /businesses/:id/events/:eventId", "PUT /businesses/:id/events/:eventId/team", "E_EVENT_01", "E_EVENT_09", "E_RING_02"]
pending: []
unmet: []
created: 2026-12-03
updated: 2026-12-03
tags: [qa-backend, qa-backend/passing, module/events, layer/qa]
---

# 🧪 Events During · QA Backend

> ⚠ Affected by [[BD-53 Event Settings & Templates Backend Delivery]] (2026-12-30): main ca2d955: an event's settings switch its parts on and off (access, levels, speakers, stands, door, badge), which this run predates; no row covers a part that is off. For /qa

> ⚠ Affected by [[BD-24 Exhibitor Backend Delivery]] (2026-12-04): Since backend main 7b1af11, opening a stand in event mode no longer counts for the company's open count when the opener is on the company's team (before, only the owner was left out); the new POST /events/:id/exhibitors/:exhibitorId/views records deck and video views. Rows on the open count (B39-B41) may need a team member's open. For /qa

**Feature:** [[F-23 Events During]] · **Verifies:** [[BD-23 Events During Backend Delivery]] against [[S-53 Events During Story]] and [[FR-23 Events During Frontend Requirements]], with the shapes, errors and rules of [[BI-26 Events During Backend Integration]] · **Verdict:** Passing, 2026-12-03: B1–B63 on backend `main` `f8b2e2f`, all as expected; B11, B17, B31, B61 (changed) and B64–B67 (new) for F-24's `levelLabel` and *Discoverable* on backend `main` `6dfabe5`, all as expected

Expected behaviour of the API, as artefacts a person can check a build against: tables and diagrams, **not test code** (the specs live in the backend repo). `status: passing` or `failing` after a run; the verdict tells the PM whether the story can be fulfilled (passing with nothing pending or unmet). A failing row is one of two things: a story part the delivery does not fulfil (not built, or built other than the story says) goes in `unmet` and turns the story's badge ✕; a bug (built as asked, but it breaks) is filed against the Backend Integration and goes in `pending`, and leaves the story alone.

## Scope

**Covered:** the ten operations of [[BI-26 Events During Backend Integration|BI-26]] and what BD-23 says they decide, across S-53 S1, S2, S3, S5, S6 and S7's states:
- the attendee gate on every route: who is at the event and who is not, before, during and after its window (D-45, the decision of 2026-12-01);
- the hub, its counts against the routes they open, the lounges' states;
- the pass: its shape, its 60 s code, reuse and rotation, and what it does to the badge ([[BD-18 Badge & QR Backend Delivery|BD-18]]);
- the exhibitors: who is listed, the order, filters, paging, blocks; the stand; the open count (D-51); saving a stand;
- the catalogue's sessions, their access states and upgrade prices (D-44, never Pro), `kind` and `q`; saving a session, `E_EVENT_09`;
- Smart Match: who is listed and who never is, the order, the reason, what is never sent.

**Not covered:**
- **The floor map (S4), the catalogue's products (S5), the upgrade (S7):** not built (BD-23's `pending`). B44 checks only that the products page is empty.
- **The stand's materials from a company card Ring:** the run gives no company a card Ring with an attachment, so the rows check `materials` is `[]` when the company has none; signed links (D-16) are not checked.
- **The people on a stand, the pass's order fields and halls, the hub's meetings:** BD-23's `pending`; the rows check they read as BI-26 says (`[]`, `null`, `false`, `[]`, `null`).
- **Who fills Smart Match** ([[BD-36 Gemma AI Backend Delivery|BD-36]]): nothing writes `match_results` yet, so the run writes the matches directly; the scrubbing of private interests from a reason is the writer's and is not checked.
- **Checking a pass at the gate** ([[F-50 Check-in]]): not built.
- **The screens:** [[FD-27 Events During Frontend Delivery|FD-27]] is not done; the QA Frontend note waits for it.

**How the run is made:** over HTTP against a build of the backend started on its own, on a fresh database migrated with `prisma migrate deploy` and seeded with `pnpm db:seed` (its demo event, *TechSummit ’26*, with the Standard, Pro and Exhibitor levels, five sessions and the Founders lounge). People sign up through the OTP flow (`devCode`). What no route does yet is written to the database directly, named in its row: the event's dates, a free level, the registrations that cannot go through the free RSVP, the businesses and their stands, the blocks, the access grants and the matches. Database reads are named in their row too.

**How the first run was made,** 2026-12-03, on backend `main` `f8b2e2f`:
- **The build:** exported with `git archive`, installed from the lockfile, built and started from that copy on `localhost:3123`. Before the run, `pnpm typecheck` was clean and `pnpm test` gave 72 suites, 1,704 tests passing.
- **The database:** `social_pin_qa_f23` on the local PostgreSQL 17, 21 migrations applied with `prisma migrate deploy`, seeded with `pnpm db:seed`, dropped after the run. The seed also registers its own demo user on the Standard pass; no row reads him.
- **The people:** the fourteen of the fixture, signed up through the OTP flow; eight registered by the free RSVP.
- **Writes to the database:** the event's dates, *Community pass*, events *G* and *D*, *G*'s level and session; Dee's status and Eli's `left_at`; Bea's and Gus's registrations and Event Rings; the six companies, five booths and six stands; the two blocks; the eight matches; Bea's two grants (B50); Nova's `REJECTED` (B45).
- **Reads from the database:** the Event Rings' windows after the RSVPs, the open counts (B39–B41), `saved_exhibitors` (B42, B43, B45), `saved_mini_events` (B53, B54), `ring_qr_tokens` (B22, B29), the registration's time (B18), the sessions' days and rooms (B47, B52).
- **One run:** B1–B63 ran once, in order. The first attempt at B22 waited on a clock mistake in the run itself and was stopped before it sent anything; B22–B29 then ran once.

**The fixture.** *E* is *TechSummit ’26*, its dates set to start an hour before the run and end six hours after (written directly), and a free level *Community pass* added (`0.00`, buyable, includes "Expo hall", opens nothing). *G* is a second published event starting in two days, with a free level and one session. *D* is a draft event.

| Who | Is |
|---|---|
| Ann | registered on *E*, *Community pass*, by the free RSVP (`POST /events/:id/registrations`): her Event Ring comes from the real path |
| Bea | on *E*, *Standard pass*: registration and a live Event Ring written directly (a paid level cannot be registered over HTTP yet) |
| Cal | signed up, registered for nothing |
| Dee | registered on *E* by the free RSVP, then her registration set `CANCELLED` (written directly) |
| Eli | registered on *E* by the free RSVP, then `left_at` set (written directly) |
| Fay | registered on *G* by the free RSVP: her Event Ring starts in two days |
| Gus | on *E*, registration and an Event Ring whose window ended an hour ago (written directly) |
| Hal | registered on *E* by the free RSVP; owns **Cedar Pay** |
| Ivy | registered on *E* by the free RSVP; owns **Delta Labs**; Ann has blocked her |
| Jon | owns **Echo Studio**; registered for nothing |
| Kai | registered on *E* by the free RSVP; owns **Fox Ltd** |
| Ned | owns **Nova**; has blocked Bea |
| Lea | registered on *E* by the free RSVP |
| Max | owns **Halo**, an exhibitor on *G* |

| Stand on *E* (all written directly; every company `ACTIVE`) | Is |
|---|---|
| Cedar Pay | `APPROVED`; booth `B-12` "Cedar stand", area "Hall B"; industry "Fintech", activity "Payments"; description "Payments across borders"; **`discoverable: true`** (written directly) on a build since `86a4826`, where a stand is off by default and Smart Match marks only a discoverable stand (B31, B61, B66, B67) |
| Nova | `APPROVED`; booth `A-01`, area "Hall A"; industry "AI" |
| Echo Studio | `APPROVED`; no booth; industry "Design" |
| Delta Labs | `APPROVED`; booth `A-03`, area "Hall A" (its owner is blocked by Ann) |
| Fox Ltd | `PENDING_REVIEW`; booth `C-01` |

| Match on *E*, for Ann (written directly) | Is |
|---|---|
| Ann → Bea | `STRONG`, score 0.9, reasons `["Shared industry", "Same city"]` |
| Ann → Hal | `GOOD`, score 0.8, reasons `{ "summary": "Works on payments" }` |
| Ann → Lea | `WEAK`, score 0.4, no reasons |
| Ann → Cal | `STRONG`, score 0.95 (Cal is not at the event) |
| Ann → Ivy | `STRONG`, score 0.97 (blocked) |
| Ann → Gus | `GOOD`, score 0.7 (his Ring has ended) |
| Ann → Eli | `GOOD`, score 0.6 (he left) |
| Ann → Kai | `STRONG`, score 0.99, `DISMISSED` |

## Expected behaviour

### The attendee gate (S1, S3, D-45)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B1 | no session | each of the ten operations | 401 | ✅ |
| B2 | Ann | `GET /events/:id/mode` for an unknown event id | 404 `E_EVENT_01` | ✅ |
| B3 | Ann | `GET /events/:id/mode` and `GET /events/:id/exhibitors` for *D* (draft) | 404 `E_EVENT_01` | ✅ |
| B4 | Ann | `GET /events/not-a-uuid/mode` | 400, no code | ✅ |
| B5 | Cal (not registered) | the hub, the exhibitors, a stand, save a stand, the catalogue, save a session, Smart Match on *E* | 404 `E_RING_ACCESS_01` on all seven | ✅ |
| B6 | Dee (cancelled), Eli (left), Gus (Ring ended) | `GET /events/:id/mode` and `GET /events/:id/exhibitors` on *E* | 404 `E_RING_ACCESS_01` for each | ✅ |
| B7 | Fay, on *G* before it starts | `GET /events/:id/mode`, `/exhibitors`, `/catalogue`, `/smart-match` on *G* | 404 `E_RING_ACCESS_01` (event mode stays inside the Event Ring's window, decided 2026-12-01) | ✅ |
| B8 | the 404 bodies of B5 (Cal), B6 (Gus) and B7 (Fay) on `GET …/exhibitors` | compared | the same body but for `path` and `timestamp`: nothing tells the causes apart | ✅ |
| B9 | Ann (free RSVP) and Bea (seated) | `GET /events/:id/mode` on *E* | 200 for both | ✅ |

### The hub (S1, S7)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B10 | Ann | `GET /events/:id/mode` | 200 with exactly `event`, `pass`, `scheduleOpensAt`, `exhibitorCount`, `boothCount`, `smartMatchCount`, `lounges`, `meetings`, `upgradesOnSale`; `event` is `{ id, name, startsAt, endsAt, timezone }` of *E* | ✅ |
| B11 | Ann | the hub | `pass` is `{ level: { id, name: "Community pass" }, levelLabel: "Community pass" }` (`levelLabel` since `5ba81b1`), **no code**; `meetings: null`; `upgradesOnSale: true` (a development build) | ✅ (`6dfabe5`) |
| B12 | Ann | the hub, then `GET …/exhibitors` and `GET …/smart-match` | `exhibitorCount` equals the exhibitors' `meta.total` (3); `boothCount` is those of them with a booth (2); `smartMatchCount` equals Smart Match's `meta.total` (3) | ✅ |
| B13 | Ann | the hub | `scheduleOpensAt` is the keynote's `startsAt` (the first session that is not a lounge) | ✅ |
| B14 | Ann (*Community pass*) | the hub | `lounges` is one row, *Founders lounge*, with `room`, `access.state: LOCKED`, `upgrade` *Pro pass* at `"260.00"` `USD` (the difference from 0.00) | ✅ |
| B15 | Bea (*Standard pass*) | the hub | the lounge `LOCKED`, `upgrade` *Pro pass* at `"140.00"` (260 − 120); `pass.level.name: "Standard pass"` | ✅ |
| B16 | Ann | every body of the hub | no key named `ringId`, `eventRingId`, `userId`, `ownerUserId`, `location`, `distance` or `nearby`, at any depth | ✅ |

### The pass (S2, D-45)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B17 | Ann | `POST /rings/:eventRingId/pass` on her Event Ring, no body | 201 with `code`, `issuedAt`, `expiresAt`, `level`, `levelLabel` (`"Community pass"`, since `5ba81b1`), `event`, `ticket`, `access`; `code` is 32 base64url characters; `expiresAt − issuedAt` is 60 s; no `url`, Ring id or user id in the body | ✅ (`6dfabe5`) |
| B18 | Ann | B17's body | `level.name: "Community pass"`; `event` is `{ id, name, endsAt, timezone }`; `ticket`: `type: "Community pass"`, `orderRef: null`, `price: "0.00"`, `currency: "USD"`, `simulated: false`, `purchasedAt` her registration's time | ✅ |
| B19 | Ann | B17's body | `access.days`: each calendar day *E* touches in `Asia/Beirut`; `access.halls: []`; `access.included: ["Expo hall"]`; `access.notIncluded`: the five sessions' and the lounge's names | ✅ |
| B20 | Bea | the pass on her Event Ring | `level.name: "Standard pass"`; `notIncluded` is exactly the workshop, the investors' roundtable and the Founders lounge | ✅ |
| B21 | Ann, right after B17 | the pass again | 201, the **same** `code` and `expiresAt` | ✅ |
| B22 | Ann, with a fresh pass code that has 14 s left (46 s after it was issued) | the pass again | 201, a **new** `code` with a fresh 60 s; the earlier pass code's row has `revoked_at` set (read from the database) | ✅ |
| B23 | Ann's badge code on her Event Ring issued before B17 (`POST /rings/:ringId/qr`) | the badge issued again after B22 | the same badge token: showing the pass revoked no badge code | ✅ |
| B24 | Bea | `GET /views/qr/:token` with Ann's live pass code | 404 `E_RING_ACCESS_01`: a pass is not a badge | ✅ |
| B25 | Ann | `GET /rings/:ringId/qr/scans` on her Event Ring before and after B24 | the same `scanCount` | ✅ |
| B26 | Cal on Ann's Event Ring; Ann on a personal Ring of hers; Ann on an unknown id; Dee on her own Event Ring (cancelled) | the pass | 404 `E_RING_02` for each | ✅ |
| B27 | Fay on her Event Ring (*G* starts in two days) | the pass | 404 `E_RING_ACCESS_02` | ✅ |
| B28 | Gus on his Event Ring (ended) | the pass | 404 `E_RING_ACCESS_02` | ✅ |
| B29 | the database after B17–B22 | read `ring_qr_tokens` for Ann's Event Ring | the pass codes have `purpose = PASS`, the badge code `purpose = BADGE` | ✅ |

### The exhibitors (S3)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B30 | Ann | `GET /events/:id/exhibitors` | `{ data, meta: { total: 3 } }`: Cedar Pay, Nova, Echo Studio; not Delta Labs (blocked), not Fox Ltd (pending), not Halo (*G*'s) | ✅ |
| B31 | Ann (matched with Hal, Cedar Pay's owner); Cedar Pay discoverable (the fixture) | the list | Cedar Pay first with `isSmartMatch: true`, then Nova (`A-01`); the others `isSmartMatch: false` | ✅ (`6dfabe5`) |
| B32 | Ann | the list | each row has exactly `id, name, logoUrl, field, booth, hall, tags, isSmartMatch, saved`; Cedar Pay: `field: "Fintech"`, `booth: "B-12"`, `hall: "Hall B"`, `tags: ["Fintech", "Payments"]`; Echo Studio: `booth: null`, `hall: null` | ✅ |
| B33 | Ann | `?q=nova`, `?q=B-12`, `?q=stand` | Nova; Cedar Pay; Cedar Pay (its booth's name) | ✅ |
| B34 | Ann | `?tag=Payments`, `?hall=Hall A`, `?q=&tag=&hall=` | Cedar Pay; Nova; all three (an empty value is no filter) | ✅ |
| B35 | Ann | `?limit=1`, then `?limit=1&skip=1`, then `?limit=51` | one row each, `meta.total: 3`, the second row is Nova; then 400 | ✅ |
| B36 | Bea (Ned has blocked her) | the list | Nova is not listed; `meta.total` counts the others; `GET …/exhibitors/:nova` is 404 `E_RING_ACCESS_01` | ✅ |
| B37 | Ann | `GET …/exhibitors/:id` for Fox Ltd (pending), Halo (*G*'s), Delta Labs (blocked), an unknown id | 404 `E_RING_ACCESS_01` for each, one body | ✅ |

### The stand and its open count (S3, D-51)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B38 | Ann | `GET /events/:id/exhibitors/:cedarPay` | 200: the list row plus `about: "Payments across borders"`, `materials: []`, `people: []`; no Ring id, company id, owner id or open count | ✅ |
| B39 | Cedar Pay's `open_count` 0 before B38 | read after B38, then after a second open by Ann | 1, then 2 | ✅ |
| B40 | Hal, Cedar Pay's owner and an attendee | opens his own stand | 200; `open_count` stays 2 | ✅ |
| B41 | Cal (not at the event); Ann on Fox Ltd | the stand | 404 `E_RING_ACCESS_01`; Cedar Pay's and Fox Ltd's `open_count` unchanged | ✅ |

### Saving a stand (S3)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B42 | Ann | `PUT …/exhibitors/:cedarPay/save` twice | 200 `{ saved: true }` both times; one `saved_exhibitors` row (read); the list's Cedar Pay `saved: true`; `?saved=true` lists Cedar Pay alone; `?saved=false` lists all three | ✅ |
| B43 | Ann | `DELETE …/exhibitors/:cedarPay/save` twice | 200 `{ saved: false }` both times; no row left | ✅ |
| B44 | Ann | `PUT …/exhibitors/:foxLtd/save` | 404 `E_RING_ACCESS_01` | ✅ |
| B45 | Ann saved Nova, then Nova set `REJECTED` (written directly) | `DELETE …/exhibitors/:nova/save` | 200 `{ saved: false }`: a withdrawn stand can be taken off; Nova no longer listed | ✅ |

### The catalogue (S5, S7)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B46 | Ann | `GET /events/:id/catalogue` | `{ sessions, products }`: five sessions in time order, no lounge, not paged; `products` is `{ data: [], meta: { total: 0 } }` | ✅ |
| B47 | Ann | B46's sessions | each has `id, title, type, day, startsAt, endsAt, room, speakers, access, saved`; `day` is the session's date in `Asia/Beirut`; the keynote's `speakers` is `[{ name: "Lina Haddad", title: "CTO, Cedar Pay" }]` | ✅ |
| B48 | Ann (*Community pass*) | B46's access states | keynote, payments talk, cloud talk: `LOCKED`, `upgrade` *Standard pass* `"120.00"`; workshop: `CAN_BUY` `"40.00"`, `upgrade` *Pro pass* `"260.00"`; investors' roundtable: `CAN_BUY` `"75.00"`, `upgrade` *Pro pass* `"260.00"`. No Pro state | ✅ |
| B49 | Bea (*Standard pass*) | the catalogue | keynote, payments, cloud: `ON_PASS` with `price`, `currency`, `upgrade` all `null`; workshop `CAN_BUY` `"40.00"` with *Pro pass* `"140.00"`; roundtable `CAN_BUY` `"75.00"` with *Pro pass* `"140.00"` | ✅ |
| B50 | Bea holds a `PRO_SUBSCRIPTION` grant on the workshop and a `PURCHASE` grant on the roundtable (written directly) | the catalogue | the workshop is still `CAN_BUY` (never Pro); the roundtable is `ON_PASS` | ✅ |
| B51 | Ann | `?kind=sessions`, `?kind=products`, `?kind=exhibitors`, `?kind=nonsense` | sessions only (products empty); products only (sessions empty); neither; 400 | ✅ |
| B52 | Ann | `?q=Lina`, `?q=Workshop room`, `?q=cloud` | the keynote (a speaker); the workshop and the investors' roundtable (both in Workshop room B, read from the database); the cloud talk (its title) | ✅ |

### Saving a session (S5)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B53 | Ann | `PUT …/sessions/:keynote/save` twice, then the catalogue | 200 `{ saved: true }` both times; the keynote `saved: true`; one `saved_mini_events` row | ✅ |
| B54 | Ann | `DELETE …/sessions/:keynote/save` twice | 200 `{ saved: false }` both times | ✅ |
| B55 | Ann | `PUT …/sessions/:id/save` for the Founders lounge, *G*'s session, an unknown id | 404 `E_EVENT_09` for each | ✅ |
| B56 | Ann | `DELETE …/sessions/:unknown/save` | 200 `{ saved: false }` | ✅ |

### Smart Match (S6, D-40)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B57 | Ann | `GET /events/:id/smart-match` | 200 `{ data, meta: { total: 3 } }`: Bea, Hal, Lea in that order (`STRONG`, `GOOD`, `WEAK`) | ✅ |
| B58 | Ann | B57's rows | not Cal (not at the event), Ivy (blocked), Gus (Ring ended), Eli (left), Kai (dismissed) | ✅ |
| B59 | Ann | B57's rows | each has exactly `id, person, work, booth, strength, reason`; `person` is `{ displayName, pinName, avatarUrl }`; no user id, Ring id, `score` or percent at any depth | ✅ |
| B60 | Ann | B57's reasons | Bea: "Shared industry" (the first of the array); Hal: "Works on payments" (the summary); Lea: "Could be worth a conversation" (none stored, `WEAK`) | ✅ |
| B61 | Ann; Cedar Pay discoverable (the fixture) | B57's booths | Hal: `{ exhibitorId: Cedar Pay's id, label: "B-12" }`; Bea and Lea: `null` | ✅ (`6dfabe5`) |
| B62 | Ann | `?limit=1`, `?limit=1&skip=1` | Bea, then Hal; `meta.total: 3` both times | ✅ |
| B63 | Bea (no match, *Standard pass*, not Pro) | Smart Match | 200 `{ data: [], meta: { total: 0 } }`: no Pro gate | ✅ |

### Since F-24 S2 and S5 (backend `5ba81b1`, `86a4826`; run after B63)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B64 | Hal put on Cedar Pay's stand by its owner: `PUT /businesses/:cedarPay/events/:E/team { userIds: [Hal] }` (his visitor RSVP taken over, [[BI-27 Exhibitor Backend Integration\|BI-27]]) | Hal: `POST /rings/:eventRingId/pass` on his Event Ring, then `GET /events/:id/mode` | the pass's `levelLabel` and `ticket.type` read `"Exhibitor · Cedar Pay"`, `ticket.price` and `ticket.currency` `null`; the hub's `pass.levelLabel` the same; still his own Event Ring, no new one | ✅ (`6dfabe5`) |
| B65 | Ann, Bea | the pass and the hub | `levelLabel` is the level's name: `"Community pass"`, `"Standard pass"` | ✅ (`6dfabe5`) |
| B66 | Cedar Pay set **off**: `PATCH /businesses/:cedarPay/events/:E { "discoverable": false }` by Hal | Ann: `GET /events/:id/exhibitors`, `GET …/exhibitors/:cedarPay`, `GET /events/:id/smart-match` | Cedar Pay `isSmartMatch: false`, listed among the rest in booth order (Nova `A-01`, Cedar Pay `B-12`, Echo Studio); the stand's `isSmartMatch: false`; Hal still matched, `GOOD`, with `booth: null`; the hub's `smartMatchCount` still 3 (people) | ✅ (`6dfabe5`) |
| B67 | B66, then Cedar Pay set **on** again by the same `PATCH` with `true` | the same three reads, no restart | Cedar Pay first with `isSmartMatch: true`; Hal's `booth: { exhibitorId: Cedar Pay's id, label: "B-12" }`; no key `discoverable` on any of the three routes, in either state; no `meeting_requests` row written | ✅ (`6dfabe5`) |

## State diagram

The attendee gate, as every event-mode route asks it:

```mermaid
stateDiagram-v2
  [*] --> EventReadable: request on /events/:id/…
  EventReadable --> E_EVENT_01: unknown, draft, cancelled, archived, deleted
  EventReadable --> Registered: published or live
  Registered --> E_RING_ACCESS_01: no held registration (none, cancelled, left)
  Registered --> RingLive: held, Event Ring mine and of type EVENT
  RingLive --> E_RING_ACCESS_01: before startsAt, after expiresAt
  RingLive --> Answered: inside the window
  Answered --> [*]
```

The pass code, on one Event Ring:

```mermaid
stateDiagram-v2
  [*] --> NoCode
  NoCode --> Live: POST pass (new code, 60 s)
  Live --> Live: POST pass with > 15 s left (same code)
  Live --> Live: POST pass with ≤ 15 s left (new code, older pass codes revoked)
  Live --> Expired: 60 s pass
  Expired --> Live: POST pass (new code)
```

## Error matrix

| Situation | Status | ErrorCode | Same body as |
|---|---|---|---|
| no session | 401 | — | — |
| an id that is not a UUID, an unknown `kind`, `limit` above 50 | 400 | — | — |
| the event unknown, a draft, cancelled, archived or deleted | 404 | `E_EVENT_01` | — |
| not at the event: not registered, cancelled, left, before the start, after the end; a stand off my list | 404 | `E_RING_ACCESS_01` | every cause alike (B8, B37) |
| the pass on a Ring that is not my Event Ring, or my registration is gone | 404 | `E_RING_02` | — |
| the pass outside the Event Ring's window, before or after | 404 | `E_RING_ACCESS_02` | — |
| save a session that is not this event's, or a lounge | 404 | `E_EVENT_09` | — |

## Privacy and access checks

- A person not at the event is indistinguishable from one before or after its window, and from a stand that is hidden, pending, another event's or unknown: one `E_RING_ACCESS_01` body (B5–B8, B37).
- No Ring id, user id, company id, owner id, token hash or score crosses the wire on any route here (B16, B17, B38, B59); the only Ring id is the one in the pass's own path.
- Nothing reads or sends a location, a distance or a Nearby block (B16).
- Opening a stand counts, never names: the open count moves, nothing records who (B39–B41, D-51).
- A block either way hides the stand and the person (B30, B36, B58).
- Never Pro: no state, gate or grant from the Pro subscription changes what an attendee reads (B48–B50, B63).

## Verdict

- **Run on:** 2026-12-03 · **build:** backend `main` `f8b2e2f` (the merge of `BD-23/events/event-mode-hub`; `pnpm typecheck` clean, `pnpm test` 72 suites, 1,704/1,704) · **result:** **passing**, B1–B63 as expected.
- **Run on:** 2026-12-03 · **build:** backend `main` `6dfabe5` (local, not pushed; it holds `5ba81b1`, `86a4826` and the B-34 fix; exported alone, `pnpm typecheck` clean, `pnpm test` 81 suites, 1,953/1,953; a fresh scratch PostgreSQL 17 database, 26 migrations, seeded, the whole fixture built, dropped after) · **result:** **passing**, B11, B17, B31, B61, B64–B67 as expected, each run once in that order. B1–B10, B12–B16, B18–B30, B32–B60, B62, B63 were not re-run on this build.
- **Failing rows:** none · **story parts unmet:** none · **bugs:** none.
- **Readings on `6dfabe5` no row pins:**
  - Hal stays in Ann's Smart Match after joining Cedar Pay's stand (role `EXHIBITOR`, the same registration and Event Ring); his `booth` follows the switch.
  - Hal's pass as a stand member reads `level: null` and `access.included: []`: the fixture leaves the stand's package unset, and BD-24 says a member's level is the stand's package. A row on a stand member's access needs the package set.
  - Hal's `ticket.purchasedAt` (and the team's `onStandSince`) keep his visitor RSVP time, not the time he joined the stand, as BD-24 describes for a taken-over RSVP.
  - Hal's hub reads `exhibitorCount: 4`, `boothCount: 3` where Ann's reads 3 and 2: he has blocked nobody, so Delta Labs is on his list.
- **Corrected in this run, not a finding:** B52 first expected `?q=Workshop room` to find the workshop alone; the investors' roundtable is in Workshop room B too (read from the database), so the API was right and the row now says both. B22 was written for B17's own code; that code had lapsed by the time B22 ran, so it ran on a fresh pass code with 14 s left, which tests the same rule.
- **Error bodies:** every domain error carried its code as `errorCode`: `E_EVENT_01`, `E_EVENT_09`, `E_RING_ACCESS_01`, `E_RING_ACCESS_02`, `E_RING_02`. The 400s and 401s carry no code. The one `E_RING_ACCESS_01` body reads "This profile is not shared with you", the engine's shared copy, on event routes too; the app shows its own copy (BI-26).
- **Delivery:** matches [[BD-23 Events During Backend Delivery]] and [[BI-26 Events During Backend Integration]] on everything run. Two readings no row pinned:
  - a stand with no booth comes after the stands with one (Echo Studio last for Ann; for Bea, Delta Labs `A-03`, Cedar Pay `B-12`, then Echo Studio);
  - the pass's `access.days` was `["2026-12-03"]` for an event set to run from an hour before the run to six hours after, in `Asia/Beirut`.
- **Badge (QB-16's flag):** B23–B25 and B29 check the `purpose` change on this build: the badge token stayed the same, a pass code opened no card, the scan count did not move, and the codes carry `BADGE` and `PASS`. The whole of [[QB-16 Badge & QR QA Backend]] was not re-run.
- **Waiting:**
  - BD-23's `pending`: the floor map, the catalogue's products and the upgrade (rows come when they are built), the stand's people, the pass's order fields and halls, the hub's meetings.
  - The stand's materials from a company card Ring (*Not covered*).
  - S-53 also needs a QA Frontend note, which waits on [[FD-27 Events During Frontend Delivery]].

## Log

- 2026-12-03 · `docs/qa/M-05-events/F-23-events-during/QB-21-first-run` · written (B1–B63) from S-53, BD-23 and BI-26, and run on the backend's `main` @ `f8b2e2f`: passing, no bug, nothing unmet. B52's expectation corrected (the roundtable shares Workshop room B)
- 2026-12-03 · flagged [[BD-23 Events During Backend Delivery]]: QB-21 Events During QA Backend written and passing on backend main f8b2e2f (B1-B63, one run, no bug, nothing unmet). Not pinned by a row: a stand with no booth lists after the stands with one; the one E_RING_ACCESS_01 body reads 'This profile is not shared with you' on event routes too. B23-B25 and B29 also cover the badge's purpose change. For /backend
- 2026-12-03 · `docs/qa/M-05-events/F-23-events-during/QB-21-f24-rows` · the two [[BD-24 Exhibitor Backend Delivery]] flags taken up: `levelLabel` on the pass and the hub (backend `5ba81b1`): B11 and B17 now expect it, B64 (a stand team member's "Exhibitor · Cedar Pay", no price) and B65 (the level's name for everyone else) added; Smart Match marks only a discoverable stand (`86a4826`): the fixture's Cedar Pay set discoverable, B31 and B61 now say so, B66 (off: `isSmartMatch` false, Hal's `booth` null, still matched) and B67 (on again, no restart, `discoverable` never on these routes, no meeting request) added. The eight rows ⬜ and one `pending` entry until a run on `6dfabe5` or later; the note shows Partial. The flags cleared.
- 2026-12-03 · `docs/qa/M-05-events/F-23-events-during/QB-21-f24-run` · B11, B17, B31, B61 and B64–B67 run on backend `main` `6dfabe5` (exported alone, a fresh scratch database with the whole fixture, `pnpm test` 81 suites / 1,953 tests): all eight passing, no bug, nothing unmet. `pending` cleared; the note is Passing with nothing waiting on F-24. Four readings no row pins, in the verdict.
