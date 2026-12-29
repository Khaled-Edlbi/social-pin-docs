---
id: B-37
type: bug
module: identity
feature: auth
status: done
resolution: fixed
priority: high
effort: S
foundOn: "FD-05 Auth & Sign-up Frontend Delivery"
screens: [s68]
depends: []
affects: []
related: ["FD-05 Auth & Sign-up Frontend Delivery", "QF-05 Auth & Sign-up QA Frontend", "S-02 Auth & Sign-up Story"]
pending: []
created: 2026-12-29
updated: 2026-12-29
tags: [bug, bug/done, module/identity, priority/high, resolution/fixed]
---

# ✅ B-37 · Sign out on Me sits under the tab bar

**Found against:** [[FD-05 Auth & Sign-up Frontend Delivery]] · **Feature:** [[F-02 Auth & Sign-up]] · **Status:** Done · **Priority:** High (`critical | high | medium | low`, from `docs.config.json`) · **Deadline:** — · **Effort:** S (S < 1 day, M 1–3 days, L > 3 days)

**Found by:** [[QF-05 Auth & Sign-up QA Frontend]] AU-42, AU-43, AU-46, AU-47, AU-83 and AU-84, on build `social_pin` `main` @ `1919857` (2026-12-29), emulator Medium_Phone, `development` flavor.

## What

**What happens.** On Me ([[Screen Index#s68|s68]]), scrolled all the way down, the Sign out card stays under the floating tab bar: only a sliver of its top edge shows to the left and right of the Badge button, and its label never does. Tapping that sliver does open "Sign out?", so it can be reached, but only by someone who knows it is there. The six Patrol cases that sign out from Me scroll to it and fail with `me.signOut` found but not hit-testable.

**What should happen.** [[S-02 Auth & Sign-up Story|Auth & Sign-up · S6]]: signing out is on Me. The last row of Me scrolls clear of the tab bar, with its label readable and tappable, as every other row is.

**Where.** [[Screen Index#s68|s68]] Me, the list's bottom padding against the floating tab bar; test id `me.signOut`.

**On which build.** `social_pin` `main` @ `1919857`; it passed on `778d9b4` (2026-11-23), so the Me layout changed since.

The fix is `/frontend`'s. That agent sets `in-progress` when it starts and `ready` when the fix ships (status, tag, H1 and the Status segment only; the fix itself is recorded in its own delivery note, with a flag line here); QA re-tests a `ready` bug and closes it or reopens it.

## Design

- [[Screen Index#s68|s68]]

## Impact

Output of `node scripts/build-tree.mjs --impact B-37` when the bug was filed: the notes the fix touches and that must be updated or flagged when it ships.

- [[FD-05 Auth & Sign-up Frontend Delivery]] — related →
- [[F-02 Auth & Sign-up]] — wikilink →

## Definition of done

- [x] The behaviour is fixed, or the notes are corrected, as the decision says (`resolution:` set, the tag `resolution/<id>` with it)
- [x] AU-42, AU-43, AU-46, AU-47, AU-83 and AU-84 re-run against the fix, on a named build
- [x] `depends` / `affects` / `related` declared; notes listed by `--impact` updated or flagged
- [x] `node scripts/build-tree.mjs` run; tree, board and backlog committed

## Log

- 2026-12-29 · filed with --scaffold bug, found against FD-05 Auth & Sign-up Frontend Delivery: QF-05's re-run on social_pin main 1919857 (six sign-out cases fail on it) and seen by hand on the emulator · `/qa`
- 2026-12-29 · set `ready` by /frontend: fixed in social_pin `ddfa2b2` (Me pads by the Scaffold's full bottom padding), recorded in [[FD-05 Auth & Sign-up Frontend Delivery]]
- 2026-12-29 · re-tested on social_pin main `ddfa2b2` (local), emulator Medium_Phone: AU-42, AU-43, AU-46, AU-47, AU-83 and AU-84 pass in Patrol; by hand Sign out sits whole above the tab bar, its sheet opens and signing out lands on Welcome. Closed `done`, `resolution: fixed` · `/qa`
