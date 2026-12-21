---
id: BD-18
type: backend-delivery
module: discovery
feature: badge-qr
status: done
scope: feature
screens: [s34, s43, s44, s56]
depends: ["FR-18 Badge & QR Frontend Requirements", "S-37 Badge & QR Story", "D-10 Connect sends what the requester already has", "D-11 The badge code stays the same for its day", "D-12 The badge QR is a socialpin.me link", "D-28 Scan someone in is not in the MVP", "BD-08 Ring Access Engine Backend Delivery", "BD-12 View As & Pin Views Backend Delivery"]
affects: ["FR-18 Badge & QR Frontend Requirements", "BD-14 Connections Backend Delivery"]
related: ["POST /rings/:ringId/qr", "POST /rings/:ringId/qr/reset", "GET /rings/:ringId/qr/scans", "GET /views/qr/:token", "GET /views/ring/:ringId", "E_RING_02", "E_RING_03", "E_BADGE_01", "POST /connections/requests", "POST /blocks", "GET /connections/relationship", "DELETE /users/me", "BD-01 Account Backend Delivery", "D-25 A deleted account's connections, requests and blocks end silently", "D-22 The public page only says the Pin exists", "D-35 A join code can be shown as a QR", "Ring Access Model", "F-28 Subscription (Free vs Pro)", "F-23 Events During", "D-59 The badge code changes every 60 seconds", "D-60 Auto-accept is a per-Ring switch, off by default", "D-61 Three free static codes on socialpin.me links"]
pending: ["[[FR-18 Badge & QR Frontend Requirements]]: S-37 S16, the badge code lives 60 s (was 24 h) with a reuse margin, the scan count per Ring across every code, and the E_BADGE_01 limit reviewed for 60 s codes (D-59)", "[[FR-18 Badge & QR Frontend Requirements]]: S-37 S16, Connect, Block and the relationship by qrToken accepted for 10 minutes after the scan, opening the card with an old code still the neutral 404 (D-59; the routes are BD-14's, the grace is decided here)", "[[FR-18 Badge & QR Frontend Requirements]]: S-37 S17, the Ring's badge auto-accept setting, off by default (proposed autoAccept on POST /rings/:ringId/qr and PATCH /rings/:ringId/qr) (D-60)", "[[FR-18 Badge & QR Frontend Requirements]]: S-37 S18, three free static codes (proposed GET / POST / PATCH /qr/static: label, chosen Ring, auto-accept, turned off, scan count, no expiry, a fourth refused with a new code), resolved by GET /views/qr/:token, the /q/:token web route and the app-link files (D-61)"]
created: 2026-10-18
updated: 2026-12-21
tags: [backend-delivery, backend-delivery/done, module/discovery, layer/backend]
---

# ✅ Badge & QR · Backend Delivery

**Feature:** [[F-18 Badge & QR]] · **Status:** Done · **Integration guide:** [[BI-15 Badge & QR Backend Integration]] · **Requirements:** [[FR-18 Badge & QR Frontend Requirements]] · **QA:** [[QB-16 Badge & QR QA Backend]]

What the backend shipped for this feature and how it works. **On backend `main` since `1c460b0`** (2026-11-08): the code branch `FR-18/badge/qr-token-issue-resolve` (`a566a2e`) merged first, then F-14 and F-17; 981 unit tests green on the combination. Since 2026-11-09 (local `main` `ebdca36`, not pushed yet): `BadgeService.resolvePresenter` and `BadgeRateLimitService.assertWithinLimit`, which Connect, Block and the relationship by scanned code call ([[BD-14 Connections Backend Delivery]]).

## Endpoints, tables and code

**Endpoints** (all signed in; on `main`)

| Method and path | Who | What | Story |
|---|---|---|---|
| `POST /rings/:ringId/qr` | the Ring's owner | the badge code `{ token, issuedAt, expiresAt, url }`: the same while inside its 24 h window, a new one past it (201 either way) | S1, S4, D-11, D-12 |
| `POST /rings/:ringId/qr/reset` | the Ring's owner | revokes the code now, issues a new one (201) | S2, D-11 |
| `GET /rings/:ringId/qr/scans` | the Ring's owner | `{ scanCount }`: counted scans across every code the Ring has had | S10, S13 |
| `GET /views/qr/:token` | any signed-in viewer | the scanned code's card: `GET /views/ring/:ringId`'s body plus the code's `expiresAt` | S6, S8 |

**Tables / models:** `RingQrToken` (`ring_qr_tokens`). Since backend `main` `f8b2e2f` (2026-12-01, migration `20261201170000_qr_token_purpose`, additive): `purpose` (`QR_TOKEN_PURPOSE`: `BADGE`, `PASS`; default `BADGE`, so every earlier code is a badge code) and an index `(ring_id, purpose, revoked_at)`. `NfcToken` is F-33's.

**Badge codes and pass codes (since `f8b2e2f`).** The event pass ([[BD-23 Events During Backend Delivery]]) keeps its 60 s codes in the same table as `PASS` rows, issued by `BadgeService.issuePass` (`PASS_CODE_TTL_MS` 60 000, `PASS_REUSE_MIN_LEFT_MS` 15 000). Every badge query asks `purpose = BADGE`: the issue's live-code lookup, the reset's revoke, `scanCount` and `GET /views/qr/:token` (so `resolveCode` and `resolvePresenter` too). So a pass scanned as a badge is the one `E_RING_ACCESS_01` body and opens no card, showing the pass never revokes the Ring's 24 h badge code, and `scanCount` counts badge scans only. No badge route's shape changed.

**Code:** `src/modules/badge/` (`badge.service.ts`, `badge-token.service.ts`, `badge-rate-limit.service.ts`, `badge.controller.ts`, `badge-scan.controller.ts`, `entities/`); one new method in `src/modules/ring-access/ring-access.service.ts` (`assertRingPresented`); config `QR_TOKEN_SECRET`, `QR_LINK_BASE_URL` (both optional). Since 2026-11-09: `BadgeService.resolvePresenter`, `BadgeRateLimitService.assertWithinLimit`; `ConnectionModule` imports `BadgeModule`.

## How it works

**The code (D-11, D-12).**
- A token is `base64url(HMAC-SHA256(key, "ring-qr:" + rowId))` cut to 24 bytes: **32 characters**, opaque. The row id is a random UUID nobody is ever shown, so the token carries no Ring id, user id or Pin name, readable or not.
- Only `sha256(token)` is stored (`token_hash`). The server re-derives the plaintext from the row id and the key, which is how the **same code all day, on any phone** works without storing the code. The key is `QR_TOKEN_SECRET`, else one derived from `JWT_SECRET`; changing it retires every live code, and the next badge open issues a new one.
- `url` is `QR_LINK_BASE_URL` (default `https://socialpin.me/q/`) + the token.
- **Lifetime:** `expiresAt = issuedAt + 24 h`, exclusive. Inside the window the route hands back the same code; past it, the old row is revoked and a new one issued in the same transaction. The Ring's row is locked (`SELECT … FOR UPDATE`) first, so phones opening the badge at the same moment get one code (checked live: 5 parallel opens, one code, one live row).
- **Reset** revokes every live code of the Ring and issues the next, whatever the window.
- **Only my live Rings (S4):** a Ring that isn't mine, or doesn't exist, answers 404 `E_RING_02` (`RingService.findOneForOwner`, the same body either way; a delegated Ring admin gets it too: a badge is personal). A Ring of mine that has ended (window over, or archived) answers 409 `E_RING_03`. The scan count is owner-only too, and an ended Ring keeps its count.

**The resolve (S6, S8, S10).**
1. 20 resolves a minute per signed-in viewer, every attempt counted (a refused one too: guessing is what the limit stops); the 21st answers 429 `E_BADGE_01` before any lookup. The proposal S-37 asked `/backend` for.
2. The token's shape is checked; then its hash is looked up, **unrevoked and unexpired**.
3. `RingAccessService.assertRingPresented(ringId, viewer)` decides: a valid code is its owner **presenting** that Ring to whoever holds it, so membership is not asked; the Ring must be live (not ended, archived or deleted) and **no block** may stand between the viewer and the owner, either way. It makes no membership and reads none ([[D-28 Scan someone in is not in the MVP|D-28]]); a badge never offers a Ring to join ([[D-35 A join code can be shown as a QR|D-35]]).
4. The card is drawn by `RingProfileService.viewByRing` as the owner's View as: the Ring's audience view, the same `RingProfileViewEntity` (no Ring id, user id, owner id or file id), plus `expiresAt`. Checked live: the card equals `GET /views/ring/:ringId`'s body byte for byte.
5. A scan by anyone but the owner adds 1 to that code's `scanCount`; the scanner is never told. `GET …/qr/scans` sums the Ring's codes.

**One refusal.** A malformed, unknown, forged, expired, reset or rotated code, an ended or deleted Ring, and a block either way all answer **404 `E_RING_ACCESS_01`, "This profile is not shared with you"**: the same body as `GET /views/pin/:pinName`'s not-found, and no sooner than **300 ms** after the request began, so the answer time does not tell them apart (checked live: 303–313 ms for all eight). A Ring that ends between the decision and the card (`E_RING_ACCESS_02` from the renderer) is folded into the same body.

**Connect, Block and the relationship by scanned code (D-10).** `BadgeService.resolveCode(token, viewer)` is the lookup and the access decision without the card, the count, the limit or the floor, throwing the same 404. `BadgeService.resolvePresenter(viewer, token)` wraps it for the routes that act on a card opened by scan, `POST /connections/requests { qrToken }`, `POST /blocks { qrToken }` and `GET /connections/relationship?qrToken=` ([[BD-14 Connections Backend Delivery]]), so none of them is a cheaper oracle than the resolve: `BadgeRateLimitService.assertWithinLimit` answers 429 `E_BADGE_01` before any lookup when the viewer's window is already full, **without** recording an attempt; every refusal is recorded against the same window and answered with the one 404, no sooner than 300 ms; a success is **not** recorded (the scan that opened the card already was, so Connect after a scan uses up nothing) and adds nothing to `scanCount`. It returns the access decision; `access.ownerUserId` is who to address, and BD-14 then requires that account to be active.

### What exists

On backend `main` (`1c460b0`):

- The code route with the 24 h window and `url`, the reset, the scan count, the resolve with `expiresAt`, the 429, the even-timed single 404, and `resolveCode` for Connect.
- `RingQrToken`: opaque, hashed at rest, revocable (on `main`).
- Specs: every refusal, the identical bodies, no Ring id, user id, file id, row id or token in a response, the lock order, the window, the reset, the count, the limit. 763 unit tests green; a live run on a throwaway database passed all 34 checks.
- Since 2026-11-09, on local `main` `ebdca36` (merge `6361710` of `FR-14/connection/scan-token`, `2a1821b`): `resolvePresenter` and `assertWithinLimit`, with their specs (the 429 before any lookup, a refusal floored and counted, a success not counted, `scanCount` untouched). 1026/1026 tests, typecheck clean; live run 23/23 on throwaway `social_pin_qa_rerun` :3100, dropped.

### Gaps

- **A deleted or suspended account's badge still opens their card.** `GET /views/qr/:token` does not read the badge owner's account status: `assertRingPresented` checks the Ring (`ringLiveFilter`: status, `deletedAt`, window) and blocks, never the owner's `users` row, and `DELETE /users/me` ([[BD-01 Account Backend Delivery]]) neither revokes the codes nor ends the Rings. So a code issued before the deletion resolves for the rest of its 24 h. Connect, Block and the relationship by that code do refuse it (BD-14 checks the owner after `resolvePresenter`), but that one 404 comes after the lookup, so it is neither floored nor counted against the limit. Not decided: an owner check inside the resolve, or the deletion revoking the account's codes.
- **Scan someone in** is not built, by decision: not in the MVP ([[D-28 Scan someone in is not in the MVP|D-28]]); a scan never adds anyone to a Ring.
- The 429 limit is kept in the process's memory: behind several instances each counts alone.
- A deleted Ring's codes are not revoked on delete (`RingService.remove` is F-11's); they are refused because the engine requires a live Ring. The same holds for an ended Ring.
- The 429 carries no `Retry-After`; the window is one minute.
- **The badge code lives 24 h**, not the 60 s [[D-59 The badge code changes every 60 seconds|D-59]] asks, and no `{ qrToken }` route has a grace after a scan ([[S-37 Badge & QR Story|Badge & QR · S16]]).
- **No auto-accept**: Connect by a code always sends a request ([[S-37 Badge & QR Story|Badge & QR · S17]], [[D-60 Auto-accept is a per-Ring switch, off by default|D-60]]).
- **No static codes**, and the `/q/<token>` web route, the public page and the app-link files are not built ([[S-37 Badge & QR Story|Badge & QR · S18]], [[D-61 Three free static codes on socialpin.me links|D-61]], which replaces the Pro permanent code; the domain must be live before release, D-12).
- Telling a join QR from a badge: BD-17's (D-35).

## Log

- 2026-10-18 · split out of [[F-18 Badge & QR]] when the vault moved to layers
- 2026-11-08 · FR-18 approved by the backend on `tickets/backend/M-04-discovery/F-18-badge-qr/FR-18-accepted`; stays `in-progress`
- 2026-11-08 · code branch `FR-18/badge/qr-token-issue-resolve` (`a566a2e`, not merged) · S-37 S1–S4, S6, S10, S13 · `POST /rings/:ringId/qr`, `POST /rings/:ringId/qr/reset`, `GET /rings/:ringId/qr/scans`, `GET /views/qr/:token`; new `E_BADGE_01`; `E_RING_03` now used; `RingAccessService.assertRingPresented`; no migration · the four flags (S-37, D-12, D-11, D-10) settled by this note and cleared
- 2026-11-08 · backend main `1c460b0` (merge of `FR-18/badge/qr-token-issue-resolve`, `a566a2e`) · S-37 S1–S4, S6, S10, S13 shipped: `POST /rings/:ringId/qr`, `POST /rings/:ringId/qr/reset`, `GET /rings/:ringId/qr/scans`, `GET /views/qr/:token`; `E_BADGE_01`, `E_RING_03`; token 32 chars, 24 h; `done`. Open: Connect by `{ qrToken }` (BD-14), scan someone in (D-28, not MVP), the domain routes, Pro and event-pass codes, no QA Backend card yet
- 2026-11-09 · backend local `main` `ebdca36` (merge `6361710` of `FR-14/connection/scan-token`, `2a1821b`; not pushed yet) · S-37's Connect after a scan, through D-10 · `BadgeService.resolvePresenter` and `BadgeRateLimitService.assertWithinLimit` for `POST /connections/requests`, `POST /blocks` and `GET /connections/relationship` by `{ qrToken }` ([[BD-14 Connections Backend Delivery]]); no schema change, no new error code. The "Connect by scanned code" gap is gone; a new one: the resolve does not check the badge owner's account (a deleted account's badge still opens their card). [[BI-15 Badge & QR Backend Integration]] and the row of [[FR-18 Badge & QR Frontend Requirements]] move on their own branches.
- 2026-11-08 · flagged [[S-37 Badge & QR Story]]: backend main 1c460b0 shipped the code, reset, scan count and resolve: POST /rings/:ringId/qr (+ /reset, GET …/qr/scans) and GET /views/qr/:token; 'What exists today' and the 'Not available yet' lines of S1, S2, S6, S10, S13 are out of date. Connect by qrToken is still not built (BD-14)
- 2026-11-08 · flagged [[S-19 View As & Pin Views Story]]: S3: a scanned badge now resolves with GET /views/qr/:token (backend main 1c460b0), not GET /views/ring/:ringId; the QR carries https://socialpin.me/q/<token>, never a Ring id
- 2026-11-08 · flagged [[S-23 Connections Story]]: GET /views/qr/:token exists on backend main 1c460b0 ('What exists today' and S1 By scan); Connect by { qrToken } is still not accepted by POST /connections/requests
- 2026-11-08 · flagged [[FR-14 Connections Frontend Requirements]]: GET /views/qr/:token is on backend main 1c460b0: the 'By scan' and 'The card by scanned code' rows can read ✅ (BI-15); Connect by { qrToken } is still ❌
- 2026-11-08 · flagged [[BD-14 Connections Backend Delivery]]: BadgeService.resolveCode (BadgeModule export, main 1c460b0) is the token lookup and access decision for POST /connections/requests { qrToken }; the 'By scan waits on the QR resolve' gap can now be built
- 2026-12-01 · backend `main` `f8b2e2f` (merge of `BD-23/events/*`, pushed; slice `BD-23/events/event-pass`, `675975f`, `dfcf9e3`) · F-23's event pass shares `ring_qr_tokens`: migration `20261201170000_qr_token_purpose` adds `purpose` (`BADGE`, `PASS`, default `BADGE`); every badge query now asks `BADGE`, so a pass never opens a card, never revokes the badge and is not counted as a scan; `BadgeService.issuePass` added. No badge route's shape changed; the badge e2e cases pass ([[BD-23 Events During Backend Delivery]])
- 2026-12-21 · `tickets/backend/M-04-discovery/F-18-badge-qr/FR-18-accepted` · [[FR-18 Badge & QR Frontend Requirements]] approved with S-37 S16 (60 s code and 10 minutes of grace, D-59), S17 (auto-accept, D-60) and S18 (static codes and the link, D-61): four asks taken as `pending`, so this note shows Partial until they ship. *Gaps* corrected: the QA Backend line removed (QB-16 passes, 38 of 38, on `ebdca36`), the domain and Pro lines replaced by S16–S18. The flags from FR-18, D-59, D-60, D-61 and QB-16 under the H1 are cleared, this entry is their work. The code is built in the backend repository
