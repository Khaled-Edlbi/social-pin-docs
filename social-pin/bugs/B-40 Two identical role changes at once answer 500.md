---
id: B-40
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
affects: ["QB-33 Operator Panel QA Backend"]
related: ["BI-30 Operator Panel Backend Integration", "BD-43 Operator Panel Backend Delivery", "S-117 Operator Panel Story", "POST /admin/users/:userId/roles", "DELETE /admin/users/:userId/roles/:assignmentId", "E_ADMIN_04", "E_ADMIN_05"]
pending: []
created: 2026-12-30
updated: 2026-12-30
tags: [bug, bug/done, resolution/fixed, module/dashboard, priority/medium]
---

# ✅ B-40 · Two identical role changes at once answer 500

**Found against:** [[BI-30 Operator Panel Backend Integration]] · **Feature:** [[F-42 Operator Panel]] · **Status:** Done · **Priority:** Medium · **Deadline:** — · **Effort:** S

**Found by:** [[QB-33 Operator Panel QA Backend]] rows B27, B29 and B34, on build backend `main` `dd01990` (2026-12-30).

## What

**What happens.** The same role granted twice at the same moment answers 201 and 500; the same grant revoked twice at the same moment answers 200 and 500. The data is right each time: one grant, or none.

**What should happen.** The second grant is 409 `E_ADMIN_05`, the second revoke 404 `E_ADMIN_04` ([[BI-30 Operator Panel Backend Integration|BI-30]]), as when the two are sent one after the other.

**Where.** `POST /admin/users/:userId/roles` (`admin-role.service.ts` line 155) and `DELETE /admin/users/:userId/roles/:assignmentId` (line 211): the database refuses the second write and the refusal was not turned into the error of the contract.

**On which build.** Backend `main` `dd01990`, built on its own, fresh database with the 46 migrations, 2026-12-30.

The fix was the backend's.

## Design

No screen id: the operator's roles of one account.

## Impact

- [[QB-33 Operator Panel QA Backend]]: rows B27, B29, B34, re-run
- [[BD-43 Operator Panel Backend Delivery]]: the fix to record; the contract does not change

## Definition of done

- [x] Of two identical grants or revokes at once, the second answers the error of the contract
- [x] QB-33 B27, B29 and B34 re-run against the fix, on a named build
- [x] `resolution: fixed`, the tag `resolution/fixed`, set by QA after the re-test passes
- [x] `node scripts/build-tree.mjs` run; the generated files committed

## Log

- 2026-12-30 · filed with --scaffold bug, found against BI-30 Operator Panel Backend Integration
- 2026-12-30 · fixed by the backend, `613c37e` (`BD-43/admin/parallel-role-changes`), on `main` by `068654e`
- 2026-12-30 · `docs/qa/M-10-dashboard/dashboard-backend-run` · re-test on backend `main` `068654e`, built alone with a fresh database: passed. QB-33 B27, B29 and B34 as expected, each 20 times of 20. Recorded as `done`, `resolution: fixed`.
