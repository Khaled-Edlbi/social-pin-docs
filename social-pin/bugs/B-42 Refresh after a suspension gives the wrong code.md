---
id: B-42
type: bug
module: dashboard
feature: operator-panel
status: done
resolution: fixed
priority: medium
effort: S
foundOn: "BI-30 Operator Panel Backend Integration"
screens: []
depends: []
affects: ["QB-33 Operator Panel QA Backend", "QB-04 Account QA Backend"]
related: ["BI-30 Operator Panel Backend Integration", "BD-43 Operator Panel Backend Delivery", "BD-02 Auth & Sign-up Backend Delivery", "BI-02 Auth & Sign-up Backend Integration", "S-117 Operator Panel Story", "PATCH /admin/users/:id/status", "POST /auth/refresh", "E_AUTH_03", "E_AUTH_04"]
pending: []
created: 2026-12-30
updated: 2026-12-30
tags: [bug, bug/done, resolution/fixed, module/dashboard, priority/medium]
---

# ✅ B-42 · Refresh after a suspension gives the wrong code

**Found against:** [[BI-30 Operator Panel Backend Integration]] · **Feature:** [[F-42 Operator Panel]] · **Status:** Done · **Priority:** Medium · **Deadline:** — · **Effort:** S

**Found by:** [[QB-33 Operator Panel QA Backend]] row B20, on build backend `main` `dd01990` (2026-12-30).

## What

**What happens.** Staff suspend an account. The person's app then refreshes its session and is told 401 `E_AUTH_04`, the session is no longer valid, so it reads as an ordinary sign-out. Every other call says 401 `E_AUTH_03`, the account is not active.

**What should happen.** The refresh says `E_AUTH_03` too ([[BI-30 Operator Panel Backend Integration|BI-30]], [[BI-02 Auth & Sign-up Backend Integration|BI-02]]), so the app can tell the person that the account is suspended.

**Where.** `POST /auth/refresh`, `auth.service.ts` line 265: the suspension revokes the sessions, and a revoked session was refused before the account's own state was looked at.

**On which build.** Backend `main` `dd01990`, built on its own, fresh database with the 46 migrations, 2026-12-30.

A deleted account's refresh still answers `E_AUTH_04`; no row asks otherwise.

The fix was the backend's.

## Design

No screen id: any call of the app after a suspension.

## Impact

- [[QB-33 Operator Panel QA Backend]]: row B20, re-run
- [[QB-04 Account QA Backend]]: row B21 said the refresh is refused as no longer valid; corrected
- [[BD-02 Auth & Sign-up Backend Delivery]], [[BI-02 Auth & Sign-up Backend Integration]]: they already promise `E_AUTH_03` here; the contract does not change

## Definition of done

- [x] A suspended account's refresh answers 401 `E_AUTH_03`
- [x] QB-33 B20 re-run against the fix, on a named build
- [x] `resolution: fixed`, the tag `resolution/fixed`, set by QA after the re-test passes
- [x] `node scripts/build-tree.mjs` run; the generated files committed

## Log

- 2026-12-30 · filed with --scaffold bug, found against BI-30 Operator Panel Backend Integration
- 2026-12-30 · fixed by the backend, `7a8d59e` (`BD-02/auth/refresh-after-suspension`), on `main` by `068654e`
- 2026-12-30 · `docs/qa/M-10-dashboard/dashboard-backend-run` · re-test on backend `main` `068654e`, built alone with a fresh database: passed. QB-33 B20 as expected. Recorded as `done`, `resolution: fixed`.
