---
id: BI-26
type: backend-integration
module: events
feature: events-during
status: current
scope: feature
screens: [s53, s54, s55, s56, s58, s60]
depends: ["BD-23 Events During Backend Delivery", "FR-23 Events During Frontend Requirements"]
affects: ["FD-27 Events During Frontend Delivery"]
related: ["FR-21 Event Ring Auto-creation Frontend Requirements", "BI-22 Events Before Backend Integration", "BI-25 Event Ring Auto-creation Backend Integration", "BI-15 Badge & QR Backend Integration", "D-16 Files load from signed links that expire in 15 minutes", "D-40 The bell count, the tab cross-fade and Go Pro coming soon stay", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-45 Each attendee owns their own Event Ring", "D-51 A lead is someone who connected or met", "GET /events/:id/mode", "POST /rings/:eventRingId/pass", "GET /events/:id/exhibitors", "GET /events/:id/exhibitors/:exhibitorId", "DELETE /events/:id/exhibitors/:exhibitorId/save", "GET /events/:id/catalogue", "DELETE /events/:id/sessions/:sessionId/save", "GET /events/:id/smart-match", "E_EVENT_01", "E_EVENT_09", "E_RING_02", "E_AUTH_04"]
pending: []
created: 2026-12-01
updated: 2026-12-04
tags: [backend-integration, backend-integration/current, module/events, layer/backend]
---

# 🔌 Events During · Backend Integration

> ⚠ Affected by [[BD-53 Event Settings & Templates Backend Delivery]] (2026-12-30): main ca2d955: an event carries its access, and a part the organizer switched off is absent (levels, sessions, speakers, stands); registering, ordering and the event badge can answer E_EVENT_REGISTRATION_06 or E_EVENT_MODULE_01. The shapes are in BI-35, In the app, and BI-32

**Feature:** [[F-23 Events During]] · **Backend:** [[BD-23 Events During Backend Delivery]] · **Requirements:** [[FR-23 Events During Frontend Requirements]] · **Read first:** [[Frontend Contract]], [[Frontend API Guide]]

Written by the **backend** team for the frontend: how to call what was delivered. It matches the backend's `main` @ `f8b2e2f` (2026-12-01, pushed to `origin`). The hub, the pass, the exhibitors and the stand, the catalogue's sessions, Smart Match and the lounges' and sessions' states can be built against it today. The floor map (S4), the catalogue's products and the upgrade (S7) cannot, and are pending on [[BD-23 Events During Backend Delivery|BD-23]].

## Screens → calls

| Screen | The user does | Calls |
|---|---|---|
| [[Screen Index#s53\|s53]] | enters event mode, sees the hub | `GET /rings/:eventRingId` ✅ (the window, [[FR-21 Event Ring Auto-creation Frontend Requirements\|FR-21]]); then, once `startsAt` has passed, `GET /events/:id/mode` |
| [[Screen Index#s53\|s53]] | the Lounges tile | `lounges[]` from `GET /events/:id/mode` |
| [[Screen Index#s56\|s56]] | opens the pass | `POST /rings/:eventRingId/pass`, again 5 s before `expiresAt` |
| [[Screen Index#s54\|s54]] | the exhibitors, search, chips, *Saved* | `GET /events/:id/exhibitors?q=&tag=&hall=&saved=&limit=&skip=` |
| [[Screen Index#s55\|s55]] | opens a stand | `GET /events/:id/exhibitors/:exhibitorId` |
| s54, s55 | *Save* / unsave a stand | `PUT` / `DELETE /events/:id/exhibitors/:exhibitorId/save` |
| s55 | opens the stand's deck or plays its video | `POST /events/:id/exhibitors/:exhibitorId/views { kind: "DECK" \| "VIDEO" }`, once per open, fire and forget (since backend `main` `7b1af11`; shape and rules in [[BI-27 Exhibitor Backend Integration\|BI-27]]) |
| [[Screen Index#s58\|s58]] | the Catalogue, Schedule, search, chips | `GET /events/:id/catalogue?q=&kind=&limit=&skip=`; the *Exhibitors* chip calls `GET /events/:id/exhibitors?q=` |
| s58 | *Save* / unsave a session | `PUT` / `DELETE /events/:id/sessions/:sessionId/save` |
| [[Screen Index#s60\|s60]] | Smart Match | `GET /events/:id/smart-match?limit=&skip=` |
| [[Screen Index#s57\|s57]] | the floor map | **not available yet** (S4) |
| s53, s56 | *Upgrade access*, "Upgrade to {level} · {price}" | **not available yet** (S7): show the `upgrade` offer, no call |

## Flow

1. *Enter event mode* switches the phone's active Ring (FR-21); no call. Read the Event Ring with `GET /rings/:eventRingId`.
2. **Before `startsAt`**, call nothing of this feature: every event-mode read answers `E_RING_ACCESS_01` and the pass `E_RING_ACCESS_02` until the event starts (the Event Ring's window is the event's dates; decided 2026-12-01). Show "Opens on {startsAt}" in the event's timezone.
3. From `startsAt`: `GET /events/:id/mode` for the hub. Each tile opens its own route; the counts already match what that route lists.
4. The pass: `POST /rings/:eventRingId/pass` on opening s56, then again when `expiresAt` is 5 s away. The server answers the same code while it has more than 15 s left, so two phones agree; a call in the last 15 s gets a new code with a fresh minute.
5. Save and unsave are idempotent: send them on tap, update the row from the answer's `saved`.
6. At the Event Ring's `expiresAt`: leave event mode ([[S-62 Post-Event Story]]).

## Shapes that matter

`GET /events/:id/mode` →

```json
{
  "event": { "id": "uuid", "name": "TechSummit ’26", "startsAt": "…", "endsAt": "…", "timezone": "Asia/Beirut" },
  "pass": { "level": { "id": "uuid", "name": "Standard pass" }, "levelLabel": "Standard pass | Exhibitor · Acme | null" },
  "scheduleOpensAt": "… | null",
  "exhibitorCount": 42, "boothCount": 40, "smartMatchCount": 7,
  "lounges": [{ "id": "uuid", "name": "Investor lounge", "startsAt": "…", "endsAt": "…", "room": "Hall B | null",
    "access": { "state": "ON_PASS | CAN_BUY | LOCKED", "price": "40.00 | null", "currency": "USD | null",
      "upgrade": { "levelId": "uuid", "name": "Pro pass", "price": "140.00", "currency": "USD" } } }],
  "meetings": null,
  "upgradesOnSale": true
}
```

`pass.level` is `null` when the registration has no level. Show **`pass.levelLabel`** as the level's words (since backend `main` `5ba81b1`): the level's name, or "Exhibitor · {company}" for a stand team member ([[BI-27 Exhibitor Backend Integration|BI-27]]); `null` with no level. `pass` carries **no code**: the code comes only from the pass route. `meetings` is always `null` for now: hide the meetings counts. `upgradesOnSale: false` (production until Stripe) → "Not on sale yet".

`POST /rings/:eventRingId/pass` (no body) → 201:

```json
{
  "code": "32 base64url characters", "issuedAt": "…", "expiresAt": "… (issuedAt + 60 s)",
  "level": { "id": "uuid", "name": "Standard pass" },
  "levelLabel": "Standard pass",
  "event": { "id": "uuid", "name": "TechSummit ’26", "endsAt": "…", "timezone": "Asia/Beirut" },
  "ticket": { "type": "Standard pass", "orderRef": null, "purchasedAt": "…", "price": "0.00", "currency": "USD", "simulated": false },
  "access": { "days": ["2026-12-13", "2026-12-14"], "halls": [], "included": ["All talks", "Expo hall"], "notIncluded": ["Investor lounge"] }
}
```

Draw the QR from `code` as it is; it is not a link. Show `levelLabel` as the level's words: for a stand team member it reads "Exhibitor · {company}", `ticket.type` reads the same, and `ticket.price` and `ticket.currency` are `null` (no ticket was bought, [[BI-27 Exhibitor Backend Integration|BI-27]]). The note's date is `event.endsAt` in `event.timezone`. `orderRef` is always `null`, `simulated` always `false`, `halls` always `[]` for now.

`GET /events/:id/exhibitors` → `{ data, meta: { total } }`, `limit` 20, at most 50:

```json
{ "id": "uuid", "name": "Cedar Pay", "logoUrl": "signed, 15 min | null", "field": "Fintech | null",
  "booth": "B-12 | null", "hall": "Hall B | null", "tags": ["Fintech", "Payments"], "isSmartMatch": false, "saved": true }
```

Smart Match stands first, then by booth, then name. An empty filter value is no filter; `saved=false` is no filter. `q` matches the company name, the booth code or the booth name. `field`, `booth`, `hall` and `tags` are provisional until [[F-49 Exhibitors & Booths]]: the company's industry, the booth's code and area, the industry and activity. `isSmartMatch` is `false` until Smart Match is filled, and only a stand whose company turned on *Discoverable via Gemma* for this event is ever `true` (since backend `main` `86a4826`, [[BI-27 Exhibitor Backend Integration|BI-27]]); every other stand is listed among the rest. `discoverable` itself is never sent here.

`GET /events/:id/exhibitors/:exhibitorId` → the row above plus:

```json
{ "about": "… | null",
  "materials": [{ "id": "uuid", "label": "Deck", "filename": "deck.pdf", "mimeType": "application/pdf", "sizeBytes": 120394, "url": "signed, 15 min" }],
  "people": [] }
```

`people` is always empty for now. No Ring id, company id or open count is sent. Opening the stand counts one open for the company's booth analytics, except when the opener is the company's owner or on its team (since `7b1af11`; before, only the owner was left out). A material carries no kind: the app decides which is the deck when it reports a view.

`PUT` / `DELETE …/exhibitors/:exhibitorId/save` and `…/sessions/:sessionId/save` → 200 `{ "saved": true }` / `{ "saved": false }`, no body.

`GET /events/:id/catalogue` → `{ sessions, products }`:

```json
{
  "sessions": [{ "id": "uuid", "title": "Opening keynote", "type": "KEYNOTE", "day": "2026-12-13",
    "startsAt": "…", "endsAt": "…", "room": "Main hall | null",
    "speakers": [{ "name": "Lina Haddad", "title": "CTO, Cedar Pay | null" }],
    "access": { "state": "ON_PASS | CAN_BUY | LOCKED", "price": null, "currency": null, "upgrade": null },
    "saved": false }],
  "products": { "data": [], "meta": { "total": 0 } }
}
```

`sessions` is the whole agenda in time order, **not paged**, with no lounge (lounges are the hub's). `products` is paged by `limit` and `skip`, `{ id, name, imageUrl, exhibitorId }` each, and **always empty for now**. `kind`: `everything` (default) both, `sessions` or `products` one, `exhibitors` neither (call the exhibitors route). `q` matches a session's title, a speaker or the room. `day` is the calendar day in the event's timezone.

`access` on a session or a lounge: `ON_PASS` (price, currency, upgrade all `null`); `CAN_BUY` (its own `price` and `currency`, and `upgrade` when a higher level includes it); `LOCKED` (`upgrade` the level that adds it, or `null`). `upgrade.price` is **the difference** from my level; `upgrade.levelId` is what the upgrade route will take.

`GET /events/:id/smart-match` → `{ data, meta: { total } }`, `limit` 20, at most 50:

```json
{ "id": "uuid (the match, for Meetings later)",
  "person": { "displayName": "Omar K.", "pinName": "OmarK", "avatarUrl": "signed, 15 min | null" },
  "work": "Head of Partnerships · Cedar Pay | null",
  "booth": { "exhibitorId": "uuid", "label": "B-12" },
  "strength": "STRONG | GOOD | WEAK", "reason": "A strong fit for what you do" }
```

`booth` is `null` unless the person owns a stand you may see **and** their company turned on *Discoverable via Gemma* for this event (since `86a4826`); the person is matched either way. Ordered strongest first. Empty until Smart Match is filled ([[BD-36 Gemma AI Backend Delivery|BD-36]]).

## State to keep on the client

- Cache keys as in FR-23: `event:{id}:mode`, `event:{id}:exhibitors:{query}`, `exhibitor:{id}`, `event:{id}:catalogue:{query}`, `event:{id}:smartMatch`, `pass:{ringId}` (memory only, never on disk). All dropped at the Event Ring's `expiresAt`.
- After a save or unsave: patch the row from `saved`; drop `event:{id}:mode` only if a count shown depends on it (none does today).
- Signed links (`logoUrl`, `materials[].url`, `avatarUrl`) expire after 15 minutes (D-16): refetch, never store them.
- *Skip* on Smart Match is on the phone only; no call.

## Errors to handle

| Status | ErrorCode | Where | Meaning | Show |
|---|---|---|---|---|
| 404 | `E_RING_ACCESS_01` | every `/events/:id/…` route here | not at this event, for any reason: not registered, no Event Ring yet, **before the event starts**, after it ended, a stand not on my list | before `startsAt`: "Opens on {date}"; otherwise "Not available for this event", the same for every cause |
| 404 | `E_RING_ACCESS_02` | the pass | the Event Ring is outside its window: **before `startsAt`** or after the end | before `startsAt`: "Opens on {date}"; after: "This event has ended", then s62 |
| 404 | `E_RING_02` | the pass | not my Event Ring, or my registration is gone | leave event mode |
| 404 | `E_EVENT_01` | every route here | the event is no longer readable | "This event is no longer available", leave event mode |
| 404 | `E_EVENT_09` | save a session | not a session of this event (or a lounge) | refetch the catalogue |
| 400 | — | every route | validation: an id that is not a UUID, an unknown `kind`, `limit` above 50 | a client bug: log it |
| 401 | `E_AUTH_04` | all | session expired | sign in again |
| — | — | the pass, offline | no answer | the last code with "may be expired", retry |

`errorCode` is on every domain error's body. `E_EVENT_04` (not on sale) and `E_EVENT_06` (already at that level) are reserved for the upgrade route.

## Rules the UI must respect

- **Never before `startsAt`:** check the Event Ring's `startsAt` before any call here; the server answers 404 until then.
- **The pass's countdown follows `expiresAt`**, never a local 60 s timer; no code is ever made on the phone.
- **The states are read, never worked out:** `ON_PASS` / `CAN_BUY` / `LOCKED` and the upgrade's price come from the server. Never "with Pro", never a Pro badge (D-40).
- **No location, no distance, no Nearby by Ring:** nothing here sends or asks one.
- **Never try another Ring id after a 404**, and never guess the Event Ring from `GET /rings`: use the registration's `eventRingId` (D-45).
- **Money is a decimal string:** show it as sent.

## Not available yet

- The floor map, `GET /events/:id/floor-map` → [[S-53 Events During Story|S-53 S4]], [[F-49 Exhibitors & Booths]].
- The catalogue's products (the page is always empty) → [[S-53 Events During Story|S-53 S5]], [[F-49 Exhibitors & Booths]].
- The upgrade, `POST /events/:id/upgrades { toLevelId }`, and its simulated payment → [[S-53 Events During Story|S-53 S7]], [[BD-27 Payments & Orders Backend Delivery]].
- The people on a stand (`people` always empty) → [[F-24 Exhibitor]].
- The pass's `ticket.orderRef`, `ticket.simulated` and `access.halls` → [[F-27 Payments & Orders]], [[F-46 Event Setup & Publishing]].
- The hub's `meetings` (always `null`) → [[S-64 Meetings Story]].
- Smart Match's content (the list is empty until it is filled) → [[BD-36 Gemma AI Backend Delivery]].

## Checklist

- [x] s53 hub from `GET /events/:id/mode`, nothing called before `startsAt`
- [x] s53 lounges with their state
- [x] s56 pass from `POST /rings/:eventRingId/pass`, refetched 5 s before `expiresAt`
- [x] s54 exhibitors, search, chips, *Saved*
- [x] s55 the stand, materials
- [x] Save and unsave a stand, a session
- [x] s58 the agenda with each session's state
- [x] s60 Smart Match
- [ ] s57 floor map (S4)
- [ ] s58 products (S5)
- [ ] Upgrade access (S7)
- [ ] My meetings at the event (S-64)

## Log

- 2026-12-01 · `docs/backend/M-05-events/F-23-events-during/BD-23-shipped` · written from the backend's `main` @ `f8b2e2f` (pushed to `origin`, merge request !1): the hub, the pass (`POST`, not FR-23's `GET`), the exhibitors, the stand, saving, the catalogue's sessions, Smart Match. `current`: the frontend can build S1, S2, S3, S5, S6 and S7's states now
