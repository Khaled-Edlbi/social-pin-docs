---
id: BI-22
type: backend-integration
module: events
feature: events-before
status: current
scope: feature
screens: [s48, s49, s50, s51, s52]
depends: ["BD-22 Events Before Backend Delivery", "FR-22 Events Before Frontend Requirements"]
affects: ["FD-26 Events Before Frontend Delivery"]
related: ["FR-21 Event Ring Auto-creation Frontend Requirements", "BD-21 Event Ring Auto-creation Backend Delivery", "D-16 Files load from signed links that expire in 15 minutes", "D-43 An organizer sees only what the attendee gave at registration", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-45 Each attendee owns their own Event Ring", "GET /events", "GET /events/:id", "GET /events/:id/levels", "GET /events/:id/questions", "POST /events/:id/registrations", "E_EVENT_01", "E_EVENT_02", "E_EVENT_03", "E_EVENT_05", "E_AUTH_04"]
pending: []
created: 2026-12-01
updated: 2026-12-01
tags: [backend-integration, backend-integration/current, module/events, layer/backend]
---

# 🔌 Events Before · Backend Integration

> ⚠ Affected by [[BD-53 Event Settings & Templates Backend Delivery]] (2026-12-30): main ca2d955: an event carries its access, and a part the organizer switched off is absent (levels, sessions, speakers, stands); registering, ordering and the event badge can answer E_EVENT_REGISTRATION_06 or E_EVENT_MODULE_01. The shapes are in BI-35, In the app, and BI-32

> ⚠ Affected by [[BI-32 Tickets & Registration Backend Integration]] (2026-12-28): main at 929242b replaced the event's questions with the fixed form: GET /events/:id/questions is gone, POST /events/:id/registrations takes form and not answers, registration is on the event and its levels, paying is live through /orders, and E_EVENT_REGISTRATION_02 and E_LICENCE_06 are new refusals; BI-32 has the shapes. For /backend

> ⚠ Affected by [[QB-22 Events Before QA Backend]] (2026-12-03): QB-22 ran on backend main f8b2e2f: B1-B37 passing, no bug, nothing unmet. One line differs: Errors to handle gives 401 E_AUTH_04 for every route, but a missing or bad access token gets Nest's plain 401 with no errorCode (E_AUTH_04 is the refresh token's code). For /backend

**Feature:** [[F-22 Events Before]] · **Backend:** [[BD-22 Events Before Backend Delivery]] · **Requirements:** [[FR-22 Events Before Frontend Requirements]] · **Read first:** [[Frontend Contract]], [[Frontend API Guide]]

Written by the **backend** team for the frontend: how to call what was delivered. It matches the backend's `main` @ `01de38d` (2026-12-01, on `origin` since the push of `f8b2e2f` that day). S1, S2, S3, S5, S6 and S8 can be built against it today; S4 (team booking) and S7 (pay) cannot, and are pending on [[BD-22 Events Before Backend Delivery|BD-22]].

## Screens → calls

| Screen | The user does | Calls |
|---|---|---|
| [[Screen Index#s48\|s48]] | opens the Events tab, searches, filters | `GET /events?view=discover&q=&category=&city=&from=&to=&maxPrice=&limit=&skip=` |
| [[Screen Index#s48\|s48]] | opens *My events · N* | `GET /events?view=mine` (its `meta.total` is N) |
| [[Screen Index#s49\|s49]] | opens an event | `GET /events/:id` |
| [[Screen Index#s50\|s50]] | *Choose access*, *Compare*, *Add sessions* | `GET /events/:id/levels` |
| [[Screen Index#s50\|s50]] | *A few questions* | `GET /events/:id/questions`; the work answers from `GET /profiles` ✅ |
| s50 → [[Screen Index#s52\|s52]] | *RSVP* / *Register · Free* | `POST /events/:id/registrations` |
| [[Screen Index#s52\|s52]] | sees "You're registered" | `GET /rings/:eventRingId` ✅ ([[FR-21 Event Ring Auto-creation Frontend Requirements\|FR-21]]); level from `GET /events/:id` → `myRegistration` |
| [[Screen Index#s51\|s51]] | pays for a paid level | **not available yet** (S7) |
| s50 | *My team* | **not available yet** (S4) |

## Flow

1. s48: `GET /events` (discover). Every filter may be sent empty: an empty value is no filter.
2. s49: `GET /events/:id`. The bottom action, read in this order: `myRegistration` set → *Registered · Enter event mode*; `allSoldOut` → *Sold out*; `onSale: false` → *not on sale yet*; `fromPrice: null` → *RSVP*; else *Get tickets · From {fromPrice}*.
3. s50: `GET /events/:id/levels` on entering, then `GET /events/:id/questions`.
4. A free level: `POST /events/:id/registrations` with a fresh `Idempotency-Key` → `{ registrationId, eventRingId }` → drop `events:mine`, `event:{id}`, `rings:list` → s52 from `eventRingId`.
5. A paid level: stop at s50 for now; the order route does not exist.

## Shapes that matter

`GET /events` → `{ data: EventCard[], meta: { total } }`, `limit` default 20, at most 50:

```json
{
  "id": "uuid", "name": "TechSummit ’26",
  "coverUrl": "https://… (signed, 15 min, D-16) | null",
  "startsAt": "2026-12-13T07:00:00.000Z", "endsAt": "2026-12-14T16:00:00.000Z",
  "timezone": "Asia/Beirut", "venueName": "Seaside Arena | null", "city": "Beirut | null",
  "category": "CONFERENCE | MEETUP | EXPO | WORKSHOP | OTHER",
  "topics": ["AI", "cloud", "payments"],
  "fromPrice": "120.00 | null (free)", "currency": "USD | null",
  "myLevel": "Standard pass | null", "isPast": false,
  "contactsGoing": { "count": 5, "faces": ["≤ 3 Connections person cards"] }
}
```

`contactsGoing` is `null` when none. `fromPrice` is `null` when the cheapest level one can buy is free; `currency` is `null` only when the event has no level.

`GET /events/:id` → the card's fields plus:

```json
{
  "description": "… | null",
  "schedule": [{ "date": "2026-12-13", "sessions": [{
    "id": "uuid", "title": "Opening keynote", "type": "MINI_EVENT_TYPE",
    "startsAt": "…", "endsAt": "…", "room": "Main hall | null",
    "speakers": [{ "name": "Lina Haddad", "title": "CTO, Cedar Pay | null" }],
    "passLevels": [{ "id": "uuid", "name": "Pro pass" }], "onEveryPass": false,
    "price": "40.00 | null", "currency": "USD | null" }] }],
  "counts": { "booths": 42, "sessions": 18, "lounges": 2 },
  "lounges": [{ "id": "uuid", "name": "Founders lounge", "description": null, "startsAt": "…", "endsAt": "…", "room": null, "passLevels": [], "onEveryPass": false }],
  "myRegistration": { "levelId": "uuid", "level": "Standard pass", "badgeNumber": null, "eventRingId": "uuid | null" },
  "onSale": true, "allSoldOut": false, "amExhibitor": false
}
```

`schedule[].date` is the calendar day in the event's `timezone`. `myRegistration` is `null` unless I'm registered.

`GET /events/:id/levels` → `{ levels, sessions }`, not paged:

```json
{
  "levels": [{
    "id": "uuid", "name": "Standard pass", "description": null,
    "includes": ["All talks", "Expo hall"],
    "price": "120.00", "wasPrice": "150.00 | null", "currency": "USD", "taxIncluded": true,
    "pill": { "kind": "EARLY_BIRD | POPULAR", "endsAt": "… | null" },
    "capacityLeft": 37, "soldOut": false, "buyable": true, "onSale": true,
    "features": [{ "feature": "ENTITLEMENT_FEATURE", "quantity": null }]
  }],
  "sessions": [{ "id": "uuid", "title": "…", "type": "WORKSHOP", "startsAt": "…", "endsAt": "…", "price": "40.00", "currency": "USD", "includedIn": ["level uuid"] }]
}
```

Levels come cheapest first. `price: "0.00"` is free. `capacityLeft` is `null` when the level has no limit. `pill` is `null` when neither applies.

`GET /events/:id/questions` → `{ data: [{ id, text, kind: "TEXT | CHOICE | MULTI_CHOICE", options, required, prefillFrom: "COMPANY | ROLE | HEADLINE | null" }], meta: { total } }`, in the order asked.

`POST /events/:id/registrations`, header `Idempotency-Key: <uuid>` (optional, at most 255 characters):

```json
{ "levelId": "uuid", "answers": [{ "questionId": "uuid", "values": ["Cedar Pay"] }] }
```

→ 201 `{ "registrationId": "uuid", "eventRingId": "uuid" }`. On a free RSVP `eventRingId` is never `null`.

## State to keep on the client

- Cache keys as in FR-22: `events:list:{filters}`, `events:mine`, `event:{id}`, `event:{id}:levels`, `event:{id}:questions`.
- One `Idempotency-Key` per registration attempt, kept until the answer; reused on retry; a new one only when the level or the answers change.
- After a 201: drop `events:mine`, `event:{id}`, `rings:list`.
- `coverUrl` expires after 15 minutes (D-16): refetch, never store it.

## Errors to handle

| Status | ErrorCode | Where | Meaning | Show |
|---|---|---|---|---|
| 404 | `E_EVENT_01` | every events route | no such event: unknown, not published, or (on a registration) ended | "This event is no longer available", back to s48 |
| 409 | `E_EVENT_02` | registration | the level filled up | "Sold out while you were deciding", refetch levels, stay on s50 |
| 409 | `E_EVENT_03` | registration | already registered (and the retry carried no matching key) | "You're already registered", the action becomes *Enter event mode* |
| 400 | `E_EVENT_05` | registration | the exhibitor level | never shown: `buyable: false`, the app doesn't offer it |
| 400 | — | registration | validation: a paid level, an answer to another event's question or repeated, a choice not among the options, more than one value on a one-value question, a required question unanswered, a key too long | a client bug: log it, keep the user on s50 |
| 400 | — | `GET /events` | an unknown view or category, a bad date, a negative `maxPrice`, `limit` above 50 | a client bug |
| 401 | `E_AUTH_04` | all | session expired | sign in again; keep the chosen level |

`errorCode` is on every domain error's body. `E_EVENT_04` (not on sale), `06`, `07`, `08` are reserved for the slices still to come.

## Rules the UI must respect

- **Dates in the event's `timezone`**, never the phone's; the schedule's days are already the event's.
- **Money is a decimal string:** show it, never compute a total from floats; the server works out what is charged.
- **A free RSVP only:** send `POST /events/:id/registrations` only for a level with `price: "0.00"`, `buyable: true`, `onSale: true`, not `soldOut`.
- **Answers are sent as the user gave them.** Pre-fill only from `prefillFrom` (company, role, headline from `GET /profiles`); never pre-fill or send interests (D-43, S-89 S4). Leave an unanswered optional question out, or send it with `values: []`.
- **`eventRingId` is the user's own Event Ring** (D-45): read it with `GET /rings/:id`; never guess it from `GET /rings`.
- **Contacts going** is already filtered to people the user may see; show what comes, never count from elsewhere.

## Not available yet

- Paying for a paid level, `GET /orders/:id`, the simulated payment → [[S-49 Events Before Story|S-49 S7]], [[BD-27 Payments & Orders Backend Delivery]].
- Booking for my team, invitations, decline, the booker's view, reassign and release → [[S-49 Events Before Story|S-49 S4]], [[D-53 A freed team seat is reassigned or released and refunded|D-53]].
- `badgeNumber`: always `null`, no rule assigns one yet → [[S-49 Events Before Story|S-49 S8]].

## Checklist

- [x] s48 Discover and My events from `GET /events`
- [x] s49 from `GET /events/:id`, the bottom action from its flags
- [x] s50 levels, compare, sessions from `GET /events/:id/levels`
- [x] s50 questions from `GET /events/:id/questions`
- [x] Free RSVP with `Idempotency-Key`, then s52 from `eventRingId`
- [ ] s51 pay (S7)
- [ ] My team (S4)
- [ ] `badgeNumber` on s52

## Log

- 2026-12-01 · `docs/backend/M-05-events/F-22-events-before/BD-22-events-read-api` · written from the backend's local `main` @ `01de38d` (not pushed): the four reads (`a186503`) and the free RSVP with the Event Ring (`01de38d`). `current`: the frontend can build S1–S3, S5, S6 and S8 now
