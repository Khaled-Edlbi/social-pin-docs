---
id: B-35
type: bug
module: discovery
feature: badge-qr
status: todo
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
tags: [bug, bug/todo, module/discovery, priority/high]
---

# ⬜ B-35 · Badge and static code switches turn on for any value

**Found against:** [[BI-15 Badge & QR Backend Integration]] · **Feature:** [[F-18 Badge & QR]] · **Status:** To do · **Priority:** High (`critical | high | medium | low`, from `docs.config.json`) · **Deadline:** — · **Effort:** S (S < 1 day, M 1–3 days, L > 3 days)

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

- [ ] The behaviour is fixed, or the notes are corrected, as the decision says (`resolution:` set, the tag `resolution/<id>` with it)
- [ ] The QA row that found it re-run against the fix, on a named build
- [ ] `depends` / `affects` / `related` declared; notes listed by `--impact` updated or flagged
- [ ] `node scripts/build-tree.mjs` run; tree, board and backlog committed

## Log

- 2026-12-21 · filed with --scaffold bug, found against BI-15 Badge & QR Backend Integration, from QB-16 row N8 on backend `main` `312cff2`
