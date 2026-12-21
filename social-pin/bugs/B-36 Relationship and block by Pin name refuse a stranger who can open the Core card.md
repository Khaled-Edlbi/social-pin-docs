---
id: B-36
type: bug
module: connections
feature: connections
status: done
resolution: fixed
priority: high
effort: S
foundOn: "BI-16 Connections Backend Integration"
screens: [s44, s45, s46, s47, s62]
depends: []
affects: ["QB-15 Connections QA Backend"]
related: ["BI-16 Connections Backend Integration", "BD-14 Connections Backend Delivery", "S-23 Connections Story", "QB-15 Connections QA Backend", "BD-08 Ring Access Engine Backend Delivery", "BI-05 Ring Access Engine Backend Integration", "BI-19 Discover Hub & Search Backend Integration", "D-62 Signed-in people may open a stranger's Core Ring", "GET /connections/relationship", "POST /blocks"]
pending: []
created: 2026-12-21
updated: 2026-12-21
tags: [bug, bug/done, module/connections, priority/high, resolution/fixed]
---

# ✅ B-36 · Relationship and block by Pin name refuse a stranger who can open the Core card

**Found against:** [[BI-16 Connections Backend Integration]] · **Feature:** [[F-14 Connections]] · **Status:** Done · **Resolution:** fixed · **Priority:** High (`critical | high | medium | low`, from `docs.config.json`) · **Deadline:** — · **Effort:** S (S < 1 day, M 1–3 days, L > 3 days)

**Found by:** [[QB-15 Connections QA Backend]] row C7, on build backend `main` `312cff2` (local, not pushed).

## What

**What happens.** Since D-62 a signed-in stranger opens someone's Core Ring card by Pin name (`GET /views/pin/:pinName` 200, while the owner's *Core Ring open to strangers* switch is on). From that same card, the two calls that act on it by Pin name refuse the same viewer:

| Call, by the stranger, on the card that just opened | Answer |
|---|---|
| `GET /views/pin/<pin>` | 200, the Core Ring card |
| `GET /connections/relationship?pinName=<pin>` | **404 `E_RING_ACCESS_01`** |
| `POST /blocks { pinName: <pin> }` | **404 `E_RING_ACCESS_01`** |

So the card's button cannot learn where the viewer stands (after a decline it should read *Declined*, C7; it reads the card's 404, while the same request read by `?qrToken=` answers 200 `DECLINED`), and the viewer cannot block the person whose card is in front of them.

**What should happen.** [[BI-16 Connections Backend Integration]]: relationship "needs a card that opens", and *Block* is `POST /blocks { pinName }` on a card opened by Pin name; both answer the card's 404 only "when the card is not available". This card is available ([[BI-05 Ring Access Engine Backend Integration]], [[D-62 Signed-in people may open a stranger's Core Ring|D-62]]), so relationship answers 200 `{ state, requestId }` (here `DECLINED`, [[S-23 Connections Story]] S19) and block answers 201. Turning the switch off, or a block, still gives the one 404.

**Where.** `GET /api/v1/connections/relationship?pinName=` and `POST /api/v1/blocks { pinName }`: their "can this viewer open the card" check does not use the D-62 rule (`coreRingOpenToStrangerFilter` / `resolvePinViewAccess`), which only `/views/pin` reads. Connect by Pin name has its own rule (`assertFoundByPinName`, the find-me switch), and whether it should follow D-62 too is the open gap in [[BD-08 Ring Access Engine Backend Delivery]]: not part of this bug.

**To reproduce.** Owner O (switch on, no shared Ring with S), stranger S: S sends `POST /connections/requests { pinName: <O> }` (201 PENDING, O findable), O declines it (200), then S calls `GET /views/pin/<O>` → 200 and `GET /connections/relationship?pinName=<O>` → 404 `E_RING_ACCESS_01`; `POST /blocks { pinName: <O> }` → 404.

**On which build.** Backend `main` `312cff2` (local, not pushed), 2026-12-21, Node 22.22.2, on the scratch database `social_pin_qa_20261221` (migrated, seeded, dropped).

The fix is `/backend`'s. It sets `in-progress` when it starts and `ready` when the fix ships (status, tag, H1 and the Status segment only; the fix itself is recorded in its own delivery note, with a flag line here); QA re-tests C7 on a named build and closes the bug or reopens it.

## Design

- [[Screen Index#s44|s44]], [[Screen Index#s45|s45]], [[Screen Index#s46|s46]], [[Screen Index#s47|s47]], [[Screen Index#s62|s62]]

## Impact

Output of `node scripts/build-tree.mjs --impact B-36` when the bug was filed: the notes the fix touches and that must be updated or flagged when it ships.

- [[BI-16 Connections Backend Integration]] — related →
- [[F-14 Connections]] — wikilink →
- [[BD-14 Connections Backend Delivery]] — where the fix is recorded
- [[QB-15 Connections QA Backend]] — affects → (C7 re-run)

## Definition of done

- [x] The behaviour is fixed, or the notes are corrected, as the decision says (`resolution:` set, the tag `resolution/<id>` with it)
- [x] The QA row that found it re-run against the fix, on a named build
- [x] `depends` / `affects` / `related` declared; notes listed by `--impact` updated or flagged
- [x] `node scripts/build-tree.mjs` run; tree, board and backlog committed

## Log

- 2026-12-21 · filed with --scaffold bug, found against BI-16 Connections Backend Integration, from QB-15 row C7 on backend `main` `312cff2`
- 2026-12-21 · re-test · build `cac4c83` (local throwaway `qa/retest-b35-b36`: `312cff2` plus the fix branches `badge/F-18/strict-booleans` @ `c1ad4fb` and `connections/F-14/pin-name-core-ring` @ `8237574`, not on `main`), localhost:3122, Node 22.22.2, throwaway database dropped · **passed**: a stranger whose Core card opens reads relationship by Pin name 200 (`NONE` before any request, `DECLINED` with the request's id after a decline, the same as by `qrToken`) and blocks by Pin name 201 (then the card, the relationship and the owner's view of them answer the one 404; an unblock opens both cards again). The switch off, a block by the owner, a deleted and a suspended owner answer the 404 body of an unknown Pin name (3–6 ms, no floor on this path), and no block row is written. A member unchanged; Connect by Pin name unchanged (follows the find-me switch). Not closed: the fix is not on backend `main` yet; it closes once `/backend` merges it and sets this bug `ready`, on the user's word.
- 2026-12-21 · `tickets/qa/M-02-connections/F-14-connections/B-36-closed` · **closed**, `done`, `resolution: fixed`, on khaled's word · the fix is on backend local `main` `5e40fab` (merge of `connections/F-14/pin-name-core-ring` `8237574`, not pushed), set `ready` by `/backend` ([[BD-14 Connections Backend Delivery]], [[BI-16 Connections Backend Integration]] describe it). Confirmed the merged code is the code re-tested on `cac4c83`: `322aea8..5e40fab` and `312cff2..8237574` carry the same patch (`git patch-id`), both based on `312cff2`; typecheck clean and 2256/2256 unit tests on the merged `main` (fix session). No live API run on `5e40fab` itself. [[QB-15 Connections QA Backend]] C7 → passing.
