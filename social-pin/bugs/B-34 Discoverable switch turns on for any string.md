---
id: B-34
type: bug
module: events
feature: exhibitor
status: ready
priority: high
effort: S
foundOn: "BI-27 Exhibitor Backend Integration"
screens: [s63, s64, s65]
depends: []
affects: ["QB-24 Exhibitor QA Backend"]
related: ["BI-27 Exhibitor Backend Integration", "BD-24 Exhibitor Backend Delivery", "S-59 Exhibitor Story", "QB-24 Exhibitor QA Backend", "PATCH /businesses/:id/events/:eventId"]
pending: []
created: 2026-12-03
updated: 2026-12-03
tags: [bug, bug/ready, module/events, priority/high]
---

# 📨 B-34 · Discoverable switch turns on for any string

> ⚠ Affected by [[BD-24 Exhibitor Backend Delivery]] (2026-12-03): fixed, ready for re-test: BD-24/exhibitor/discoverable-strict-boolean @ 84dfb1d merged to backend main 6dfabe5 (local, not pushed). The discoverable body takes only a JSON boolean; any string, number, null, missing or extra field is 400 with nothing written. B51 passed on 6dfabe5 in the fix's own run. For /qa

**Found against:** [[BI-27 Exhibitor Backend Integration]] · **Feature:** [[F-24 Exhibitor]] · **Status:** Ready · **Priority:** High (`critical | high | medium | low`, from `docs.config.json`) · **Deadline:** — · **Effort:** S (S < 1 day, M 1–3 days, L > 3 days)

**Found by:** [[QB-24 Exhibitor QA Backend]] row B51, on build backend `main` `3f453a7` (local).

## What

**What happens.** The "Discoverable via Gemma" switch accepts a string and turns **on** for any non-empty one. Starting from off each time, the answer and the database agree:

| Sent `discoverable` | Answer |
|---|---|
| `"yes"` | 200, `true` |
| `"false"` | 200, **`true`** |
| `"no"` · `"0"` · `1` | 200, `true` |
| `0` · `""` | 200, `false` |
| `null` · missing | 400 validation |

A client that sends `"false"` as a string switches the stand on, so Smart Match may suggest the company against the owner's choice.

**What should happen.** Only a JSON boolean is taken; anything else is 400 validation and nothing is written. S-59 S5 says the switch is **off by default** and only the owner turns it on; the S5 contract says "the field is required and must be a boolean".

**Where.** `PATCH /api/v1/businesses/:id/events/:eventId` (S5). The backend report reads it as the global `ValidationPipe` (`common/bootstrap/configure-app.ts`: `transform: true` with `enableImplicitConversion: true`) turning the value into `Boolean(value)` before `@IsBoolean()` checks it. Other boolean body fields across the API may do the same; they are not QB-24 rows and were not checked.

**To reproduce.** As Sara, with Azzam Trading's stand off: `PATCH /businesses/e0000000-0000-4000-8000-000000000032/events/<eventId>` with `{"discoverable":"false"}` answers 200 `{"discoverable":true}`, and `exhibitors.discoverable` reads `t`.

**On which build.** Backend `main` `3f453a7` (local), 2026-12-03, on a scratch database with the seed.

The fix is `/backend`'s. It sets `in-progress` when it starts and `ready` when the fix ships (status, tag, H1 and the Status segment only; the fix itself is recorded in its own delivery note, with a flag line here); QA re-tests B51 on a named build and closes the bug or reopens it.

## Design

- [[Screen Index#s63|s63]], [[Screen Index#s64|s64]], [[Screen Index#s65|s65]]

## Impact

Output of `node scripts/build-tree.mjs --impact B-34` when the bug was filed: the notes the fix touches and that must be updated or flagged when it ships.

- [[BI-27 Exhibitor Backend Integration]] — related →
- [[F-24 Exhibitor]] — wikilink →
- [[QB-24 Exhibitor QA Backend]] — affects → (B51 re-run)

## Definition of done

- [ ] The behaviour is fixed, or the notes are corrected, as the decision says (`resolution:` set, the tag `resolution/<id>` with it)
- [ ] The QA row that found it re-run against the fix, on a named build
- [ ] `depends` / `affects` / `related` declared; notes listed by `--impact` updated or flagged
- [ ] `node scripts/build-tree.mjs` run; tree, board and backlog committed

## Log

- 2026-12-03 · filed with --scaffold bug, found against BI-27 Exhibitor Backend Integration
- 2026-12-03 · QB-24 run on backend `main` `3f453a7`: row B51 failed as above. For `/backend`.
