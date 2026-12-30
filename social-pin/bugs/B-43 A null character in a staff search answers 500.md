---
id: B-43
type: bug
module: dashboard
feature: operator-panel
status: todo
priority: low
effort: S
foundOn: "BI-30 Operator Panel Backend Integration"
screens: []
depends: []
affects: ["QB-33 Operator Panel QA Backend"]
related: ["BI-30 Operator Panel Backend Integration", "BD-43 Operator Panel Backend Delivery", "S-117 Operator Panel Story", "GET /admin/users", "GET /admin/roles"]
pending: []
created: 2026-12-30
updated: 2026-12-30
tags: [bug, bug/todo, module/dashboard, priority/low]
---

# ⬜ B-43 · A null character in a staff search answers 500

**Found against:** [[BI-30 Operator Panel Backend Integration]] · **Feature:** [[F-42 Operator Panel]] · **Status:** To do · **Priority:** Low · **Deadline:** — · **Effort:** S

**Found by:** the run of [[QB-33 Operator Panel QA Backend]], outside its rows, on build backend `main` `dd01990` (2026-12-30).

## What

**What happens.** `GET /admin/users?search=%00` and `GET /admin/roles?name=%00` answer 500. Only an operator can call them, and nobody types this character, so it matters little: a wrong answer, no data shown or lost.

**What should happen.** 400, as for any other value a search cannot take.

**Where.** The two search filters (`search` of the accounts, `name` in `search-role.dto.ts`): the text goes to PostgreSQL as it came, and PostgreSQL refuses a null character. Other searches of the API may do the same; they were not tried.

**On which build.** Backend `main` `dd01990`, built on its own, fresh database with the 46 migrations, 2026-12-30. The fixes on `main` since then do not touch it.

The fix is the backend's: `/backend` sets this bug `in-progress` when it starts and `ready` when the fix is on `main`; QA tries the two calls on that build and closes or reopens it.

## Design

No screen id: the operator's Accounts and Roles searches.

## Impact

- [[BI-30 Operator Panel Backend Integration]], [[BD-43 Operator Panel Backend Delivery]]: the fix to record
- [[QB-33 Operator Panel QA Backend]]: `pending` until the re-test

## Definition of done

- [ ] Both calls answer 400
- [ ] The two calls re-tested by QA against the fix, on a named build
- [ ] `resolution` and its tag set by QA after the re-test
- [ ] `node scripts/build-tree.mjs` run; the generated files committed

## Log

- 2026-12-30 · filed with --scaffold bug, found against BI-30 Operator Panel Backend Integration
- 2026-12-30 · `docs/qa/M-10-dashboard/dashboard-backend-run` · found by the QB-33 run on backend `main` `dd01990`, outside its rows; not fixed. For `/backend`
