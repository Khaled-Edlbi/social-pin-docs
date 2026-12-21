---
id: BI-16
type: backend-integration
module: connections
feature: connections
status: current
scope: feature
screens: [s11, s15, s17, s19, s38, s44, s45, s46, s47, s68]
depends: ["BD-14 Connections Backend Delivery", "FR-14 Connections Frontend Requirements"]
affects: ["FR-14 Connections Frontend Requirements"]
related: ["S-23 Connections Story", "D-10 Connect sends what the requester already has", "D-13 The requester sees a declined request", "D-14 Shared with me lists people, never the Ring", "D-15 Several Rings per connection, remove or disconnect", "D-16 Files load from signed links that expire in 15 minutes", "D-17 Requests expire after 30 days, optional note, ask again at once", "D-23 A count of mutual connections, events where both were visible", "D-24 One pending request per pair", "D-26 A disconnect is not announced", "D-27 Sent keeps declined and expired requests for 30 days", "D-29 Connection detail opens a member who is not a connection", "D-12 The badge QR is a socialpin.me link", "D-25 A deleted account's connections, requests and blocks end silently", "BI-06 Ring Members Backend Integration", "BI-09 View As & Pin Views Backend Integration", "BI-15 Badge & QR Backend Integration", "Frontend Contract", "GET /views/qr/:token", "DELETE /users/me", E_BADGE_01, "POST /connections/requests", "GET /connections/requests", "DELETE /connections/requests/:id", "POST /connections/requests/:id/accept", "POST /connections/requests/:id/decline", "GET /connections/relationship", "GET /connections/count", "GET /connections", "GET /connections/:userId", "DELETE /connections/:userId", "POST /blocks", "GET /blocks", "DELETE /blocks/:id", "GET /views/pin/:pinName", "GET /rings", "POST /rings/:ringId/members", E_CONNECTION_01, E_CONNECTION_02, E_BLOCK_01, E_BLOCK_02, E_RING_02, E_RING_05, "D-59 The badge code changes every 60 seconds", "D-60 Auto-accept is a per-Ring switch, off by default", "D-63 Accept puts a person in several Rings at once", "D-64 A deleted request shows as declined", "B-36 Relationship and block by Pin name refuse a stranger who can open the Core card", "D-62 Signed-in people may open a stranger's Core Ring"]
pending: []
created: 2026-11-08
updated: 2026-12-21
tags: [backend-integration, backend-integration/current, module/connections, layer/backend]
---

# 🔌 Connections · Backend Integration

> ⚠ Affected by [[FD-13 Connections Frontend Delivery]] (2026-11-09): the client follows every Checklist row on social_pin f70c791: relationship after the view picks the button; 201 and 200 both sent, a 409 re-reads; Connect again with againFor, no 30-day count on the phone; one accept call then s47 from its answer; decline after the 5-second Undo; Contacts search on the server, debounced; a block drops the Connections caches; no Ring name, colour or type to the person in it. Tick the Checklist (/backend)

> Blocked by default until [[BD-14 Connections Backend Delivery]] is `done` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-14 Connections]] · **Backend:** [[BD-14 Connections Backend Delivery]] · **Read first:** [[Frontend Contract]], [[Frontend API Guide]]

Written by the **backend** team for the frontend: how to call what was delivered. It matches backend `main` `ebdca36` (local, not pushed yet): F-14 merged as `25fcc8c` in `1c460b0`, with F-18 and F-17 on either side, then the scanned-badge addressing (`6361710`) and D-25's account deletion (`ebdca36`) on 2026-11-09. **Since 2026-12-21, backend local `main` `b9cdcfa`** (not pushed): accept into several Rings (S-23 S18, D-63), 10 minutes of grace on the `qrToken` calls (D-59) and Connect accepted at once on a code with auto-accept on (D-60). **Since local `main` `5e40fab`** (2026-12-21, not pushed): relationship and block by Pin name follow the card's own rule ([[B-36 Relationship and block by Pin name refuse a stranger who can open the Core card|B-36]]). Every route is under `/api/v1`, bearer-authenticated, and acts for the signed-in user.

## Screens → calls

| Screen | The user does | Calls |
|---|---|---|
| [[Screen Index#s44|s44]] Scanned Pin, opened by Pin name | the card opens | `GET /views/pin/:pinName`, then `GET /connections/relationship` `?pinName=` for the button |
| [[Screen Index#s44|s44]] Scanned Pin, opened by scan | the card opens | `GET /views/qr/:token` ([[BI-15 Badge & QR Backend Integration]]), then `GET /connections/relationship` `?qrToken=` for the button |
| [[Screen Index#s44|s44]] | *Connect* | `POST /connections/requests` `{ pinName, note? }`, or `{ qrToken, note? }` on a card opened by scan |
| [[Screen Index#s44|s44]] | *Requested* → *Cancel request* | `DELETE /connections/requests/:id` (the `requestId` from relationship) |
| [[Screen Index#s44|s44]] | *Declined* / *Expired* → *Connect* | `POST /connections/requests` `{ againFor: requestId, note? }` |
| [[Screen Index#s44|s44]] | *Accept* (they asked) | opens s46 for relationship's `requestId` |
| [[Screen Index#s44|s44]] ⋯ | *Block* | `POST /blocks` `{ pinName }`, or `{ qrToken }` on a card opened by scan |
| [[Screen Index#s45|s45]] Incoming · N | the tab | `GET /connections/requests` `?direction=incoming&limit=&skip=` |
| s53 Event mode | *Connect* to someone at the event | `POST /connections/requests` with `eventId` added (F-25, `main` `b0a41db`, fixed by B-33 on `60a52c3`): tagged with the event only while both are at it, else sent untagged, never refused; the sender's answer never says which ([[BI-28 Post-Event Backend Integration|BI-28]]) |
| s62 → [[Screen Index#s46|s46]] The recap's follow-ups | *Review* | `GET /connections/requests` `?direction=incoming&eventId=` (F-25): only the requests sent from that event; `eventId` works with `incoming` only, with `sent` it is a 400 |
| [[Screen Index#s45|s45]] Sent · N | the tab | `GET /connections/requests` `?direction=sent&limit=&skip=` |
| [[Screen Index#s45|s45]] Sent row | *Cancel* / *Connect* again | `DELETE /connections/requests/:id` / `POST /connections/requests` `{ againFor: id }` |
| [[Screen Index#s45|s45]] Incoming row | ✕ *Decline* (after the 5-second Undo) | `POST /connections/requests/:id/decline` |
| [[Screen Index#s45|s45]] Incoming row | tap the row | `GET /views/user/:userId/perspectives` with `from.userId` |
| [[Screen Index#s46|s46]] Accept into a Ring | the Ring list | `GET /rings` (filter live Rings on the phone; `memberCount` is there) |
| [[Screen Index#s46|s46]] | *Accept & add to {n} Rings* | `POST /connections/requests/:id/accept` `{ rings: [{ ringId, startsAt?, expiresAt? }] }` (or `{ ringIds, startsAt?, expiresAt? }` when they share one window) |
| [[Screen Index#s45|s45]] Incoming row | *Delete* (S19) | `POST /connections/requests/:id/decline`, the same call: the sender sees `DECLINED` (D-64) |
| [[Screen Index#s38|s38]] / [[Screen Index#s68|s68]] Contacts | list, search, *No Ring yet* | `GET /connections` `?q=&noAccess=&limit=&skip=` |
| [[Screen Index#s68|s68]] Me | "N connections" | `GET /connections/count`, or `meta.total` of `GET /connections` `?limit=1` |
| [[Screen Index#s38|s38]], [[Screen Index#s11|s11]] | pending count | `meta.total` of `GET /connections/requests` `?direction=incoming&limit=1` |
| [[Screen Index#s47|s47]] Connection detail | opens | `GET /connections/:userId` |
| [[Screen Index#s47|s47]] | tick / untick / window | `POST /rings/:ringId/members` `{ userId }`, `DELETE /rings/:ringId/members/:userId`, `PATCH /rings/:ringId/members/:userId` ([[BI-06 Ring Members Backend Integration]]) |
| [[Screen Index#s47|s47]] | *Disconnect* | `DELETE /connections/:userId` |
| [[Screen Index#s47|s47]] ⋯ | *Block* | `POST /blocks` `{ userId }` |
| [[Screen Index#s19|s19]] step 2 | search my connections | `GET /connections` `?q=`, and `noAccess=true` for *No Ring yet* |
| [[Screen Index#s68|s68]] Blocked people | list, *Unblock* | `GET /blocks`, `DELETE /blocks/:id` |

## Flow

1. **Open a card by Pin name or by scan**, then ask where you stand: `GET /connections/relationship` `?pinName=` or `?qrToken=` (whichever the card was opened with) → `{ state, requestId }`. Both 404 the same way when the card is not available; show the card's "This profile isn't available to you".
2. **Connect**: `POST /connections/requests` `{ pinName, note? }` or `{ qrToken, note? }` → **201** (new) or **200** (yours was already pending: the same request). Show *Requested* only after the answer. By a `qrToken` whose code has auto-accept on, the answer's `status` is **`ACCEPTED`**: you are connected and in their Ring already (never named); show *Connected*, skip steps 3–4.
3. **The receiver** sees it on Incoming, opens s46, picks one Ring or several, and accepts. One call does all of it: every membership, the connection, the Rings kept private; all or none. Open s47 from the answer.
4. **The requester** refetches: the request leaves Sent, relationship reads `CONNECTED`, and the person appears on Shared with me (`GET /rings/shared-with-me`, unchanged).
5. **Decline** closes it as `DECLINED`; the requester sees it on Sent and on the card, and may ask again at once with `againFor`.
6. **Disconnect** or **Block** end it. Neither is announced.
7. **An account deleted** (`DELETE /users/me`, D-25) ends its connections, closes its pending requests both ways and removes its blocks, in the same call, silently: on the other side the person leaves Contacts, the count, Incoming, Sent and Blocked people on the next fetch, and their detail answers 404 `E_CONNECTION_02`.

## Shapes that matter

A request. `from` on Incoming only (with the requester's `userId`); `to` on Sent and on the send answer (never a `userId`). No field ever names a Ring. `source` is `PIN_NAME` or, for one sent from a card opened by scan, `SCAN` (show "Scanned your badge" on the Incoming row). On Sent and the send answer it is always how I addressed the person, never `EVENT`; on Incoming a request sent from an event we were both at reads `EVENT` (F-25, [[B-33 A request is tagged with the event when the other person is not at it|B-33]]), and the connection it becomes reads `EVENT` for both.

```json
{
  "id": "6c1e…",
  "status": "PENDING",
  "note": "We met at TechSummit",
  "source": "PIN_NAME",
  "createdAt": "2026-11-08T09:41:22.104Z",
  "expiresAt": "2026-12-08T09:41:22.104Z",
  "to": { "displayName": "Sam Kassem", "pinName": "samkassem", "avatarUrl": "https://…/files/content/…" }
}
```

Where you stand with the card (`state`: `NONE`, `REQUESTED`, `DECLINED`, `EXPIRED`, `CONNECTED`, `THEY_ASKED`):

```json
{ "state": "THEY_ASKED", "requestId": "9a0d…" }
```

The accept body takes **exactly one of** (since `b9cdcfa`):

```json
{ "rings": [ { "ringId": "a1…", "expiresAt": "2027-01-31T00:00:00.000Z" }, { "ringId": "b2…" } ] }
{ "ringIds": ["a1…", "b2…"], "startsAt": null, "expiresAt": null }
{ "ringId": "a1…", "startsAt": null, "expiresAt": null }
```

`rings` gives each Ring its own window; `ringIds` shares the top-level one; `ringId` is the old one-Ring form (deprecated, still works). Top-level `startsAt` / `expiresAt` fill in for a Ring that names none; `null` means until removed. 1–20 Rings, none twice.

The accept answer (to the receiver only):

```json
{
  "connection": { "userId": "…", "displayName": "Maya Fadel", "pinName": "mayafadel", "avatarUrl": null,
                  "connectedAt": "2026-11-08T10:02:11.000Z", "source": "PIN_NAME", "ringCount": 2 },
  "memberships": [ { "id": "…", "ringId": "a1…", "userId": "…", "status": "ACTIVE", "addedById": "…", "origin": "PLACED",
                     "startsAt": null, "expiresAt": "2027-01-31T00:00:00.000Z", "createdAt": "…", "updatedAt": "…" },
                   { "id": "…", "ringId": "b2…", "…": "…" } ],
  "membership": { "id": "…", "ringId": "a1…", "…": "…" }
}
```

`memberships` follows the order sent; `membership` is the first (deprecated, for older apps). `origin` is how the person came into the Ring (`PLACED`, `INVITATION`, `JOIN_CODE`, `JOIN_REQUEST`); an accept always makes `PLACED`, and a membership the person already had keeps its own. It is the owner's: never show it to the person.

A contact (a `GET /connections` row) is `connection` above. Connection detail adds `mutualCount` and `memberships`; `connectedAt` and `source` are `null` for a member of your Rings who is not a connection (D-29):

```json
{ "userId": "…", "displayName": "Maya Fadel", "pinName": "mayafadel", "avatarUrl": null,
  "connectedAt": "2026-11-04T10:00:00.000Z", "source": "PIN_NAME", "mutualCount": 4,
  "memberships": [ { "ringId": "…", "status": "ACTIVE", "startsAt": null, "expiresAt": null, "createdAt": "…" } ] }
```

A block row: `{ id, displayName, pinName, avatarUrl: null, blockedAt }`. Lists are `{ data, meta: { total } }`, `limit` ≤ 50, `skip`.

## State to keep on the client

- The card keeps **what it was opened with** (the Pin name, or the scanned token: everything after `https://socialpin.me/q/`, as is) and sends that same key with relationship, *Connect* and *Block*, never both. Never hold the other person's user id before the accept: no response gives you one.
- Key requests by their own `id`, contacts and details by `userId`, blocks by their `id`; never by Pin name.
- Refetch the lists after every write. **On a block, drop** the contacts list, both request lists, that detail, Shared with me and every cached view of that person. On sign-out, drop everything.
- The pending count: refetch on focus, at most once a minute.

## Errors to handle

The error body carries `errorCode` (since backend `70068f3`, [[S-87 Error Contract Story|Error Contract]]): `{ statusCode, errorCode, message, error, path, timestamp }`; branch on `errorCode`. A validation 400 has no `errorCode` and `message` is a list.

| Status | ErrorCode | Meaning | Show |
|---|---|---|---|
| 404 | `E_RING_ACCESS_01` | relationship, send, ask again, block, by Pin name or `qrToken`: no such Pin, not shared with you, blocked either way, or a token that is malformed, unknown, expired, reset or rotated, or whose Ring ended or whose owner's account is gone (one body, the card's) | "This profile isn't available to you"; the button back to *Connect* |
| 429 | `E_BADGE_01` | relationship, send, block by `qrToken`: more than 20 scans or refused tokens in a minute by this account | "Slow down"; try again after a minute ([[BI-15 Badge & QR Backend Integration]]) |
| 409 | `E_CONNECTION_01` | send: already connected | the button becomes *Connected* |
| 409 | `E_CONNECTION_REQUEST_03` | send: they asked you first (D-24); the body carries their `requestId` | open s46 on that `requestId` (relationship's `THEY_ASKED` gives it too) |
| 404 | `E_CONNECTION_REQUEST_01` | cancel, accept, decline, `againFor`: no such request, or not yours | refetch, no error |
| 409 | `E_CONNECTION_REQUEST_02` | cancel, accept, decline: answered, cancelled or expired; send by `qrToken` with auto-accept on: your pending request was cancelled meanwhile | refetch; on s46 "This request is no longer open" |
| 400 | `E_CONNECTION_REQUEST_04` | send: your own Pin name or your own badge | not reachable from the app (your card is a preview) |
| 400 | `E_CONNECTION_REQUEST_05` | accept: any Ring's `expiresAt` not after now and after its `startsAt`; nothing is written | inline under that Ring's *Expires* |
| 404 | `E_RING_02` | accept: one of the Rings is gone, ended or archived; nothing is written | "That Ring isn't available any more", refetch `GET /rings` |
| 403 | `E_RING_05` | accept: you don't administer one of the Rings; nothing is written | the same, refetch |
| 409 | `E_RING_MEMBER_04` | accept, or send by `qrToken` with auto-accept on: this person cannot be added (a block) | "Can't add this person", never why |
| 404 | `E_CONNECTION_02` | detail, disconnect: not a contact or member of your Rings (disconnected, blocked, deleted) | "This person isn't in your contacts any more", back to Contacts |
| 404 | `E_BLOCK_02` | block by `userId`: not someone you can block from here; by any key: yourself (your own badge included) | refetch |
| 404 | `E_BLOCK_01` | unblock: no such block of yours | refetch, no error |
| 400 | validation (`message` is an array) | not exactly one of `rings` / `ringIds` / `ringId` on accept, or more than 20 Rings, or one twice; not exactly one of `qrToken` / `pinName` / `againFor` on send, `qrToken` / `pinName` / `userId` on block, `pinName` / `qrToken` on relationship; a `qrToken` over 128 characters; a note over 200, `direction` missing, `noAccess` not `true`/`false`, `limit` over 50, `eventId` not a UUID or sent with `direction=sent` | inline |

## Rules the UI must respect

- **Status codes**: send and block answer 201 when they made something and 200 when it already existed; both are success. Cancel, disconnect and unblock answer **204**; decline answers **200** with no body; accept answers 201.
- **Who you can ask by Pin name** (since backend `main @ 198d76f`, 2026-11-25; [[B-30 Connect from a Discover search row is refused for a person you can't already open|B-30]]): someone whose card you can open, or anyone the Discover search can show you: "Let people find me by Pin name" on, no block either way, and the Pin name is their main one (the one the search lists). So a stranger connects from a search row ([[BI-19 Discover Hub & Search Backend Integration|BI-19]]) as well as by scan. Anyone else answers the card's 404, one body. `GET /connections/relationship?pinName=` and *Block* by `pinName` follow the **card's** rule, not the search's: exactly who `GET /views/pin/:pinName` lets open the card (since `5e40fab`, [[B-36 Relationship and block by Pin name refuse a stranger who can open the Core card|B-36]]), so a stranger whose Core card opens because the person left *Signed-in people may open my Core Ring* on ([[D-62 Signed-in people may open a stranger's Core Ring|D-62]]) gets the button's state and can block. Anyone the card would refuse gets the card's 404, so a stranger you asked from a search row whose card does not open still answers 404 there; their Sent row's `to` has the Pin name only.
- **After a scan**: send the token the card was opened with. Whoever the scan let open the card may Connect and Block from it, without being in any of the person's Rings (D-10, D-28). A badge token works for **10 minutes after you scanned it**, even once the badge shows a newer code (D-59, [[BI-15 Badge & QR Backend Integration]]); a static code works while it is on. Past that, or once the owner resets the badge, the three calls answer the card's 404, so keep *Connect* off 10 minutes after the scan. **Auto-accept** (the Ring's switch, or a static code's own): Connect by that token answers `status: "ACCEPTED"`, connected and in the Ring at once; by Pin name it is always a request. Refused tokens count toward the same 20-a-minute limit as the resolve (429 `E_BADGE_01`); successful calls do not.
- **A note** is trimmed; an empty one is no note; over 200 characters is a 400. Show it as plain text, never as a link.
- **Sent** returns `PENDING`, `DECLINED` and `EXPIRED`; a declined or expired row for 30 days after it ended, then it is gone. Count nothing on the phone.
- **Expiry**: a request lapses 30 days after it was sent (`expiresAt`). It leaves Incoming at once and reads `EXPIRED` on Sent.
- **The person on a row** is the card you may see: someone who asked you shows their public card; someone who shares with you, the card they share with you (the same Ring their Shared with me row opens: one you joined knowingly if there is one, else the one they put you in first); anyone else only their Pin name (`displayName` and `avatarUrl` null: show the Pin name and initials).
- **Contacts search** (`q`) matches the name or Pin name you see, among your contacts only; never filter the loaded page yourself.
- **`ringCount` 0** is *No access*: a contact in none of your live Rings.
- **Detail's `memberships`** are your Rings only, oldest first; "What they can see" is the oldest live one's projection (`GET /rings/:ringId/projection`). `mutualCount` 0 hides the row.
- **Disconnect** is only for a contact (`connectedAt` set); a member who is not a connection has no *Disconnect*.
- **Block by `userId`** works for a contact, a member of your Rings or someone in your Incoming; from a card, block by `pinName` or `qrToken`.
- **A deleted account** disappears from every list on the next fetch (D-25); nothing says why.
- **Unblock restores nothing.**
- **Never tell the other person**: no copy says they were disconnected, blocked or removed.

## Not available yet

- `relationship` **on the views** themselves: it is its own call, `GET /connections/relationship` → [[FR-12 View As & Pin Views Frontend Requirements|FR-12]].
- `source` other than `PIN_NAME` and `SCAN`, `eventName`, `eventRingId` and the event filter on Incoming → [[S-23 Connections Story|Connections · S15]] (v1).
- Rings you administer listed on s46 → [[S-31 Delegated Admins Story]] (accept already allows them).
- A photo on Blocked people (`avatarUrl` is always null).
- Names on a Ring's roster (s15) → [[FR-09 Ring Members Frontend Requirements|FR-09]]; first-Ring order on `/views/pin` and the perspectives → [[FR-12 View As & Pin Views Frontend Requirements|FR-12]]; notifications → [[S-96 Notifications Story]]; Gemma's suggested Ring → [[S-89 Gemma AI Story|Gemma AI · S7]].

## Checklist

- [ ] The card calls relationship after the view and picks the button from `state`.
- [ ] *Connect* treats 201 and 200 as sent; a 409 refetches relationship.
- [ ] Sent's *Connect* again uses `againFor`; nothing on the phone counts the 30 days.
- [ ] s46 sends one accept call with every picked Ring (`rings` or `ringIds`) and opens s47 from its answer; no optimistic accept.
- [ ] *Connect* by `qrToken` reads `status`: `ACCEPTED` shows *Connected*.
- [ ] Decline waits for the 5-second Undo on the phone, then sends.
- [ ] Contacts search goes to the server, debounced.
- [ ] A block drops every Connections cache.
- [ ] No screen shows a Ring's name, colour or type to the person in it.
- [ ] A card opened by scan sends its `qrToken` with relationship, *Connect* and *Block*; *Connect* off 10 minutes after the scan; a 429 shows "Slow down".

## Log

- 2026-12-21 · `docs/backend/M-02-connections/F-14-connections/BD-14-shipped` · checked against backend local `main` `b9cdcfa` (not pushed): accept takes `rings[]`, `ringIds[]` or `ringId`, all or none, and answers `memberships[]` (S-23 S18, D-63); *Delete* on Incoming is the decline call (S19, D-64); the `qrToken` calls accept a badge code for 10 minutes after the scan (D-59) and Connect answers `ACCEPTED` on a code with auto-accept on (D-60). Screens, flow, shapes, errors, rules and checklist updated
- 2026-12-21 · `docs/backend/M-02-connections/F-14-connections/BD-14-pin-name-core-ring` · checked against backend local `main` `5e40fab` (not pushed): [[B-36 Relationship and block by Pin name refuse a stranger who can open the Core card|B-36]] fixed, relationship and block by Pin name follow `/views/pin`'s rule (D-62). QB-15's flag answered: `origin` on accept's `memberships[]`, `errorCode` on every error body and `requestId` on the 409 (since `70068f3`); the *Not available yet* line on them removed
- 2026-12-21 · flagged [[FD-13 Connections Frontend Delivery]]: /frontend: on backend local main 5e40fab (B-36): relationship and Block by pinName answer whoever GET /views/pin opens the card for, a stranger's open Core card included (D-62). The 409 E_CONNECTION_REQUEST_03 carries requestId and every error body errorCode (since 70068f3); accept's memberships[] carry origin
