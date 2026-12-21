---
id: QB-16
type: qa-backend
module: discovery
feature: badge-qr
status: passing
scope: feature
screens: [s34, s43, s44, s56]
depends: ["BD-18 Badge & QR Backend Delivery", "S-37 Badge & QR Story", "BI-15 Badge & QR Backend Integration"]
affects: []
related: ["FR-18 Badge & QR Frontend Requirements", "BI-09 View As & Pin Views Backend Integration", "BI-16 Connections Backend Integration", "D-10 Connect sends what the requester already has", "D-11 The badge code stays the same for its day", "D-12 The badge QR is a socialpin.me link", "D-28 Scan someone in is not in the MVP", "D-59 The badge code changes every 60 seconds", "D-60 Auto-accept is a per-Ring switch, off by default", "D-61 Three free static codes on socialpin.me links", "S-87 Error Contract Story", "B-35 Badge and static code switches turn on for any value", "POST /rings/:ringId/qr", "POST /rings/:ringId/qr/reset", "PATCH /rings/:ringId/qr", "GET /rings/:ringId/qr/scans", "GET /views/qr/:token", "GET /qr/static", "POST /qr/static", "PATCH /qr/static/:id", "GET /q/:token", "GET /views/ring/:ringId", "GET /views/pin/:pinName", "GET /connections/relationship", "POST /connections/requests", "POST /blocks", "E_RING_02", "E_RING_03", "E_BADGE_01", "E_BADGE_02", "E_BADGE_03"]
pending: []
unmet: []
created: 2026-11-09
updated: 2026-12-21
tags: [qa-backend, qa-backend/passing, module/discovery, layer/qa]
---

# 🧪 Badge & QR · QA Backend

**Feature:** [[F-18 Badge & QR]] · **Verifies:** [[BD-18 Badge & QR Backend Delivery]] against [[S-37 Badge & QR Story]] and [[FR-18 Badge & QR Frontend Requirements]], with the shapes and errors of [[BI-15 Badge & QR Backend Integration]] · **Verdict:** ✅ Passing · 2026-12-21 · backend `main @ 5e40fab` (local, not pushed; the same tree as the re-tested build `cac4c83`) · [[B-35 Badge and static code switches turn on for any value|B-35]] fixed and closed, N8 as expected (earlier: failing on `312cff2` the same day; passing 2026-11-10 on `3024dcc`, 2026-11-09 on `ebdca36`)

Expected behaviour of the API, as artefacts a person can check a build against: tables and diagrams, **not test code** (the specs live in the backend repo). `status: passing` or `failing` after a run; the verdict tells the PM whether the story can be fulfilled (passing with nothing pending or unmet). A failing row is one of two things: a story part the delivery does not fulfil (not built, or built other than the story says) goes in `unmet` and turns the story's badge ✕; a bug (built as asked, but it breaks) is filed against the Backend Integration and goes in `pending`, and leaves the story alone.

## Scope

**Covered.** The four routes of [[BI-15 Badge & QR Backend Integration]], `POST /rings/:ringId/qr`, `POST /rings/:ringId/qr/reset`, `GET /rings/:ringId/qr/scans` and `GET /views/qr/:token`, against S-37 S1, S2, S4, S6, S8 (the server side of *Connect*), S10, S11 and S13; and the three routes that act on a card opened by scan, `GET /connections/relationship?qrToken=`, `POST /connections/requests { qrToken }` and `POST /blocks { qrToken }`, for what BI-15 says about them (the shared refusal, the rate limit, the scan count). Their full shapes are [[BI-16 Connections Backend Integration]]'s and its QA note's.

**Not covered.** Everything the phone does alone: drawing the QR, "Changes in {time}", offline (S3), the flip (S5), own badge recognised by the app (S7), Saved scans (S8), *Enter a Pin name* (S9, [[BI-09 View As & Pin Views Backend Integration]]), Save image (S12): those are QA Frontend's. Not built by design or waiting on the domain, so not rows: Share link (S12, [[D-12 The badge QR is a socialpin.me link|D-12]]), a Pro permanent code (S14) and the 60 s event pass (S15). Since 2026-12-21 also covered: S16 (the 60 s code and the 10-minute scan grace, [[D-59 The badge code changes every 60 seconds|D-59]]), S17 (*Accept automatically*, [[D-60 Auto-accept is a per-Ring switch, off by default|D-60]]), S18 (three static codes, the `/q/<token>` page and the app-link files, [[D-61 Three free static codes on socialpin.me links|D-61]]): rows N1–N19. Not run: a suspended badge owner, a Ring ending between the access decision and the card, and the rate limit behind several API instances.

**Test data.** A throwaway database `social_pin_qa_bi15` (migrated, seeded, dropped at the end of the run) and eight accounts made inside the run, `qa-bi15-<P|S|X|K|L|M|D|G>-<run>@test.local`. Expired codes, ended and archived Rings, the delegated Ring admin and the extra scan counts on revoked codes were set directly in that database; everything else went through the API.

## Expected behaviour

Every row is one criterion of [[S-37 Badge & QR Story]] or one promise of [[BI-15 Badge & QR Backend Integration]], checked against the build named in the verdict. ✅ as expected · 🔴 differs · ⬜ not run.

### The code: `POST /rings/:ringId/qr`, S1 and D-11

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B1 | a live Ring of mine | `POST /rings/:ringId/qr` | 201 with exactly `token`, `issuedAt`, `expiresAt`, `url`, and since S17 `autoAccept` (N1) | ✅ |
| B2 | that code | read `token` | 32 characters of `A–Z a–z 0–9 _ -` | ✅ |
| B3 | that code | read `url` | `https://socialpin.me/q/<token>` | ✅ |
| B4 | that code | `expiresAt − issuedAt` | exactly 60 s since S16 (24 h before 2026-12-21) | ✅ |
| B5 | that code | look into the token, as text and base64url-decoded | no Ring id, user id or Pin name in it | ✅ |
| B6 | inside the window | the same call again, and from a second session of the same account (another phone) | 201 both times, the **same** `token`, `issuedAt` and `expiresAt` | ✅ |
| B7 | any code response | read the headers | a `Date` header, for "Changes in {time}" on the server's clock | ✅ |
| B8 | two Rings of mine | open A, open B, open A again | B has its own code; A shows its first code again | ✅ |
| B9 | a new Ring with no code | 5 opens at the same moment | one code across all five, one live row in `ring_qr_tokens` | ✅ |
| B10 | a code issued | look for its plaintext in `ring_qr_tokens.token_hash` | not stored; only the hash | ✅ |
| B11 | a code past its `expiresAt` | open the badge | 201 with a new code; the old token answers the one 404 by expiry (since S16 its row is left to expire, not revoked: D-59; BI-15 flagged) | ✅ |

### Reset: `POST /rings/:ringId/qr/reset`, S2

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B12 | a live code | `POST …/qr/reset` | 201 with a new code and a fresh window from now (60 s since S16); the old token answers the one 404 at once | ✅ |
| B13 | after the reset | open the badge | the new code, not a third one | ✅ |

### Only my Rings, only live ones: S4

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B14 | someone else's Ring, and a Ring id that does not exist | code, reset and count | 404 "Ring not found" on all three, the same body for both cases | ✅ |
| B15 | a delegated admin of my Ring | code and count | the same 404: a badge is personal | ✅ |
| B25 | a Ring of mine that has ended (window over), and one archived | code and reset | 409 "This ring has ended" (`E_RING_03`); its count still answers 200 | ✅ |
| B26 | a Ring of mine I deleted | code | the same 404 "Ring not found" | ✅ |

### The resolve: `GET /views/qr/:token`, S6, S10, S11

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B16 | a signed-in viewer in none of my Rings | `GET /views/qr/<token>` | 200; the body equals `GET /views/ring/:ringId` (the owner's View as) plus `expiresAt`, which is the **code's** end | ✅ |
| B17 | that card | read it | no `ringId`, `userId`, owner id, code row id, profile id or token anywhere in the body | ✅ |
| B18 | after the scan | `ring_members` for that viewer | no row: a scan adds nobody to a Ring ([[D-28 Scan someone in is not in the MVP|D-28]]) | ✅ |
| B19 | a scan by someone else, one by the owner, one with a dead token | `GET …/qr/scans` | `{ "scanCount": n }` up by exactly 1; the owner's own scan answers the card and is not counted; the dead one is not | ✅ |
| B20 | a Ring with revoked codes that were scanned, and a live one | `GET …/qr/scans` | the sum across every code the Ring has had | ✅ |

### One refusal: S6

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B21 | a malformed (short and long), unknown, forged, expired, reset or rotated code; an ended, archived or deleted Ring; a block by the viewer, a block by the owner | `GET /views/qr/<token>` | 404 every time, the body word for word that of `GET /views/pin/<no such pin>`: "This profile is not shared with you" | ✅ |
| B22 | the same twelve refusals | time each answer | none sooner than 300 ms (303–310 ms on this run) | ✅ |
| B23 | any refusal | read the body | since 2026-12-21 the body carries `errorCode` (`E_RING_ACCESS_01`) and `error: "NotFound"`, the [[S-87 Error Contract Story|Error Contract]] shape; it carried none before. BI-15 *Errors* still says none: flagged | ✅ |
| B24 | a malformed token | resolve it | 404, never a 400 | ✅ |

### Too many scans: S6

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B27 | one account, 20 resolves in a minute (good and dead tokens mixed) | a 21st | 429 "Too many scans, try again in a minute" (`E_BADGE_01`) | ✅ |
| B28 | that 429 | time it, read the headers | answered before any lookup (about 2 ms, no 300 ms floor); no `Retry-After` | ✅ |
| B29 | that account is limited | another account resolves | 200: the limit is per account | ✅ |

### The scanned card's buttons: S8, D-10

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B30 | a scanned code | `GET /connections/relationship?qrToken=`, then `POST /connections/requests { qrToken, note }` | 200 `{ state: "NONE", requestId: null }`, then 201; `scanCount` unchanged | ✅ |
| B31 | that request | read it | no Ring id and no user id of the presenter | ✅ |
| B32 | my own badge | `POST /connections/requests { qrToken }` | 400 "You cannot ask to connect with yourself" | ✅ |
| B33 | a dead token | relationship, Connect, Block | the one 404 body on each, none sooner than 300 ms | ✅ |
| B34 | a valid token | 26 relationship calls in a row | all 200: a success uses up nothing | ✅ |
| B35 | 20 refused tokens on relationship in the minute | relationship, Block and the resolve with a **valid** token | 429 on all three, before any lookup | ✅ |
| B36 | a scanned code | `POST /blocks { qrToken }` | 201; that code then answers this viewer the one 404 | ✅ |

### Access

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B37 | no session | each of the four routes | 401 | ✅ |
| B38 | an account deleted while its code is live | resolve, Connect, Block with that code | on 2026-12-21 all three answer the one 404 at the 300 ms floor (316, 311, 315 ms): the gap BI-15 *Not available yet* and BD-18 *Gaps* describe (the card still opens, Connect and Block in ~5 ms) is closed; both flagged | ✅ |

### S-37 S16–S18: the 60 s code, the scan grace, auto-accept, static codes, `/q/` and app links (run 2026-12-21)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| N1 | a live Ring of mine | `POST /rings/:ringId/qr` | 201 with exactly `token, issuedAt, expiresAt, url, autoAccept`; `expiresAt − issuedAt` 60 s; `autoAccept: false` | ✅ |
| N2 | that code | the same call with more than 15 s left; then with 15 s or less | the same token; then a new one, and the replaced token still resolves until its own `expiresAt`, then the one 404 (388 ms) | ✅ |
| N3 | a 24 h BADGE code from before S16 (set in the database) | the next issue | a new 60 s code; the old row revoked; the old token the one 404 | ✅ |
| N4 | viewer V resolved code T, and T has lapsed | resolve; relationship, Block, Connect by T; viewer W, who never scanned T, asks relationship by T | resolve 404 `E_RING_ACCESS_01`; relationship 200 `{state: NONE}`, Block 201, Connect 201 PENDING (inside 10 minutes of V's scan); W 404 | ✅ |
| N5 | V's scan 11 minutes ago (`badge_scans.scanned_at`, set in the database) | relationship by T | the one 404 (308 ms) | ✅ |
| N6 | V scanned T, inside 10 minutes | the owner resets the badge, V asks relationship by T | the one 404 (319 ms): a reset ends the grace | ✅ |
| N7 | the owner resolves their own code; a refused resolve | read `badge_scans` | no row for either | ✅ |
| N8 | a live Ring of mine | `PATCH /rings/:ringId/qr { autoAccept }` | `true` → 200 `{autoAccept: true}`, the next issue shows it; not my Ring and a delegated admin → 404 `E_RING_02`; missing → 400; **not a boolean → 400**. Actual: `"yes"`, `"abc"`, `1`, `2` → 200 `true`, **`"false"` → 200 `true`** (saved), `0` → 200 `false`; only `null` → 400. The static codes' `autoAccept` and `isActive` the same ([[B-35 Badge and static code switches turn on for any value|B-35]]). Re-test on `cac4c83`: as expected, and `0`, `null`, `{}`, `[]` → 400 too, nothing written. `cac4c83` and backend `main @ 5e40fab` are one tree | 🔴 on `312cff2` · ✅ on `cac4c83` = `5e40fab` |
| N9 | auto-accept on, stranger V scanned | `POST /connections/requests { qrToken }` | 201 `status: "ACCEPTED"`, no Ring or owner id; V a live member, origin PLACED; the connection exists (source SCAN); the request `grantedRingId` = that Ring; V's Shared with me row `ringName: null` | ✅ |
| N10 | auto-accept on | Connect by the token when already connected; when the owner has a pending request to V; when V has one to the owner | 409 `E_CONNECTION_01`; 409 `E_CONNECTION_REQUEST_03`, no membership written; 200 ACCEPTED, the same id | ✅ |
| N11 | auto-accept on | Connect by Pin name | 201 PENDING: by Pin name it is always a request | ✅ |
| N12 | no static codes | `GET /qr/static`; `POST /qr/static { label: "  Stand B12 ", ringId }`; a 41-character label; a blank one | `{data: [], meta: {total: 0}}`; 201 with exactly `id, label, ringId, autoAccept, isActive, scanCount, url, createdAt`, label trimmed, `false`, `true`, `0`; 400; 400 | ✅ |
| N13 | three static codes, one turned off | a fourth | 409 `E_BADGE_02` "You already have 3 static codes" | ✅ |
| N14 | another user's code; an unknown id; a Ring not mine | PATCH; PATCH; POST and PATCH with that `ringId` | 404 `E_BADGE_03`; 404 `E_BADGE_03`; 404 `E_RING_02` | ✅ |
| N15 | a static code on Ring A | scans by others and by the owner; then re-point it to Ring B and scan | 200, A's View as card with `expiresAt: null`; the code's `scanCount` and A's `/qr/scans` +1 per scan by someone else, the owner's not counted; then B's card, new scans count for B, A keeps its count | ✅ |
| N16 | a static code turned off; then on again | resolve | the one 404, body as an unknown token (312 ms); then 200 | ✅ |
| N17 | static `autoAccept: true` on a Ring whose badge is off; the opposite | Connect by the static token | 201 ACCEPTED (PLACED, SCAN); 201 PENDING: the code's own switch decides | ✅ |
| N18 | a live, an unknown and a malformed token | `GET /q/<token>`, no session, outside `/api` | 200 `text/html`, byte-identical for all three (413 bytes); `Referrer-Policy: no-referrer`, `X-Robots-Tag: noindex, nofollow`, `X-Content-Type-Options: nosniff`, `Cache-Control: public, max-age=300`; no name, Pin name or id in the body | ✅ |
| N19 | the app-link env vars unset; then set | `GET /.well-known/apple-app-site-association`, `/.well-known/assetlinks.json` | 404 both; then 200 JSON: the AASA claims `/q/*` for `TEAM.bundle`, assetlinks `handle_all_urls` with the package and fingerprints | ✅ |

## State diagram

A Ring's badge code, as the presenter and the scanner see it.

```mermaid
stateDiagram-v2
  [*] --> Live: POST /rings/:ringId/qr (201, issuedAt, +60 s)
  Live --> Live: POST /rings/:ringId/qr with more than 15 s left (same code)
  Live --> Live: GET /views/qr/:token by another person (scanCount + 1, a badge_scans row)
  Live --> Replaced: POST /rings/:ringId/qr with 15 s or less left (a new Live code)
  Replaced --> Expired: now ≥ its own expiresAt
  Live --> Revoked: POST /rings/:ringId/qr/reset (a new Live code; every scan grace ends)
  Live --> Expired: now ≥ expiresAt
  Expired --> Grace: the scanner's relationship, Connect, Block, up to 10 min after their scan
  Live --> Refused: the Ring ends, is archived or deleted; a block either way; the account deleted
  Expired --> Refused
  Revoked --> Refused
  Refused --> [*]: 404 "This profile is not shared with you", ≥ 300 ms
```

A static code (N12–N17) has no window: it is `Live` while it is on and `Refused` while it is off. The deleted-account gap of earlier runs is closed on `312cff2` (B38).

## Error matrix

What the routes answer on `5e40fab` (`312cff2` for every row but N8, which the fix changed). Every body carries `errorCode` (B23), as [[BI-15 Badge & QR Backend Integration]] now says.

| Situation | Status | ErrorCode | Body on the wire | Same body as | Row |
|---|---|---|---|---|---|
| a resolve refused, for any of the twelve reasons, a lapsed code, a turned-off static code, a deleted account | 404 | `E_RING_ACCESS_01` | `{statusCode: 404, errorCode: "E_RING_ACCESS_01", message: "This profile is not shared with you", error: "NotFound", path, timestamp}` | `GET /views/pin/:pinName` not found | B21, N2, N16, B38 ✅ |
| relationship, Connect, Block by a lapsed code more than 10 min after the scan, after a reset, or by someone who never scanned it | 404 | `E_RING_ACCESS_01` | the same | the resolve's 404 | N4–N6 ✅ |
| a fourth static code | 409 | `E_BADGE_02` | "You already have 3 static codes" | — | N13 ✅ |
| a static code not mine or unknown | 404 | `E_BADGE_03` | — | each other | N14 ✅ |
| auto-accept, `isActive` not a boolean (`"yes"`, `1`, `0`, `null`, `{}`, `[]`); `null` on any field of `PATCH /qr/static/:id` | 400 | validation | `message` a list, no `errorCode`; nothing written (on `312cff2`: 200, saved as `true`, [[B-35 Badge and static code switches turn on for any value\|B-35]], fixed) | — | N8 ✅ |
| auto-accept Connect, already connected; the owner's own request pending | 409 | `E_CONNECTION_01`; `E_CONNECTION_REQUEST_03` | — | — | N10 ✅ |
| a dead token on relationship, Connect, Block | 404 | `E_RING_ACCESS_01` | the same | the resolve's 404 | B33 ✅ |
| more than 20 a minute by one account | 429 | `E_BADGE_01` | `{statusCode: 429, message: "Too many scans, try again in a minute", …}`, no `Retry-After` | — | B27, B35 ✅ |
| code, reset or count for a Ring not mine, not existing, deleted, or delegated to me | 404 | `E_RING_02` | `{statusCode: 404, message: "Ring not found", …}` | each other | B14, B15, B26 ✅ |
| code or reset for my ended or archived Ring | 409 | `E_RING_03` | `{statusCode: 409, message: "This ring has ended", …}` | — | B25 ✅ |
| Connect by my own badge | 400 | `E_CONNECTION_REQUEST_04` | `{statusCode: 400, message: "You cannot ask to connect with yourself", …}` | — | B32 ✅ |
| no session | 401 | `E_AUTH_04` | `Unauthorized` | — | B37 ✅ |

## Privacy and access checks

- A viewer in none of the Rings sees the card of a live code (B16): a valid code is the owner presenting that Ring, by decision. Nothing records them as a member (B18), and nothing tells them the scan was counted.
- A blocked viewer, either way, cannot tell the block from an unknown code: same status, same body, same answer time (B21, B22).
- No token, Ring id, user id, code row id or profile id reaches a scanner, nor the token's own bytes (B5, B17, B31).
- The badge is the owner's alone: a delegated Ring admin is a stranger to it (B15).
- A deleted account's live code answers the one 404 at the 300 ms floor on the resolve, Connect and Block (B38, since `312cff2`). **Standing gap, not a row:** a **suspended** account's live code still opens its card ([[BD-18 Badge & QR Backend Delivery]] *Gaps*, not decided); not run live.
- **Tester traps.** Blocking by Pin name refuses a card that is not shared with the blocker, so a block for a scan test is made from a scanned code (`POST /blocks { qrToken }`), never by Pin name. Emails are stored lower-cased.

## Verdict

- **Passing on:** 2026-12-21 · **build:** backend `main @ 5e40fab` (local, not pushed; merge `322aea8` of the B-35 fix `badge/F-18/strict-booleans` @ `c1ad4fb`, then the B-36 fix) · **result:** ✅ **passing** · its tree is `cac4c83`'s, byte for byte (`d8def20`), so the re-test below ran on this very code: N8 and N9–N17 there, every other row on `312cff2`, which the fix does not touch (the B-35 merge changes the three switch DTOs and one spec file only; the B-36 merge touches `src/modules/connection` and the e2e suite, nothing in `src/modules/badge`) · none unrun · **story parts unmet:** none · **bugs:** none open; [[B-35 Badge and static code switches turn on for any value|B-35]] closed, `fixed`, on khaled's word. Typecheck clean and unit tests 2256 of 2256 on `5e40fab` (the merge session); no new live run on `5e40fab`.
- **Re-test of B-35:** 2026-12-21 · build `cac4c83` (a local throwaway branch: `312cff2` plus the B-35 fix `badge/F-18/strict-booleans` @ `c1ad4fb` and the B-36 fix @ `8237574`; not on backend `main`), `localhost:3122`, Node 22.22.2, throwaway database dropped · **N8 as expected**, and the static codes' switches with it; N9–N17 re-run, none differs. Side effect of the fix: `label: null` and `ringId: null` on `PATCH /qr/static/:id` answer 400. Unit 2256 of 2256, e2e 78 of 82 (the four `main` failures). **Stays `failing`** with B-35 in `pending` until the fix is on backend `main` and B-35 is closed.
- **Run on:** 2026-12-21 · **build:** backend `main @ 312cff2` (local, not pushed: the badge and connections merges plus the rings, access and search merges of the day), `localhost:3121`, Node 22.22.2, `NODE_ENV=development`, throwaway database `social_pin_qa_20261221` (migrated, seeded, dropped) · **result:** 🔴 **failing** · N1–N19 and B1–B38: 56 of 57 as expected, none unrun; **N8 differs** · **story parts unmet:** none · **bugs:** [[B-35 Badge and static code switches turn on for any value|B-35]] (N8, for `/backend`). Typecheck clean; unit tests 2169 of 2169 on the same commit.
- B1, B4, B11, B12 were read with today's contract (S16, S17) and pass as written above. B23 and B38 pass but show [[BI-15 Badge & QR Backend Integration]] and [[BD-18 Badge & QR Backend Delivery]] out of date: the body carries `errorCode`, and a deleted account's code no longer opens its card. Both are flagged. Refusals took 303–319 ms (one lapsed code 388 ms); the 429 2–3 ms, no `Retry-After`. Outside the rows: assetlinks takes a malformed fingerprint (`11:22`) without a check.
- **Re-run on:** 2026-11-10 · **build:** `main @ 3024dcc · localhost:3100, Node 22.22.2` (pushed; `ebdca36` plus the merge of `FR-17/ring-invitation/picked-ring-and-roster`, which adds the migration `20261109120000_ring_member_shown_ring` and leaves `src/modules/badge` untouched), throwaway database `social_pin_qa_bi15`, recreated for the run and dropped · **result:** ✅ **passing** · B1–B38 run again, 38 of 38 as expected, none unrun · **story parts unmet:** none · **bugs:** none. Unit tests on the same commit: 1071 of 1071 green (47 suites), `tsc --noEmit` clean once the Prisma client was regenerated for the new migration.
- On the re-run: the refusals of B21 and B33 answered in 303–318 ms and 306–312 ms (B22), the 429 in 2–3 ms (B28). The two block cases of B21 were made by Pin name between Sara and Omar, who is a seeded member of one of her Rings, so the card was shared and the block was written (201); both directions answered the one 404, and the same code opened again after the unblock. B38 as before: the deleted account's card still opened, and its Connect and Block 404 came back in 5–6 ms.
- Seen on the re-run, outside the rows, nothing that differs from [[BI-15 Badge & QR Backend Integration]]: a Ring id that is not a UUID answers 400 "Validation failed (uuid is expected)" on the three owner routes, which BI-15's error table does not list; the card's only id is `links[].id`, each link's own id, as on `GET /views/ring/:ringId`.
- **First run on:** 2026-11-09 · **build:** `main @ ebdca36 (local, not pushed) · localhost:3115, Node 22.22.2`, throwaway database `social_pin_qa_bi15`, dropped · **result:** ✅ **passing** · 38 of 38 rows as expected, none unrun · **story parts unmet:** none · **bugs:** none. Unit tests on the same commit: 1026 of 1026 green, `tsc --noEmit` clean.
- The first pass showed B21 and B22 differing for the two block cases; the cause was the run's own setup (the blocks were attempted by Pin name, refused, and never existed). Made from scanned codes and checked in `user_blocks`, both cases answered the one 404 at 304–305 ms.
- **[[S-37 Badge & QR Story]] (S-37) is not ready to fulfil:** the backend side passes with no bug open, but there is no QA Frontend note yet for S1, S3, S5–S9, S12 and S16–S18.

## Log

- 2026-11-09 · `docs/qa/M-04-discovery/F-18-badge-qr/QB-16-passing` · first run, on backend `main @ ebdca36` (local, not pushed), localhost:3115, Node 22.22.2: 38 of 38 as expected; written `passing`. The "no QA Backend card yet" gap of [[BD-18 Badge & QR Backend Delivery]] flagged as answered.
- 2026-11-09 · flagged [[BD-18 Badge & QR Backend Delivery]]: QB-16 Badge & QR QA Backend is written: passing, 38 of 38, on backend main ebdca36 (2026-11-09); the Gaps line 'No QA Backend card yet' can go
- 2026-11-10 · `docs/qa/M-04-discovery/F-18-badge-qr/QB-16-rerun-3024dcc` (stacked on `QB-16-passing`) · re-run on backend `main @ 3024dcc`, localhost:3100, Node 22.22.2: B1–B38, 38 of 38 as expected; stays `passing`. Unit tests 1071 of 1071.
- 2026-12-21 · `docs/qa/M-04-discovery/F-18-badge-qr/QB-16-failing-312cff2` · run on backend `main @ 312cff2` (local), localhost:3121, Node 22.22.2: rows N1–N19 added for S-37 S16–S18 and run with B1–B38, 56 of 57 as expected; N8 differs, [[B-35 Badge and static code switches turn on for any value|B-35]] filed; written `failing`. The BD-18 flag (S16–S18 shipped) and the BD-23 flag (a re-run is worth it) are answered by this run and taken off. [[BI-15 Badge & QR Backend Integration]] and [[BD-18 Badge & QR Backend Delivery]] flagged (B11, B23, B38).
- 2026-12-21 · `docs/qa/M-04-discovery/F-18-badge-qr/QB-16-retest-cac4c83` · B-35 re-tested on build `cac4c83` (both fix branches on `312cff2`, not on `main`): N8 as expected, N9–N17 unchanged. Stays `failing` until the fix is on `main` and B-35 is closed.
- 2026-12-21 · `docs/qa/M-04-discovery/F-18-badge-qr/QB-16-passing-5e40fab` · the fix is on backend `main @ 5e40fab`, whose tree equals `cac4c83`'s: B-35 closed (`fixed`, on khaled's word), `pending` cleared, written `passing`. N8, the error matrix and the deleted-account line brought to `5e40fab`; the suspended account's badge noted as BD-18's open gap.
- 2026-12-21 · flagged [[BI-15 Badge & QR Backend Integration]]: /backend: QB-16 ran on backend local main 312cff2 (2026-12-21), failing on N8 (B-35, filed here). Out of date here: (1) Errors says the body carries no ErrorCode; it carries errorCode and error reads NotFound / Conflict; (2) Not available yet says a deleted account's live code still opens its card and Connect / Block answer in ~5 ms; all three now answer the one 404 at the 300 ms floor; (3) a lapsed code's row is left to expire, not revoked, when the next one is issued (D-59)
- 2026-12-21 · flagged [[BD-18 Badge & QR Backend Delivery]]: /backend: QB-16 on backend local main 312cff2 (2026-12-21): failing on N8, B-35 (a non-boolean autoAccept / isActive is saved, the string false as true, on PATCH /rings/:ringId/qr and POST / PATCH /qr/static). The Gaps line on a deleted account's live code no longer holds: resolve, Connect and Block all answer the one 404 at the 300 ms floor (B38)
