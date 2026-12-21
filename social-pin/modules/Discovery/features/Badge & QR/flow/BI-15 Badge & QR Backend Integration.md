---
id: BI-15
type: backend-integration
module: discovery
feature: badge-qr
status: current
scope: feature
screens: [s34, s43, s44, s56]
depends: ["BD-18 Badge & QR Backend Delivery", "FR-18 Badge & QR Frontend Requirements", "S-37 Badge & QR Story"]
affects: ["FR-18 Badge & QR Frontend Requirements"]
related: ["POST /rings/:ringId/qr", "POST /rings/:ringId/qr/reset", "GET /rings/:ringId/qr/scans", "GET /views/qr/:token", "GET /views/ring/:ringId", "GET /views/pin/:pinName", "E_RING_02", "E_RING_03", "E_BADGE_01", "BI-09 View As & Pin Views Backend Integration", "D-10 Connect sends what the requester already has", "D-11 The badge code stays the same for its day", "D-12 The badge QR is a socialpin.me link", "D-28 Scan someone in is not in the MVP", "D-35 A join code can be shown as a QR", "FR-14 Connections Frontend Requirements", "BI-16 Connections Backend Integration", "POST /connections/requests", "POST /blocks", "GET /connections/relationship", "PATCH /rings/:ringId/qr", "GET /qr/static", "POST /qr/static", "PATCH /qr/static/:id", "GET /q/:token", "E_BADGE_02", "E_BADGE_03", "D-59 The badge code changes every 60 seconds", "D-60 Auto-accept is a per-Ring switch, off by default", "D-61 Three free static codes on socialpin.me links", "B-35 Badge and static code switches turn on for any value", "S-87 Error Contract Story"]
pending: []
created: 2026-11-08
updated: 2026-12-21
tags: [backend-integration, backend-integration/current, module/discovery, layer/backend]
---

# 🔌 Badge & QR · Backend Integration

> ⚠ Affected by [[FD-16 Badge & QR Frontend Delivery]] (2026-11-09): the app sends the resolve token through Uri.encodeComponent (unchanged for a well-formed token); Connect, Block and the relationship by qrToken are built and read the 400 "qrToken should not exist" as coming soon until ebdca36 is deployed
**Feature:** [[F-18 Badge & QR]] · **Backend:** ✅ [[BD-18 Badge & QR Backend Delivery]] · **Read first:** [[Frontend Contract]], [[Frontend API Guide]], [[BI-09 View As & Pin Views Backend Integration]]

Written by the **backend** team for the frontend: how to call what was delivered. **`current`:** matches backend `main` `ebdca36` (local, not pushed yet): the badge module from `FR-18/badge/qr-token-issue-resolve` (`a566a2e`, in `1c460b0`), and since 2026-11-09 Connect, Block and the relationship by the scanned token (`FR-14/connection/scan-token`, `2a1821b`). **Since 2026-12-21: backend local `main` `b9cdcfa`** (not pushed): the 60-second code and 10 minutes of grace (S16, D-59), auto-accept (S17, D-60), static codes, the `/q/<token>` page and the app-link files (S18, D-61). **Since local `main` `5e40fab`** (2026-12-21, not pushed): the switches take booleans only ([[B-35 Badge and static code switches turn on for any value|B-35]]).

## Screens → calls

| Screen | The user does | Calls |
|---|---|---|
| [[Screen Index#s34\|s34]] Badge | opens the badge, or picks another Ring | `POST /rings/:ringId/qr` → draw the QR from `url` |
| s34 | *Reset code* (after the confirm) | `POST /rings/:ringId/qr/reset` → redraw from the new `url` |
| s34 | sees the scan count | `GET /rings/:ringId/qr/scans` on badge open, no polling |
| s34 | the countdown reaches zero | `POST /rings/:ringId/qr` again → redraw in place |
| s34 | *Accept scans automatically* on or off | `PATCH /rings/:ringId/qr { autoAccept }`; the value comes back on every `POST /rings/:ringId/qr` |
| s34 | *Static codes · {n} of 3* | `GET /qr/static` |
| s34 | *Make a static code* (label, Ring, auto-accept) | `POST /qr/static { label, ringId, autoAccept? }` → draw from `url` |
| s34 | edits a static code, or *Turn off* (after the confirm) | `PATCH /qr/static/:id { label?, ringId?, autoAccept?, isActive? }` |
| [[Screen Index#s43\|s43]] Scanner | reads a `https://socialpin.me/q/<token>` code, camera or *From photos* | `GET /views/qr/:token` → s44 |
| s43 | *Enter a Pin name* | `GET /views/pin/:pinName` (exists, [[BI-09 View As & Pin Views Backend Integration\|BI-09]]) |
| [[Screen Index#s44\|s44]] Scanned card | the button, *Connect*, *Block* | `GET /connections/relationship?qrToken=`, `POST /connections/requests { qrToken, note? }`, `POST /blocks { qrToken }` with the token the card was opened with ([[BI-16 Connections Backend Integration\|BI-16]]) |

## Flow

1. **Badge open / Ring switch:** `POST /rings/:ringId/qr`. A code lives **60 s**. While it has more than 15 s left the answer is the **same** code (same `token`, `issuedAt`, `expiresAt`), on this phone or another; with 15 s or less left it is a new one. It is a POST and answers **201** both times.
2. Draw the QR from `url`. Show "New code in 0:42" from `expiresAt`, against the server's clock (offset the phone's by the response's `Date` header); at zero call step 1 again and redraw in place. The code just replaced keeps working until its own `expiresAt`, so a scan in the last seconds is not lost; it is not revoked, it lapses (a lapsed code opens nothing).
3. **Reset:** `POST /rings/:ringId/qr/reset` → 201 with a new code. Every older code of the Ring answers 404 from that moment, and the 10 minutes of grace end with it.
4. **Scan:** take everything after `https://socialpin.me/q/` and send it as is: `GET /views/qr/<token>`. 200 → render s44 from the body; keep the token with the card for *Connect*, *Block* and *Save for later*. The scan starts **10 minutes of grace**: the relationship, *Connect* and *Block* accept that token from this viewer until 10 minutes after the scan, even once the badge shows a newer code. Opening the card again with an old code fails (404).
5. **Connect by a code with auto-accept on** (the Ring's switch, or a static code's own): `POST /connections/requests { qrToken }` answers the request with `status: "ACCEPTED"`: the person is in the Ring at once (a placed membership, the Ring never named) and connected; the button reads *Connected*. With it off, it answers `PENDING` as before.
6. **Static codes:** never expire; scanned and resolved exactly like the badge (`GET /views/qr/:token`, `expiresAt: null`). A turned-off code answers the neutral 404.
7. **Own badge:** compare the scanned token with the codes you hold for my Rings first; on a match open View as, no request (S-37 S7). If one reaches the server anyway, it answers the card and does not count it.

## Shapes that matter

`POST /rings/:ringId/qr` and `POST /rings/:ringId/qr/reset` (201):

```json
{
  "token": "ll52hi8Hfiks-CHChYJl5KDFHxx0mz9H",
  "issuedAt": "2026-11-08T11:29:16.614Z",
  "expiresAt": "2026-11-08T11:30:16.614Z",
  "url": "https://socialpin.me/q/ll52hi8Hfiks-CHChYJl5KDFHxx0mz9H",
  "autoAccept": false
}
```

- `token`: 32 characters, `A–Z a–z 0–9 _ -`. Opaque: no Ring id, user id or Pin name in it; never parse it.
- `expiresAt` is always `issuedAt` + 60 s.
- `autoAccept`: the Ring's *Accept scans automatically*, `false` until set.

`PATCH /rings/:ringId/qr { "autoAccept": true }` (200): `{ "autoAccept": true }`. Owner only; 400 when `autoAccept` is missing or not a boolean. Send a JSON boolean; the strings `"true"` and `"false"` are read as booleans, anything else (`"yes"`, `1`, `0`, `null`) is 400 and nothing changes. An ended Ring may still be changed.

`GET /qr/static` (200): `{ "data": [StaticQrCode…], "meta": { "total": 2 } }`, oldest first, at most 3, not paged. `POST /qr/static` (201) and `PATCH /qr/static/:id` (200) answer one:

```json
{
  "id": "6c1f…",
  "label": "Stand B12",
  "ringId": "a3d0…",
  "autoAccept": true,
  "isActive": true,
  "scanCount": 41,
  "url": "https://socialpin.me/q/Qm9…",
  "createdAt": "2026-12-21T10:02:11.000Z"
}
```

- `label`: trimmed, 1–40 characters. `ringId`: one of my Rings; the owner sees it, a scanner never does.
- `url` is `null` only when the server's QR key changed after the code was made: the printed code still works but cannot be drawn again; offer to make a new one.
- `isActive: false` turns the code off at once; `true` turns it back on. The limit of 3 counts turned-off codes too.
- `autoAccept` and `isActive` take booleans only, as on the badge's switch (400 otherwise). On `PATCH /qr/static/:id` leave out what you don't change: `null` on any field is 400.
- `scanCount`: scans of this code; re-pointing it to another Ring keeps its count.

`GET /views/qr/:token` (200): exactly the `RingProfileViewEntity` of `GET /views/ring/:ringId` ([[BI-09 View As & Pin Views Backend Integration|BI-09]]) plus one field:

```json
{
  "pinName": "SaraAz",
  "displayName": "Sara Aziz",
  "headline": null,
  "avatarUrl": "https://…/files/content/…",
  "links": [],
  "attachments": [],
  "expiresAt": "2026-11-08T11:30:16.614Z"
}
```

- `expiresAt` is the **code's** end, not the Ring's, and `null` for a static code. *Connect* from a saved scan works for **10 minutes after the scan** (the grace), or for as long as a static code is on: "Works until {scan + 10 min}" (S-37 S8, S16).
- No `ringId`, `userId`, owner id or file id, ever; `null` is "not shared".

`GET /rings/:ringId/qr/scans` (200): `{ "scanCount": 12 }`: successful scans by other people across every code the Ring has had (rotations and resets included), plus the static codes' scans that opened this Ring.

`GET /q/<token>` (no sign-in, outside `/api`): one HTML page for every token ("Open it in the Social Pin app", store links when configured); it never looks the token up. `GET /.well-known/apple-app-site-association` and `GET /.well-known/assetlinks.json` claim `/q/*` for the apps once their config is set (404 until then). *Share link* shares `url`.

## State to keep on the client

- Per (signed-in user, Ring id): the last code, with `issuedAt` and `expiresAt`, for its 60 s. Ask the next one at `expiresAt`; cleared on reset, sign-out and Ring delete. Offline past `expiresAt`: *Expired*, no QR.
- Per scan: the card, the token and the scan time (Saved scans, on the phone only); *Connect* until scan + 10 minutes for a badge code.
- Static codes: read `GET /qr/static` on badge open; nothing else to keep.
- Never log a token.

## Errors to handle

| Status | ErrorCode | Meaning | Show |
|---|---|---|---|
| 404 | `E_RING_ACCESS_01` | resolve refused: a malformed, unknown, forged, expired, reset or rotated code, a turned-off static code, an ended or deleted Ring, a deleted account, or a block either way. One body, "This profile is not shared with you", and the same answer time for all | "This profile isn't available"; keep scanning |
| 429 | `E_BADGE_01` | more than 20 in a minute by this account: every resolve counts, and so does every refused token sent to relationship, *Connect* or *Block* (a successful one does not) | "Slow down"; keep the camera open, try again after a minute |
| 404 | `E_RING_02` | code, reset or count for a Ring that isn't mine (or doesn't exist) | read `GET /rings` again, reset the picked Ring |
| 409 | `E_RING_03` | code or reset for a Ring of mine that has ended (window over, or archived) | pick another live Ring, or *No Ring* |
| 409 | `E_BADGE_02` | a fourth static code (turned-off ones count) | "3 of 3"; close the sheet |
| 404 | `E_BADGE_03` | a static code that isn't mine, or doesn't exist | read `GET /qr/static` again |
| 404 | `E_RING_02` | `POST` / `PATCH /qr/static` with a Ring that isn't mine; `PATCH /rings/:ringId/qr` on a Ring not mine, or by a delegated admin | read `GET /rings` again |
| 400 | validation (`message` an array) | a switch that is not a boolean; `null` on `PATCH /qr/static/:id`; a label blank or over 40 | fix the form; nothing was saved |
| 401 | `E_AUTH_04` | session over | sign in again |

The error body carries `errorCode` (since backend `70068f3`, [[S-87 Error Contract Story|Error Contract]]): `{ statusCode, errorCode, message, error, path, timestamp }`, `error` the status's name (`NotFound`, `Conflict`, …). Branch on `errorCode`.

## Rules the UI must respect

- **Any signed-in user may scan.** A valid code shows the Ring's card to whoever holds it, member or not; a scan alone never adds anyone to a Ring ([[D-28 Scan someone in is not in the MVP|D-28]]) and a badge never offers a Ring to join ([[D-35 A join code can be shown as a QR|D-35]]). Only *Connect* on a code whose auto-accept is on puts the scanner in the Ring, never naming it ([[D-60 Auto-accept is a per-Ring switch, off by default|D-60]]).
- Connect by Pin name always sends a request, whatever the switch says.
- Only a link starting with `https://socialpin.me/q/` is a badge; send the rest unchanged, no shape check on the phone needed (a malformed token answers the same 404).
- One resolve per code per 5 s (the server's limit is 20 a minute per account).
- Never show a Ring id, a Ring name on someone else's card, or that a scan was counted.

## Not available yet

- A suspended account's badge: a live code of a suspended account still opens the card (a deleted account's answers the 404; [[BD-18 Badge & QR Backend Delivery]] *Gaps*).
- Scanning someone into a Ring: not in the MVP ([[D-28 Scan someone in is not in the MVP|D-28]]).
- Telling a join QR from a badge: BD-17 ([[D-35 A join code can be shown as a QR|D-35]]).
- The `/q/<token>` page and the app links are built but work on phones only once socialpin.me routes `/q/*` and `/.well-known/*` to the API and the app-link config is set (before release, [[D-61 Three free static codes on socialpin.me links|D-61]]); the backend is not deployed with them yet.
- No notification to the owner on an automatic accept (D-60, *Still open*).
- The event pass is [[F-23 Events During]]'s ([[BD-23 Events During Backend Delivery]]).

## Checklist

- [ ] QR drawn from `url`; "New code in 0:42" from `expiresAt` on the server clock; the next code asked at zero and redrawn in place.
- [ ] *Accept scans automatically* reads `autoAccept` and writes `PATCH /rings/:ringId/qr`.
- [ ] *Connect* reads `status`: `ACCEPTED` shows *Connected*.
- [ ] Static codes: list, make (3), edit, turn off; `E_BADGE_02` shows "3 of 3"; `url: null` offers a new code.
- [ ] *Reset code* asks first, then redraws.
- [ ] Scanner sends the token after `/q/` as is; own codes open View as without a request.
- [ ] Every 404 on the resolve shows one message; 429 shows "Slow down".
- [ ] The scan time kept with a saved scan; *Connect* off 10 minutes after it (a static code: while it opens).
- [ ] `E_RING_02` re-reads `GET /rings`; `E_RING_03` picks another live Ring.

## Log

- 2026-11-08 · `docs/backend/M-04-discovery/F-18-badge-qr/BI-15-backend-integration` (stacked on `BD-18-qr-code-route`) · written as `draft` against the backend branch `FR-18/badge/qr-token-issue-resolve` (`a566a2e`, not merged): the code, reset, scan count and resolve routes, shapes, errors (`E_BADGE_01` new, `E_RING_03` now used), rules; goes `current` when the branch merges
- 2026-11-08 · `docs/backend/M-04-discovery/F-18-badge-qr/BI-15-current` (stacked on `BD-18-shipped`) · `current`: checked against backend `main` `1c460b0` (badge module unchanged since `a566a2e`; `assertRingPresented` and the `E_RING_ACCESS_01` body unchanged by the F-14 and F-17 merges): token 32 characters, 24 h from `issuedAt`; the four routes; the one 404 body; 429 `E_BADGE_01` past 20 a minute. Connect by `{ qrToken }` marked not accepted yet
- 2026-11-09 · `docs/backend/M-04-discovery/F-18-badge-qr/BI-15-scan-presenter` · stays `current`, checked against backend local `main` `ebdca36` (not pushed yet): the scanned card's relationship, *Connect* and *Block* by `{ qrToken }` (shapes in [[BI-16 Connections Backend Integration]]); the 429 now also counts refused tokens on those three; the "not accepted yet" line replaced by the deleted-account badge gap ([[BD-18 Badge & QR Backend Delivery]])
- 2026-12-21 · `docs/backend/M-04-discovery/F-18-badge-qr/BD-18-shipped` · stays `current`, checked against backend local `main` `b9cdcfa` (not pushed): S-37 S16 (60 s code, 15 s reuse margin, 10 minutes of grace after a scan, a reset ends it), S17 (`autoAccept` on the issue, `PATCH /rings/:ringId/qr`, Connect answering `ACCEPTED`), S18 (`GET` / `POST` / `PATCH /qr/static`, `E_BADGE_02`, `E_BADGE_03`, `expiresAt` null for a static code, `GET /q/<token>`, the app-link files). Flow, shapes, state, errors, rules, *Not available yet* and the checklist rewritten for them
- 2026-12-21 · `docs/backend/M-04-discovery/F-18-badge-qr/BD-18-strict-booleans` · stays `current`, checked against backend local `main` `5e40fab` (not pushed): [[B-35 Badge and static code switches turn on for any value|B-35]] fixed (the switches take booleans only; `null` refused on `PATCH /qr/static/:id`), a 400 row added. QB-16's flag answered: `errorCode` on the body (since `70068f3`), a deleted account's badge now refused (the gap narrowed to a suspended one), a replaced code lapses rather than being revoked
- 2026-12-21 · flagged [[FD-16 Badge & QR Frontend Delivery]]: /frontend: on backend local main 5e40fab (B-35): autoAccept and isActive take booleans only (400 otherwise); PATCH /qr/static/:id answers 400 to null on any field, so leave out what you don't change. Error bodies carry errorCode since 70068f3; a deleted account's badge now answers the 404
