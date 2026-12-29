---
id: QF-04
type: qa-frontend
module: identity
feature: account
status: passing
scope: feature
screens: [s68, s01, s11, s70]
owner: "Omar Fostok"
depends: ["FD-04 Account Frontend Delivery"]
affects: []
related: ["S-01 Account Story", "BI-01 Account Backend Integration", "FR-01 Account Frontend Requirements", "QB-04 Account QA Backend", "BI-02 Auth & Sign-up Backend Integration", "S-87 Error Contract Story", "S-117 Operator Panel Story", "D-20 The changed address still signs in, the words are corrected", "B-01 An unverified changed email still signs in", "B-02 Deleted account answers 401, not the documented 404 E_USER_01", "B-23 A deleted account opened cold lands on Home, not Welcome", "B-24 A suspended account stays signed in when the account read says SUSPENDED", "B-25 The change sheet doesn't focus the field after a taken error", "B-26 The delete sheet doesn't say every Ring, projection and session goes", "B-27 Opening the phone sheet throws an invisible semantics node error", "GET /users/me", "PATCH /users/me", "DELETE /users/me", "GET /profiles", "PATCH /profiles/:id", E_USER_01, E_USER_02, E_USER_03, E_AUTH_03, E_AUTH_04]
pending: []
unmet: []
created: 2026-10-26
updated: 2026-12-29
tags: [qa-frontend, qa-frontend/passing, module/identity, layer/qa]
---

# 🧪 Account · QA Frontend

**Feature:** [[F-01 Account]] · **Verifies:** [[FD-04 Account Frontend Delivery]] against [[S-01 Account Story]] · **Verdict:** ✅ Passing · 2026-12-29 · `social_pin` `1919857` · AC-42 re-checked against S7's new words ([[D-62 Signed-in people may open a stranger's Core Ring|D-62]]): the Patrol case and the screen both match; nothing pending or unmet. 2026-12-27 on `1b49032`: AC-41 to AC-48 all run, AC-42 failing against S7's old words. Earlier that day on `036ce8e`: 4 of 8 run. Before: 2026-11-09 · `0aaca9e` · 36 of 36 tests, every row run (the first run that day, on `b646053`, was 31 of 36: B-23 to B-27, all closed)

Expected behaviour of the screens, as artefacts: journeys, states and copy to check a build against, **not test code**. `status: passing` or `failing` after a run; the verdict tells the PM whether the story can be fulfilled (passing with nothing pending or unmet). A failing row is one of two things: a story part the delivery does not fulfil goes in `unmet`; a part built as asked that breaks is a bug, named in `pending`.

## Scope

- **Screens:** [[Screen Index#s68|s68]] Me / Account: the profile card (as the header), the plan card, the ACCOUNT group and its change email / phone sheet, the PRIVACY group and its pickers, Delete account; the sign-out states that land on [[Screen Index#s01|s01]] Welcome; Upgrade → [[Screen Index#s70|s70]]. Me also carries the profile editor (F-07) and the Connections and Blocked people rows (F-14): these rows only check that Account's rows still work beside them (AC-21, AC-34).
- **56 rows, AC-01 to AC-48 and DA-01 to DA-08** (with AC-01b, AC-03b, AC-13b, DA-02b, DA-04b; AC-41 to AC-48 added 2026-12-27 for S7 and the S4 404 on any route, from the user's request, not the client's list), from the client's case list `social_pin/docs/testing/patrol/F-01 Account test cases.md` (2026-11-09), which replaces the checklist F1–F20 and the Maestro flows in `.maestro/account/`. The *Was* column names the old F row. AC-40 was added after the list: it is in the list's run results, not its case tables.
- **How a row runs** (Patrol, Android emulator, `development` flavor):
  - **R**: against the development API, a new account per test (`qa+<timestamp>@socialpin.test`) deleted at the end; read-only rows use the fixed QA account;
  - **F**: against a fake backend the test controls (`GET` / `PATCH` / `DELETE /users/me` that behave like the server), for what the server can't produce on demand;
  - **R+F**: both.
- **S6 (lose access) runs on the fake backend only:** the dev API has no route that suspends an account ([[S-117 Operator Panel Story|Operator Panel · S3]]). The old F19 is now AC-15, AC-32 and AC-33.
- **Not here:** the server's rules (normalisation, uniqueness, the soft delete, released email and phone, revoked sessions), checked by [[QB-04 Account QA Backend]]; the Upgrade flow (s70 has no backend), linked accounts, devices, the connection count's rules (F-03), the profile editor's contents (F-07), Connections and Blocked people (F-14).

## Journeys

### A · Me: who you are, your plan, your account (s68) · S1

| # | Story | Steps | Expected | Run | Was | Checked |
|---|---|---|---|---|---|---|
| AC-01 | S1 | Sign up → Me | Plan card "Free plan" with **Upgrade**; ACCOUNT: Email = the address signed up with, **Verified**; Phone **Add**; no "Confirming a new email…" note | R | F2, F3 | ✅ |
| AC-01b | S1 | The QA account signs in → Me | "Last signed in" as a relative time | R | F2 | ✅ |
| AC-02 | S1 | `emailVerifiedAt: null`, phone verified | Email **Unverified**, Phone `+963 …` **Verified**; the note "Confirming a new email or number isn't in the app yet." | F | F2 | ✅ |
| AC-03 | S1 | `accountType: PRO` | "Pro plan", no Upgrade (no header badge: FD-04 deviation) | F | F3 | ✅ |
| AC-03b | S1 | Free → Upgrade | s70 opens | F | F3 | ✅ |
| AC-10 | S1 | Email unverified; the server now says verified; background → foreground | `GET /users/me` again; **Verified**, the note goes | F | F4 | ✅ |
| AC-12 | S1 | As AC-10, `accountType` now `PRO` | "Pro plan" without a restart | F | F4 | ✅ |
| AC-20 | S1 | Sign up as "Patrol Tester" → Me | The card: the default profile's full name and `!pinName` (`GET /profiles`), the Ring count, avatar or initials; `GET /users/me` carries no name | R+F | F1 | ✅ |
| AC-21 | S1 | Me → tap the card | The profile editor (F-07) opens | F | — | ✅ |
| AC-22 | S1 | Me, top to bottom | No "Manage account", no "password" | R | F5 | ✅ |
| AC-23 | S1 | Known tokens and code → Me, both sheets, Privacy, Delete | No code, token, "Bearer" or "password" rendered | F | F5 | ✅ |
| AC-24 | S1 | Me's first call answers 401, the refresh succeeds | One `POST /auth/refresh`, then `GET /users/me` again; still signed in | F | — | ✅ |
| AC-34 | S1 | Me with Connections (3), Blocked people, Linked accounts | Those rows are there; Privacy "Not set", the email change works, Sign out and Delete under them | F | — | ✅ |
| AC-35 | Motion | Animations off → Me | Me arrives and stays still | F | — | ✅ |
| AC-38 | States | `GET /users/me` answers 500 | No ACCOUNT group; "Free plan"; the rest renders; still signed in | F | state | ✅ |

### B · Change the email (s68 change sheet) · S2

| # | Story | Steps | Expected | Run | Was | Checked |
|---|---|---|---|---|---|---|
| AC-04 | S2 | Email → new address → Save | Sheet closes; "Email changed."; new address **Unverified**; the note; helper "It shows as unverified after you change it."; no promise of a verification email ([[D-20 The changed address still signs in, the words are corrected\|D-20]]) | R | F6 | ✅ |
| AC-05 | S2 | Save unchanged; type → Cancel | Sheet closes; nothing changes | R | F9 | ✅ |
| AC-06 | S2 | `not-an-email` → Save | "Enter an email like name@example.com."; the sheet stays | R | F7 | ✅ |
| AC-07 | S2 | An email on another account → Save | "This email is already on another account."; the sheet stays with what was typed | R | F8 | ✅ |
| AC-25 | S2 | `  Sam.New@Example.COM ` → Save | Body exactly `{ "email": "sam.new@example.com" }`; **Unverified** | F | F6 | ✅ |
| AC-27 | S2, S3 | 409 `E_USER_02`, a bare 409, 409 `E_USER_03` | Taken message inline each time, never `message`; the text kept **and the field focused** | F | F8, F11 | ✅ on the re-run (first run: not focused, [[B-25 The change sheet doesn't focus the field after a taken error\|B-25]], fixed) |
| AC-28 | Edges | `PATCH` answers 500 | Error toast; the sheet stays; Cancel → unchanged | F | — | ✅ |
| AC-29 | Edges | `PATCH` unreachable | Connection toast; the sheet stays | F | — | ✅ |
| AC-30 | States | `PATCH` answers after 2 s; Save ×3 | One `PATCH`; closes once | F | — | ✅ |
| AC-31 | S2 | AC-04 → sign out → sign in with the new address | Home at once; Me shows it **Unverified** ([[B-01 An unverified changed email still signs in\|B-01]], by design, D-20) | R | — | ✅ |
| AC-39 | S2, S3 | Empty / `sam@`; `+963 12` / empty → Save | "Enter your email." / "Enter an email like…" / "That number doesn't look right…" / "Enter your phone number."; no `PATCH` | F | F7, F12 | ✅ |

### C · Change the phone · S3

| # | Story | Steps | Expected | Run | Was | Checked |
|---|---|---|---|---|---|---|
| AC-08 | S3 | A number on another account → Save | "This number is already on another account."; still **Add** | R | F11 | ✅ |
| AC-09 | S3 | `+963 93…` → Save; then clear → Save | "Phone number changed."; `+963 …` left to right, **Unverified**. Clearing: "Enter your phone number.", nothing sent | R | F10, F12 | ✅ |
| AC-26 | S3 | `+971 50 123 4567` → Save | Body exactly `{ "phone": "+971501234567" }`; email still **Verified** | F | F10 | ✅ |
| AC-40 | a11y | Open the phone sheet | Opens with no semantics error | F | — | ✅ on the re-run (first run: "Invisible SemanticsNodes should not be added to the tree", [[B-27 Opening the phone sheet throws an invisible semantics node error\|B-27]], fixed) |

### D · Delete the account · S4

| # | Story | Steps | Expected | Run | Was | Checked |
|---|---|---|---|---|---|---|
| DA-01 | S4 | Me → scroll down | "Delete account" in red, under Sign out | R | F13 | ✅ |
| DA-02 | S4 | Delete account | "Delete your account?", the consequence, "Delete my account" | R | F13 | ✅ |
| DA-02b | S4 | Read the sheet's body | Names that **every Ring, projection and session** goes, and the email and phone become free | F | — | ✅ on the re-run (first run: only the sign-out and the freed email and phone, [[B-26 The delete sheet doesn't say every Ring, projection and session goes\|B-26]], fixed) |
| DA-03 | S4 | The sheet → Cancel | Still signed in on Me | R | F13 | ✅ |
| DA-04 | S4 | The sheet → Delete my account | Welcome, "Your account has been deleted."; Back can't return; a restart stays on Welcome | R | F14 | ✅ |
| DA-04b | S4 | As DA-04 on the fake | One `DELETE /users/me`, no `POST /auth/logout` | F | F14 | ✅ |
| DA-05 | S4 | After DA-04, sign up with the same email | A new sign-up, completes | R | F14 | ✅ |
| DA-06 | S4 | Deleted on another phone | = AC-13 / AC-14 | R | F15 | ✅ through AC-13 and AC-14 |
| DA-07 | Edges | `DELETE` unreachable | Connection toast; still signed in on Me | F | F16 | ✅ |
| AC-36 | Edges | `DELETE` answers 500 | Error toast; still signed in on Me | F | F16 | ✅ |
| AC-13 | S4 | The test deletes the account via the API; background → foreground | Welcome, "Your account has been deleted." ([[B-02 Deleted account answers 401, not the documented 404 E_USER_01\|B-02]] regression) | R | F15 | ✅ |
| AC-13b | S4 | `GET /users/me` answers a bare 404 on resume | The same, no "not found" toast | F | F15 | ✅ |
| AC-14 | S4 | As AC-13, then open the app cold | Welcome with "Your account has been deleted.", never Home | R | F15 | ✅ on the re-run, Welcome in 2.5 s (first run: Home, a test fault, [[B-23 A deleted account opened cold lands on Home, not Welcome\|B-23]], cannot-reproduce) |
| AC-47 | S4 | Signed in on a screen other than Me (a Ring); the account is deleted elsewhere; the next call (not `GET /users/me`) answers 404 `E_USER_01` | Signed out on that call, no `POST /auth/refresh`; Welcome with "Your account has been deleted."; two such calls at once end it once | F | — | ✅ on `1b49032`: heard on the Discover search (`GET /search/pin-names`), not on `GET /users/me`; Welcome with "Your account has been deleted.", said once; no `POST /auth/refresh`; nothing more asked from Welcome. Two 404s at once ending it once is backed by the unit test only |
| AC-48 | S4 | A call answers a bare 404, or a 404 with another code (a missing Ring, `E_RING_01`) | Still signed in; the screen's own not-found handling | F | — | ✅ on `1b49032`: a bare 404 and a 404 `E_RING_01` on the Discover search show the search's own failure; still signed in, no Welcome, no refresh |

### E · Privacy defaults (s68 PRIVACY) · S5

| # | Story | Steps | Expected | Run | Was | Checked |
|---|---|---|---|---|---|---|
| AC-16 | S5 | New account → Privacy; Gender → Female | Each row "Not set", "Hidden from all Rings"; the note; never "public". **Female**, still hidden | R | F17, F18 | ✅ |
| AC-17 | S5 | Marital status → Single, then Single again | The second pick just closes | R | F18 | ✅ |
| AC-18 | S5 | Birthdate → a date → Done | The date shows; a picker, not the editor (FD-04 deviation) | R | F18 | ✅ |

### E2 · Let people find me by Pin name (Privacy) · S7

| # | Story | Steps | Expected | Run | Was | Checked |
|---|---|---|---|---|---|---|
| AC-41 | S7 | An account that never set it → Me → Privacy | The switch is **on** | F | — | ✅ through DS-11: the first move sends `findableByPinName: false` |
| AC-42 | S7 | Privacy → scroll to PEOPLE | Under **PEOPLE**, "Let people find me by Pin name"; under it, what a stranger sees: my name and photo and a Connect button, and my Core Ring too unless I turn off "Strangers can see my Core Ring" ([[D-62 Signed-in people may open a stranger's Core Ring\|D-62]]) | F | — | ✅ on `1919857` (2026-12-29): the Patrol case passes (**PEOPLE** above the switch, the label, and "People who aren't connected with you see your name and photo in Discover, and can send a request. Off: only people in your Rings find you."; "can send a request" stands for the Connect button); on screen, signed in as the QA account on the dev API, the next row is "Strangers can see my Core Ring" with "Signed-in people you're not connected with can open your Core Ring from search. Turned off, they see only your name and photo.", on by default. The Patrol case does not check that row yet. Before: ❌ on `1b49032` against S7's old words (the Core Ring switch came in `62d659e`) |
| AC-43 | S7 | Move the switch off | Saves at once: one `PATCH /users/me { findableByPinName: false }`, the server's value is off | F | — | ✅ DS-11 |
| AC-44 | S7 | Move it back on; the save answers 500 | "Couldn't save that. Try again."; the server's value stays off | F | — | ✅ DS-11 (the message and the request are checked; the switch's own position is not read by the test) |
| AC-45 | S7 | Account A turns it off; account B, not in A's Rings, searches part of A's Pin name in Discover | A is not in B's results, at once; with it on, A is | R | — | ✅ on `1b49032` (dev API): found with it on; not found searched straight after it went off; found again when back on |
| AC-46 | S7 | A blocks B; B searches A's Pin name, with A's switch on and then off | A is never in B's results | R | — | ✅ on `1b49032` (dev API): found before the block; after A blocks B, not found with the switch on, nor off |

### F · Lose access while signed in · S6

| # | Story | Steps | Expected | Run | Was | Checked |
|---|---|---|---|---|---|---|
| AC-15 | S6 | Every call answers 401 `E_AUTH_03`; background → foreground | Welcome, "This account can't sign in right now. Contact support if this keeps happening."; no `POST /auth/refresh`; no retry loop | F | F19 | ✅ |
| AC-32 | S6 | A bare 401, then `POST /auth/refresh` answers 401 `E_AUTH_03` | The same not-active message | F | F19 | ✅ |
| AC-33 | S6 | `GET /users/me` answers 200 `status: SUSPENDED` on resume | Signed out with the not-active message, as at startup | F | F19 | ✅ on the re-run (first run: stayed signed in, [[B-24 A suspended account stays signed in when the account read says SUSPENDED\|B-24]], fixed) |

### G · Across

| # | Story | Steps | Expected | Run | Was | Checked |
|---|---|---|---|---|---|---|
| AC-11 | S3 | Arabic → Phone → Save | Title in Arabic; the number left to right; Unverified in Arabic | R | F20 | ✅ |
| AC-19 | S1, S5 | Arabic → sign up → Me | ACCOUNT in Arabic, right to left; the gender picker in Arabic, Female saved | R | F20 | ✅ |
| DA-08 | S4 | Arabic → Delete → confirm | The deleted message in Arabic | R | F20 | ✅ |

## Screen states

| Screen | State | Expected rendering | Rows |
|---|---|---|---|
| [[Screen Index#s68\|s68]] | account not loaded | No ACCOUNT group; "Free plan"; the rest renders | AC-38 |
| s68 | account loaded | ACCOUNT with Email, Phone (chips or "Add"), "Last signed in"; plan from `accountType` | AC-01, AC-01b |
| s68 | something unverified | "Confirming a new email or number isn't in the app yet." under ACCOUNT | AC-02, AC-04 |
| s68 · change sheet | open | "Change your email" / "Change your phone number", one field, helper "It shows as unverified after you change it.", Save, Cancel | AC-04, AC-09 |
| s68 · change sheet | saving | The loader; Save does nothing until the answer | AC-30 |
| s68 · change sheet | error | The message under the field; the text kept; the field focused | AC-07, AC-27 |
| s68 · Privacy | values | "Not set" or the value; which Rings show it, or "Hidden from all Rings" | AC-16 |
| s68 · delete sheet | open | "Delete your account?", the consequence (every Ring, projection, session; email and phone freed), "Delete my account" in red, Cancel | DA-02, DA-02b |
| [[Screen Index#s01\|s01]] | after a sign-out state | Welcome, nothing to go back to, one message (see *Error copy*) | DA-04, AC-13, AC-15 |

## Flow diagram

```mermaid
flowchart LR
  s68[s68 Me] -->|Email / Phone| sheet[Change sheet]
  sheet -->|200| s68
  sheet -->|409 / invalid| sheet
  s68 -->|Privacy row| picker[Picker]
  picker -->|saved| s68
  s68 -->|Delete → confirm → 200| s01[s01 Welcome]
  s68 -->|resume: 404 / E_AUTH_03 / SUSPENDED| s01
  cold[Cold start] -->|saved session, account gone| s01
  s68 -->|refresh refused 401| s01
```

## Error copy

| ErrorCode | Where | Copy shown |
|---|---|---|
| `E_USER_02` (409) | change email sheet | "This email is already on another account." |
| `E_USER_03` (409) | change phone sheet | "This number is already on another account." |
| — (client check) | change email sheet | "Enter your email." / "Enter an email like name@example.com." |
| — (client check) | change phone sheet | "Enter your phone number." / "That number doesn't look right. Check it and the country code." |
| `E_USER_01` (404), or a bare 404 | any read of `GET /users/me` | Welcome: "Your account has been deleted." |
| `E_USER_01` (404) | any other authenticated call (since `036ce8e`) | Welcome: "Your account has been deleted."; a bare 404 or another code there keeps the session (AC-47, AC-48) |
| — (save failed) | Privacy, the find-me switch | "Couldn't save that. Try again." (AC-44) |
| `E_AUTH_03` (401), or `status: SUSPENDED` | any call / the account read | Welcome: "This account can't sign in right now. Contact support if this keeps happening." |
| `E_AUTH_04` (401) | the refresh | Welcome: "Your session has expired. Please sign in again." |
| — (no connection) | a save, Delete account | The connection toast; the session is kept. |

## Verdict

- **Run on: 2026-12-29** · build: `social_pin` `main` @ `1919857` (has `62d659e`, the "Strangers can see my Core Ring" switch; only `devtools_options.yaml` untracked), Android emulator `emulator-5554`, flavor `development` · result: ✅ **passing**: AC-42 matches S7's new words (D-62); the `unmet` line to FD-04 cleared.
  - `patrol_test/fake/account_test.dart` with `ONLY=AC-42`: ✅ 1 of 1 (7 m 28 s with the build; the other 28 skipped).
  - On screen: the development app (`flutter run --flavor development --dart-define-from-file=config/development.json`), signed in as the QA account on the dev API, Me › Privacy: under **PEOPLE**, "Let people find me by Pin name" with the text above, then "Strangers can see my Core Ring" with "Signed-in people you're not connected with can open your Core Ring from search. Turned off, they see only your name and photo.", both on by default, then Blocked people.
  - The Patrol case checks the find-me row only; the Core Ring row was checked on screen, not by a case.
  - Not re-checked against `1b49032`, as first asked: that build has no Core Ring switch (it came in `62d659e`), so the run moved to main on Omar Fostok's word.
- **Run on: 2026-12-27 (second run)** · build: `social_pin` `main` @ `1b49032` (the new Patrol cases on top of `036ce8e`; the uncommitted Photo library work still in the tree, it doesn't touch Account), Android emulator `emulator-5554`, flavor `development`, `ONLY=AC-42+AC-45+AC-46+AC-47+AC-48` · result: ❌ **failing on one story part**: all 5 cases pass, but AC-42's text differs from S7 (in `unmet`).
  - `patrol_test/fake/account_test.dart`: AC-42, AC-47, AC-48 ✅, 3 of 3 (3 m 42 s; the other 26 skipped by `ONLY`).
  - `patrol_test/real/account_test.dart` (dev API, `--dart-define-from-file=config/development.json`): AC-45, AC-46 ✅, 2 of 2 (2 m 34 s). A first try without that file stopped before the app at "No host specified in URI /auth/login", a fault of the run's command, not the app; re-run at once with it.
  - **AC-42:** the case checks that the switch shows the app's own copy, so it passes; checked against S7's words, the text never says *only* name and photo nor *never anything I share in my Rings*. FD-04 records the same as a deviation. Either the PM changes S7 to the shipped text, or `/frontend` changes the text; a re-run clears the `unmet` line.
  - Every row of AC-41 to AC-48 now run; `pending` cleared. No bug filed: nothing broke, a story part is worded otherwise.
- **Run on: 2026-12-27** · build: `social_pin` `main` @ `036ce8e` (with uncommitted Photo library work in the tree; it doesn't touch Account), Android emulator `emulator-5554`, flavor `development` · result: ✅ **no row failed**, **4 of 8 new rows run**, so the note is **Partial** until the other four run.
  - `patrol_test/fake/f_discover_search_test.dart`: 11 of 11 (2 m 35 s); DS-11 is AC-41, AC-43, AC-44. The other ten are F-19's Discover rows and are not recorded here.
  - `test/core/auth/token_refresh_test.dart` (`flutter test`): 21 of 21, including the three 404 `E_USER_01` cases of `036ce8e`. A unit test, not a screen: it backs AC-47 and AC-48 but does not run them.
  - **Not run:** AC-42 (the PEOPLE heading and the text), AC-45 and AC-46 (two accounts on the dev API), AC-47 and AC-48 on a screen. Each needs a Patrol case in the app; they are in `pending`.
  - **For the PM, from reading the build's `en.json`, not a run:** the text under the switch reads "People who aren't connected with you see your name and photo in Discover, and can send a request. Off: only people in your Rings find you." S7 asks for "a Connect button" and "never anything I share in my Rings"; FD-04 records the second as a deviation. AC-42 decides it when it runs.
- **Re-run on: 2026-11-09** · build: `social_pin` `rings/F-11/honest-rings` @ `0aaca9e` (the fixes, run before they were committed and committed as `0aaca9e`), Android emulator `emulator-5554` (Medium_Phone), flavor `development`, Patrol 4.11 · result: ✅ **passing**, **36 of 36**.
  - `patrol_test/fake/account_test.dart` (fake backend): 26 of 26, run together with F-02's `fake/d_session_test.dart` (8 of 8): 34 ✅ (8 m 0 s).
  - `patrol_test/real/account_test.dart` (dev API): 10 of 10, run together with F-02's `real/d_session_test.dart` and `real/c_registration_test.dart` (4 + 3): 17 ✅ (7 m 27 s). Those F-02 suites were re-run because the test's restart changed (AC-14); they belong to [[QF-05 Auth & Sign-up QA Frontend]] and are not recorded there by this run.
  - Every row run, nothing skipped. Several R rows share one test (one throwaway account), so 48 rows run in 36 tests. Nothing in `pending` or `unmet`.
- **First run: 2026-11-09** · `social_pin` @ `b646053` (with uncommitted Ring Members work in the tree, since committed; it doesn't touch Account), same emulator · ❌ **31 of 36**: fake backend 22 of 26 (7 m 59 s), dev API 9 of 10 (4 m 33 s). The five, and how each ended:
  - AC-14 (and DA-06 through it): opened cold after a delete elsewhere, landed on Home. **A test fault, not the app:** the test's restart kept the shared `appRouter` stack, so the app reopened Home without the splash or `GET /users/me`. `startApp(restart: true)` now empties the stack; the cold start lands on Welcome with "Your account has been deleted." (2.5 s) → [[B-23 A deleted account opened cold lands on Home, not Welcome|B-23]], closed `cannot-reproduce`.
  - AC-33: a 200 with `status: SUSPENDED` kept the session → [[B-24 A suspended account stays signed in when the account read says SUSPENDED|B-24]], fixed: a fresh account read saying `SUSPENDED` or `DELETED` ends the session, as startup does.
  - AC-27: the field wasn't focused after a 409 → [[B-25 The change sheet doesn't focus the field after a taken error|B-25]], fixed.
  - DA-02b: the delete sheet didn't name what goes → [[B-26 The delete sheet doesn't say every Ring, projection and session goes|B-26]], fixed: it names the Rings and what they show (en, ar).
  - AC-40: a semantics error when the phone sheet opened → [[B-27 Opening the phone sheet throws an invisible semantics node error|B-27]], fixed: the country-code button is one semantics node; the tests' tolerance for the error is removed.
- **F19 is now run**, on the fake backend: AC-15, AC-32 and AC-33 ✅ (the not-active message, no refresh, no loop, and on a `SUSPENDED` account read). A real suspension on the dev API still can't be made ([[S-117 Operator Panel Story|Operator Panel · S3]]); the old `pending` entries on S-87 and S-117 are cleared.
- **Logs:** the first run's logcat shows `Authorization: Bearer …` and a cURL line per request from the debug network logger. Every logger is behind `kDebugMode`, so a release build prints none; a release-build check was not run. No code or token was rendered (AC-23 ✅).
- **Differs from [[FD-04 Account Frontend Delivery|FD-04]]** (flagged): the profile card opens the profile editor (AC-21 ✅; FD-04 says it opens nothing); the not-active message shows on a 401 `E_AUTH_03` mid-session (AC-15 ✅; FD-04's *Not done yet* still says "Your session has expired"); a fresh account read saying `SUSPENDED` or `DELETED` now ends the session (`0aaca9e`, not in FD-04's Calls or Log yet). The earlier flag's AC-14 point was a test fault: a 404 does end the session at startup, as FD-04 says.
- Earlier runs: 2026-10-26 on `main` @ `47ce960` (11 Maestro flows, F1, F2, F6–F13, F17, F18 ✅) and 2026-11-05 on `f462a28` (by hand, F3, F4, F5, F14, F15, F16, F20 ✅). The Patrol rows above replace both.

## Log

- 2026-11-05 · flagged [[B-02 Deleted account answers 401, not the documented 404 E_USER_01]]: F15 ran by hand on two phones on social_pin f462a28 against the dev API: phone A lands on Welcome with 'Your account has been deleted.' Your QF-04 pending item is settled; /pm clears it
- 2026-11-05 · flagged [[B-01 An unverified changed email still signs in]]: the row F10 asked for is QF-04's F6 and its 'something unverified' state, passing on 2026-10-26 and again 2026-11-05: your QF-04 pending item is settled; /pm clears it
- 2026-11-09 · rewritten from the client's Patrol case list (AC-01 to AC-40, DA-01 to DA-08); run on social_pin b646053, emulator-5554: 36 tests, 31 pass, 5 fail; B-23 to B-27 filed against FD-04; flagged [[FD-04 Account Frontend Delivery]]
- 2026-11-09 · re-run on social_pin 0aaca9e, emulator-5554: 36 of 36, passing; B-23 closed cannot-reproduce (a test fault), B-24 to B-27 closed fixed; `pending` empty; flagged [[FD-04 Account Frontend Delivery]] again (the AC-14 point withdrawn, the fixes to record)
- 2026-12-27 · AC-41 to AC-48 added (S7 find-me switch; S4 a 404 E_USER_01 on any route) and run on social_pin main 036ce8e, emulator-5554: DS-11 ✅ (AC-41, AC-43, AC-44), token_refresh_test 21 of 21 (unit, backs AC-47 and AC-48); AC-42, AC-45 to AC-48 not run, no test case yet, in `pending` for /frontend; no row failed, no bug filed; stays passing, Partial · `/qa`
- 2026-12-27 · AC-42, AC-45 to AC-48 run on social_pin main 1b49032 (the new Patrol cases), emulator-5554: 5 of 5 cases pass (fake 3, dev API 2); `pending` cleared; AC-42's text under the find-me switch lacks S7's 'only' and 'never anything I share in my Rings', so one `unmet` line to FD-04 and the note set failing; flagged [[FD-04 Account Frontend Delivery]] · `/qa`
- 2026-12-27 · flagged [[FD-04 Account Frontend Delivery]]: AC-42 on social_pin 1b49032: the text under the find-me switch ('People who aren't connected with you see your name and photo in Discover, and can send a request. Off: only people in your Rings find you.') lacks S7's 'only' name and photo and 'never anything I share in my Rings'; QF-04 has it in unmet. Change the text, or the PM changes S7; then /qa re-runs AC-42 (/frontend)
- 2026-12-29 · AC-42's expected brought to S7's new words (D-62) and re-checked on social_pin main 1919857, emulator-5554: the Patrol case passes, and on screen the 'Strangers can see my Core Ring' row sits right under the find-me switch with its text; the `unmet` line to FD-04 cleared, the note set passing, nothing pending; the S-01 flag of 2026-12-29 cleared. Run on 1919857, not 1b49032, which has no Core Ring switch · `/qa`
- 2026-12-29 · flagged [[FD-04 Account Frontend Delivery]]: AC-42 passes on social_pin main 1919857 against S7's new words (D-62): the find-me text and the 'Strangers can see my Core Ring' row under it; QF-04's unmet line cleared. Your AC-42 flag of 2026-12-27 and the copy deviation can be closed. For /frontend
