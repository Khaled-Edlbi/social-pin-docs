---
id: B-35
type: bug
module: discovery
feature: badge-qr
status: done
resolution: fixed
priority: high
effort: S
foundOn: "BI-15 Badge & QR Backend Integration"
screens: [s34, s43, s44, s56]
depends: []
affects: ["QB-16 Badge & QR QA Backend"]
related: ["BI-15 Badge & QR Backend Integration", "BD-18 Badge & QR Backend Delivery", "S-37 Badge & QR Story", "QB-16 Badge & QR QA Backend", "B-34 Discoverable switch turns on for any string", "B-29 The find-me switch reads the string false as true", "PATCH /rings/:ringId/qr", "POST /qr/static", "PATCH /qr/static/:id"]
pending: []
created: 2026-12-21
updated: 2026-12-21
tags: [bug, bug/done, module/discovery, priority/high, resolution/fixed]
---

# ✅ B-35 · Badge and static code switches turn on for any value

**Found against:** [[BI-15 Badge & QR Backend Integration]] · **Feature:** [[F-18 Badge & QR]] · **Status:** Done · **Resolution:** fixed · **Priority:** High (`critical | high | medium | low`, from `docs.config.json`) · **Deadline:** — · **Effort:** S (S < 1 day, M 1–3 days, L > 3 days)

**Found by:** [[QB-16 Badge & QR QA Backend]] row N8, on build backend `main` `312cff2` (local, not pushed).

## What

**What happens.** The badge's *Accept automatically* switch and the static codes' two switches take a value that is not a boolean, and turn **on** for almost any of them:

| Sent | `PATCH /rings/:ringId/qr { autoAccept }` |
|---|---|
| `"yes"` · `"abc"` · `1` · `2` | 200, `true` |
| `"false"` | 200, **`true`** (saved in `ring_badge_settings`) |
| `0` | 200, `false` |
| `null` | 400 `autoAccept must be a boolean value` |

The same on the static codes: `POST /qr/static { autoAccept: "false" }` creates the code with auto-accept **on**, `PATCH /qr/static/:id { autoAccept: "false" }` turns it **on**, and `PATCH /qr/static/:id { isActive: "false" }` leaves a code the owner meant to turn off **on**. A client that sends `"false"` as a string places scanners straight into a Ring without the owner's say, or keeps a printed code working after the owner turned it off.

**What should happen.** Only a JSON boolean is taken; anything else is 400 validation and nothing is written ([[BI-15 Badge & QR Backend Integration]]: "400 when not a boolean"; [[S-37 Badge & QR Story]] S17: auto-accept is off by default and only the owner turns it on; S18: a turned-off code stops opening). `PATCH /users/me` already reads `"false"` as false (`coreRingOpenToStrangers`, `findableByPinName`), so the fix exists in the codebase.

**Where.** `PATCH /api/v1/rings/:ringId/qr`, `POST /api/v1/qr/static`, `PATCH /api/v1/qr/static/:id` (S17, S18). The same cause as [[B-34 Discoverable switch turns on for any string|B-34]] and [[B-29 The find-me switch reads the string false as true|B-29]]: the global `ValidationPipe`'s implicit conversion turns the value into `Boolean(value)` before `@IsBoolean()` checks it.

**To reproduce.** As the owner of a live Ring with auto-accept off: `PATCH /rings/<ringId>/qr` with `{"autoAccept":"false"}` answers 200 `{"autoAccept":true}`, and the next `POST /rings/<ringId>/qr` shows `autoAccept: true`.

**On which build.** Backend `main` `312cff2` (local, not pushed), 2026-12-21, Node 22.22.2, on the scratch database `social_pin_qa_20261221` (migrated, seeded, dropped).

The fix is `/backend`'s. It sets `in-progress` when it starts and `ready` when the fix ships (status, tag, H1 and the Status segment only; the fix itself is recorded in its own delivery note, with a flag line here); QA re-tests N8 on a named build and closes the bug or reopens it.

## Design

- [[Screen Index#s34|s34]], [[Screen Index#s43|s43]], [[Screen Index#s44|s44]], [[Screen Index#s56|s56]]

## Impact

Output of `node scripts/build-tree.mjs --impact B-35` when the bug was filed: the notes the fix touches and that must be updated or flagged when it ships.

- [[BI-15 Badge & QR Backend Integration]] — related →
- [[F-18 Badge & QR]] — wikilink →
- [[BD-18 Badge & QR Backend Delivery]] — where the fix is recorded
- [[QB-16 Badge & QR QA Backend]] — affects → (N8 re-run)

## Definition of done

- [x] The behaviour is fixed, or the notes are corrected, as the decision says (`resolution:` set, the tag `resolution/<id>` with it)
- [x] The QA row that found it re-run against the fix, on a named build
- [x] `depends` / `affects` / `related` declared; notes listed by `--impact` updated or flagged
- [x] `node scripts/build-tree.mjs` run; tree, board and backlog committed

## Log

- 2026-12-21 · filed with --scaffold bug, found against BI-15 Badge & QR Backend Integration, from QB-16 row N8 on backend `main` `312cff2`
- 2026-12-21 · re-test · build `cac4c83` (local throwaway `qa/retest-b35-b36`: `312cff2` plus the fix branch `badge/F-18/strict-booleans` @ `c1ad4fb` and `connections/F-14/pin-name-core-ring` @ `8237574`, not on `main`), localhost:3122, Node 22.22.2, throwaway database dropped · **passed**: `PATCH /rings/:ringId/qr`, `POST /qr/static` and `PATCH /qr/static/:id` take `true`, `false`, `"true"`, `"false"` only; `"yes"`, `"abc"`, `1`, `2`, `0`, `null`, `{}`, `[]` each answer 400 with nothing written (checked from true and from false); `isActive: "false"` turns a static code off. N9–N17 unchanged. Side effect of the fix, as the fix branch says: `label: null` and `ringId: null` on `PATCH /qr/static/:id` now answer 400. Unit tests 2256 of 2256, e2e 78 of 82 (the four failures `main` has). Not closed: the fix is not on backend `main` yet; it closes once `/backend` merges it and sets this bug `ready`, on the user's word.
- 2026-12-21 · `tickets/qa/M-04-discovery/F-18-badge-qr/B-35-closed` · **closed**, `done`, `resolution: fixed`, on khaled's word · the fix is on backend local `main` `5e40fab` (merge `322aea8` of `badge/F-18/strict-booleans` `c1ad4fb`, not pushed), set `ready` by `/backend` ([[BD-18 Badge & QR Backend Delivery]], [[BI-15 Badge & QR Backend Integration]] describe it). Confirmed the merged code is the code re-tested on `cac4c83`: `312cff2..322aea8` and `312cff2..c1ad4fb` carry the same patch (`git patch-id`), both based on `312cff2`; typecheck clean and 2256/2256 unit tests on the merged `main` (fix session). No live API run on `5e40fab` itself. [[QB-16 Badge & QR QA Backend]] N8 → passing.
