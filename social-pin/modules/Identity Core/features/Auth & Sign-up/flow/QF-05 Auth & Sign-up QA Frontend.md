---
id: QF-05
type: qa-frontend
module: identity
feature: auth
status: passing
scope: feature
screens: [s01, s02, s06, s08, s68, s75]
owner: "Omar Fostok"
depends: ["FD-05 Auth & Sign-up Frontend Delivery"]
affects: []
related: ["S-02 Auth & Sign-up Story", "BI-02 Auth & Sign-up Backend Integration", "QB-05 Auth & Sign-up QA Backend", "D-30 The fifth wrong code try locks the code", "D-06 Yearly rename, old name freed, case-insensitive", "S-87 Error Contract Story", "S-78 Code Delivery Story", "B-03 Two refreshes at once both succeed and fork the session", "B-04 Sign-up accepts an email and a phone together", "B-05 Expired onboarding token answers 401, not the documented 400", "B-18 Sign-in Verify overflows when the not-active message shows", "B-19 Claim your Pin shows the prefix @ instead of !", "B-20 In Arabic the code boxes fill right to left", "B-21 A failed resend restarts the countdown", "B-22 The code's expiry counts with the phone clock", "POST /auth/sign-up", "POST /auth/login", "POST /auth/verify-code", "POST /auth/login/verify", "POST /auth/request-code", "POST /auth/complete-registration", "POST /auth/refresh", "POST /auth/logout", "POST /auth/logout-everywhere", "GET /profiles/pin-name/:pinName/availability", "GET /rings", "GET /users/me", E_AUTH_01, E_AUTH_03, E_AUTH_04, E_AUTH_05, E_AUTH_06, E_AUTH_08, E_PROFILE_02, E_USER_01, "B-37 Sign out on Me sits under the tab bar", "S-08 Onboarding Imports Story", "S-18 Rings Story", "POST /files", "PATCH /profiles/:id"]
pending: []
unmet: []
created: 2026-11-08
updated: 2026-12-29
tags: [qa-frontend, qa-frontend/passing, module/identity, layer/qa]
---

# 🧪 Auth & Sign-up · QA Frontend

**Feature:** [[F-02 Auth & Sign-up]] · **Verifies:** [[FD-05 Auth & Sign-up Frontend Delivery]] against [[S-02 Auth & Sign-up Story]] · **Verdict:** ✅ Passing · 2026-12-29 · `social_pin` `main` @ `ddfa2b2` · all 106 rows pass (AU-01 to AU-106); [[B-37 Sign out on Me sits under the tab bar|B-37]] closed; the three S7/S8 parts unmet on `1919857` now fulfilled. Before: 2026-12-29 · `1919857` · failing

Expected behaviour of the screens, as artefacts: journeys, states and copy to check a build against, **not test code**. `status: passing` or `failing` after a run; the verdict tells the PM whether the story can be fulfilled (passing with nothing pending or unmet). A failing row is one of two things: a story part the delivery does not fulfil (not built, or built other than the story says) goes in `unmet` and turns the story's badge ✕; a bug (built as asked, but it breaks) is filed against the Frontend Delivery and goes in `pending`, and leaves the story alone.

## Scope

- **Screens:** s01 Welcome, s02 Verify (sign-up and sign-in), Name, s06 Pin name, the Pin moment, Photo to City, s68 Me · Sign out, s75 My devices · Sign out everywhere. Since `social_pin` `63f37ff` ([[S-02 Auth & Sign-up Story|S7 and S8]]) the sign-up asks one thing per step; How to fill your profile, Interests, First Ring and You're all set belong to F-05, F-37 and F-11 and are only walked through.
- **AU-86 to AU-106** (2026-12-29) cover S7 and S8, in section F.
- **How the S7 and S8 rows run:** no Patrol case covers them yet, so each is checked two other ways:
  - **W**: the app's own widget and unit tests (`flutter test`: `test/features/auth/`, `test/app/launch_startup_test.dart`, `test/features/profile/profile_basics_sender_test.dart`), named in the row;
  - **H**: by hand on the emulator, the `development` app (`flutter run --flavor development`) on the development API, a fresh sign-up by email and one by phone, screen by screen.
- **85 rows, AU-01 to AU-85**, from the client's case list `social_pin/docs/testing/patrol/F-02 Auth test cases.md` (2026-11-08, extended 2026-11-23), which replaces the Maestro checklist PL-01 to PL-22. Rows AU-49 to AU-62 were added after a second check (2026-11-08), and AU-63 to AU-85 (2026-11-23, all faked) cover the S-02 criteria and edge cases the first 62 left out. They sit in their sections, so the numbers aren't in order.
- **How a row runs** (Patrol, Android emulator or phone, `development` flavor):
  - **R**: against the development API; the code comes from `devCode`, which the app pre-fills;
  - **F**: against a fake backend the test controls (every answer, error and timing chosen), for the edge cases the server can't produce on demand.
- **The lock** follows [[D-30 The fifth wrong code try locks the code]] (backend `ce2a2e8`): the fifth wrong guess itself answers 429 `E_AUTH_06`.
- **Not here:** the server's rules (codes hashed, rotation, timestamps, the unknown-address challenge), checked by [[QB-05 Auth & Sign-up QA Backend]]; real email and SMS delivery, which doesn't exist yet ([[S-78 Code Delivery Story|Code Delivery]]).

## Journeys

### A · Welcome (s01) · S1

| # | Story | Steps | Expected | Run | Checked |
|---|---|---|---|---|---|
| AU-01 | S1 | Open signed out | One field, Email / Phone switch, *Send me a code*; no "Sign in" link, no password; LinkedIn *Coming soon* | R | ✅ |
| AU-02 | S1 | Phone, +971, `50 123 4567` → Send | `phone: "+971501234567"`, no `email` | F | ✅ |
| AU-03 | S1 | Email, switch to Phone, phone → Send | Exactly one of `email` / `phone` ([[B-04 Sign-up accepts an email and a phone together|B-04]]) | F | ✅ |
| AU-04 | S1 | `sam@`, then a 3-digit phone | Can't send; no request | F | ✅ |
| AU-05 | S1 | New email → Send | `sign-up` 201; Verify with the step bar, the email, when the code expires, boxes pre-filled | R | ✅ |
| AU-06 | S1, S5 | `qaEmail` → Send | 409 `E_AUTH_01` → `login` with the same address, no tap; sign-in Verify, no step bar, back arrow | R | ✅ |
| AU-07 | S1, S5 | `qaPhone` → Send | As AU-06; "Check your messages", number spaced out | R | ✅ |
| AU-08 | S1 | Unfinished sign-up's address → Send | A new code, no error; sign-up Verify | R | ✅ |
| AU-09 | — | Airplane mode → Send | Connection toast; address kept; works once online | R + F | ✅ |
| AU-10 | — | `sign-up` 500 | Generic toast; stays on Welcome | F | ✅ |
| AU-11 | States | Double tap; answer after 2 s | Button disabled and sending while waiting; one request, one Verify | F | ✅ |
| AU-52 | S1, S5 | ` Sam@Example.com ` → Send; later sign in `sam@example.com` | Trimmed alike on `sign-up`, `login`, `login/verify`; same account | F | ✅ |
| AU-61 | — | Tap LinkedIn | *Coming soon*; nothing else | R | ✅ |
| AU-63 | S1 | `sign-up` 429 | "Too many attempts. Wait a moment and try again."; still on Welcome, the address kept; Send works again later | F | ✅ |
| AU-64 | S1, S5 | `sign-up` 409 `E_AUTH_01`, then `login` 429 | The same message; still on Welcome; `login` asked once | F | ✅ |
| AU-65 | S1 | Type a phone, switch to Email, type an email → Send | Only `email` is sent, never the phone typed before | F | ✅ |

### B · Verify (s02) · S2, S5

| # | Story | Steps | Expected | Run | Checked |
|---|---|---|---|---|---|
| AU-12 | S2 | AU-05 → Verify and continue | `verify-code` `SIGN_UP` → How to fill your profile, "Step 1 of 9" (Start from before `63f37ff`); no password step | R | ✅ |
| AU-13 | S2 | Type, paste `123456`, delete | Auto-advance; paste fills six; delete moves back; numeric keyboard | F | ✅ |
| AU-14 | S2 | Challenge without `devCode` | Boxes empty; typing by hand works | F | ✅ |
| AU-15 | S2 | Wrong code → Verify | Boxes shake and empty; "That code is wrong or has expired." | R + F | ✅ |
| AU-16 | S2 | 4 wrong (400), a 5th wrong, then the right code | 5th → 429 `E_AUTH_06` (D-30): "Too many tries. Ask for a new code."; boxes disabled; the right code refused; only resend; sign-up and sign-in | R + F | ✅ |
| AU-17 | S2 | Open Verify | Resend disabled, countdown from 60, enabled at 0 | F | ✅ |
| AU-18 | S2, S5 | After AU-16 → resend | `request-code` `SIGN_UP` / `LOGIN`; "We've sent you a new code."; boxes enabled, pre-filled with the new code, which works; the old one doesn't | R + F | ✅ |
| AU-19 | S2 | `expiresAt` = now + 5 s, wait | "This code has expired. Ask for a new one."; boxes disabled; resend fixes it | F | ✅ |
| AU-20 | — | "Use a different email" | Welcome with the address kept | R | ✅ |
| AU-21 | S5 | AU-06 → Verify and continue | `login/verify` → Home; Back can't reach Welcome; real name shows | R | ✅ |
| AU-22 | S5 | Sign in with a phone typed with spaces | `login/verify` identifier byte-identical to `login`'s | F | ✅ |
| AU-23 | S5 | `login/verify` 403 `E_AUTH_03` | Not-active copy + *Start sign-up again* → can't-sign-in copy | F | ✅ (failed 2026-11-08 → [[B-18 Sign-in Verify overflows when the not-active message shows|B-18]], fixed) |
| AU-24 | — | Airplane mode → Verify | Connection toast; code kept; works once online | F | ✅ |
| AU-25 | S2 | Any flavor | Pre-filled while `DevCode.untilCodeDelivery` is `true` (FD-05 deviation) | F | ✅ |
| AU-49 | S5 | Sign-in, `login/verify` 400 `E_AUTH_05` | Boxes empty, the wrong-code copy; **no** *Sign up* | F | ✅ |
| AU-54 | — | Sign-in Verify → back arrow | Welcome with the address kept | R | ✅ |
| AU-55 | S2 | `request-code` 500 or offline | Error toast; countdown doesn't restart; the sent code still works | F | ✅ (failed 2026-11-08 → [[B-21 A failed resend restarts the countdown|B-21]], fixed) |
| AU-60 | S2 | Phone clock 10 min behind | Expiry follows the server's `expiresAt` (offset from `Date`), not the phone's clock | F | ✅ (failed 2026-11-08 → [[B-22 The code's expiry counts with the phone clock|B-22]], fixed) |
| AU-66 | S2 | Sign-in Verify in the not-active state; open the keyboard | *Verify*, *Send a new code* and *Start sign-up again* all on screen above the keyboard; no overflow (S2 layout, B-18) | F | ✅ |
| AU-67 | S2 | Type `12a-3 4`; paste `9876543210` | The boxes hold `1234`, then `987654`; only `987654` is sent | F | ✅ |
| AU-68 | S2 | Type `123` → Verify | "Enter all six digits."; nothing is sent | F | ✅ |
| AU-69 | S2 | `verify-code` answers after 2 s; tap Verify twice | One `verify-code` request; one Start from | F | ✅ |
| AU-70 | S5 | Sign-in Verify → wait 60 s → Resend | `request-code` `LOGIN`, the same destination; the new code fills the boxes; the first is refused; the new one opens Home | F | ✅ |
| AU-71 | S5 | `login/verify` 429 `E_AUTH_06` | "Too many tries…"; boxes disabled; only *Send a new code* (D-30) | F | ✅ |
| AU-72 | S5 | The sign-in challenge has no `devCode` | Boxes empty; the typed code opens Home | F | ✅ |
| AU-73 | S5 | The sign-in challenge's `expiresAt` = now + 5 s | "This code has expired…"; boxes disabled; Resend offered | F | ✅ |
| AU-74 | S2 | Sign-up `expiresAt` = now + 6 s; the app in the background 9 s, then back | "This code has expired…" on return; boxes disabled | F | ✅ |

### C · Claim your Pin and registration (s06 → s08) · S3, S4

| # | Story | Steps | Expected | Run | Checked |
|---|---|---|---|---|---|
| AU-26 | S3 | `ab`, 31 chars, `sam-k`, `sam.k_1` | First three refused on the phone; `sam.k_1` accepted; `!` prefix never sent; "You can change it once a year." shown | F | ✅ (failed 2026-11-08 on the `@` prefix → [[B-19 Claim your Pin shows the prefix @ instead of !|B-19]], fixed) |
| AU-27 | S3 | Type `samk` quickly | One availability call, 300 ms after the last key | F + W | ✅ on `ddfa2b2` (the case now types with no frame between names; it failed once in the full run, `samk` asked as well, and passed on the re-run; W "checks a valid name once typing pauses", "the field waits 300 ms of quiet"). The case is still sensitive to a slow emulator (software rendering that day). Failed 1919857 for the case's pace |
| AU-28 | S3 | A taken name in other capitals | "Taken"; never who holds it ([[D-06 Yearly rename, old name freed, case-insensitive|D-06]]) | R + F | ✅ |
| AU-29 | S3 | Full name "Sam Khoury" on Name → Pin name | Chips from that name only; tap fills; no request | F | ✅ (on `ddfa2b2` the case waits for the chips) |
| AU-30 | S3, S4 | Name → Pin name → Create my Pin | `complete-registration { onboardingToken, pinName, fullName }` 201 → the Pin moment → Photo … First Ring → You're all set (Interests → s08 before `63f37ff`); no password anywhere | R | ✅ |
| AU-31 | S4 | After the Pin is created, Back | Can't reach any step before registration | R | ✅ |
| AU-32 | S4 | After AU-30 | `GET /rings` has the default Ring | R | ✅ |
| AU-33 | S3 | Bare 409, then `sign-up` 201 | The *just taken* state on s06, focus on the handle | F | ✅ |
| AU-34 | S3 | Bare 409, then `sign-up` 409 | Sign-in code; sign-in Verify, "already set up" | F | ✅ |
| AU-35 | S3 | `complete-registration` 400 (token expired) | "Your verification expired. We've sent you a new code."; Verify with a new code; Claim pin input kept ([[B-05 Expired onboarding token answers 401, not the documented 400|B-05]]) | F | ✅ |
| AU-36 | — | Create my Pin offline | Connection toast; the sparks scatter and the form comes back; Create my Pin again | F | ✅ on `ddfa2b2` (the case now waits for the form after the sparks scatter; failed on `1919857` for looking too early) |
| AU-50 | S3 | 121 characters on Name | Stops at 120; `fullName` ≤ 120 | F | ✅ |
| AU-51 | S4 | AU-30 with animations on | Replaced by the Pin moment (S8, AU-98): "new ring forming" is gone since `63f37ff` | F | ✅ on `ddfa2b2`: the case (with AU-48) walks the Pin moment, Photo to City and Interests |
| AU-56 | S3 | Availability 500 or offline | Never "free"; can't-check state; Continue waits | F | ✅ |
| AU-57 | S4 | Kill the app at Claim pin, reopen | Welcome; the same address continues as an unfinished sign-up | R | ✅ |
| AU-75 | S3 | Name: Continue empty, then with spaces only | "Enter your full name"; Pin name doesn't open until a real name is typed | F | ✅ |
| AU-76 | S3 | Half the suggested names are taken | Every chip shown was answered free; none of the taken ones shows | F | ✅ |
| AU-77 | S3 | The name reads Taken → Continue | No `complete-registration`; still on Claim pin | F | ✅ |
| AU-78 | S3 | `complete-registration` 409 `E_PROFILE_02` | The *just taken* state; focus on the handle; no extra `sign-up` probe | F | ✅ |
| AU-79 | S3, S4 | Full name `  Sam Khoury  `, Pin `Sam.K` → Create my Pin → the steps after it → the app | `onboardingToken` from Verify, `pinName` without `!`, `fullName` trimmed; afterwards no `/auth/*` call, `GET /rings` read, every call with the new access token | F | ✅ on `ddfa2b2`: the case walks Photo to City before Interests (failed on `1919857`, written for the old flow) |

### D · Staying signed in, signing out (s68, s75) · S6

| # | Story | Steps | Expected | Run | Checked |
|---|---|---|---|---|---|
| AU-37 | S6 | Sign in, restart | Home, no code | R | ✅ |
| AU-38 | S6 | A call answers 401 | One `refresh`; the call retried once; nothing shows | F | ✅ |
| AU-39 | S6 | Two calls answer 401 together | One refresh; both retried once ([[B-03 Two refreshes at once both succeed and fork the session|B-03]]) | F | ✅ |
| AU-40 | S6 | `refresh` 401 `E_AUTH_04` | Welcome, "Please sign in again" | F | ✅ |
| AU-41 | S6 | Any call 401 `E_AUTH_03` | Signed out at once (copy per FD-05 until S-87) | F | ✅ |
| AU-42 | S6 | Me → Sign out → confirm | Confirmation mentions a code; `logout` with the refresh token; Welcome; restart stays there | R | ✅ on `ddfa2b2`; by hand Sign out sits whole above the tab bar and its sheet reads "To sign in again, we'll send a code to your email or phone." (failed on `1919857` → [[B-37 Sign out on Me sits under the tab bar\|B-37]], fixed) |
| AU-43 | S6 | Sign out offline | Still signed out here | F | ✅ on `ddfa2b2` (failed on `1919857` → [[B-37 Sign out on Me sits under the tab bar\|B-37]], fixed) |
| AU-44 | S6 | My devices → Sign out of all devices | `logout-everywhere`; Welcome, "Signed out everywhere"; a second session refused on its next refresh | R | ✅ |
| AU-45 | S6 | Sign out everywhere offline | Error toast; still signed in | F | ✅ |
| AU-46 | S6 | Me; My devices → Security | No "Change password" on either | R | ✅ on `ddfa2b2` (failed on `1919857` → [[B-37 Sign out on Me sits under the tab bar\|B-37]], fixed) |
| AU-58 | S6 | Session revoked elsewhere, open the app | Welcome, "Please sign in again"; never a broken Home | R | ✅ |
| AU-59 | S6 | `GET /users/me` 404 `E_USER_01` | Signed out (FD-05) | F | ✅ |
| AU-80 | S6 | A call answers 401, then `refresh` 401 `E_AUTH_03` | Signed out, on Welcome | F | ✅ |
| AU-81 | S6 | A call answers 401, `refresh` gets no answer | Still signed in (no connection is not a rejection); after a restart online, Home | F | ✅ |
| AU-82 | S6 | Two expiries, each found after a restart | The second `refresh` sends the refresh token the first returned: the rotation is stored | F | ✅ |
| AU-83 | S6 | Me → Sign out | `logout` carries `Bearer <refresh token>`; a restart stays signed out | F | ✅ on `ddfa2b2` (failed on `1919857` → [[B-37 Sign out on Me sits under the tab bar\|B-37]], fixed) |
| AU-84 | S6 | `logout` answers 500 | Still signed out here; a restart stays signed out | F | ✅ on `ddfa2b2` (failed on `1919857` → [[B-37 Sign out on Me sits under the tab bar\|B-37]], fixed) |
| AU-85 | S6 | My devices → Sign out of all devices | `logout-everywhere` carries `Bearer <access token>`; Welcome; a restart stays signed out | F | ✅ |

### E · Across the flow

| # | Story | Steps | Expected | Run | Checked |
|---|---|---|---|---|---|
| AU-47 | — | Arabic → AU-05, AU-06, a wrong code, Sign out | Arabic, right-to-left on s01, s02, s06, the errors and the sign-out sheets; boxes and digits left-to-right | R | ✅ on `ddfa2b2` (failed on `1919857` → [[B-37 Sign out on Me sits under the tab bar\|B-37]], fixed; failed 2026-11-08 on the code boxes → [[B-20 In Arabic the code boxes fill right to left\|B-20]], fixed) |
| AU-48 | — | Animations off → AU-30 | Same states; no ring animation; the Pin moment shows its final state at once (AU-105) | F | ✅ on `ddfa2b2`: the case (with AU-51) walks the new flow (failed on `1919857`, written for the old one) |
| AU-53 | S4 | System Back on each screen | Welcome leaves; sign-in Verify → Welcome; sign-up goes back up to Claim pin, never past registration | R | ✅ |
| AU-62 | — | TalkBack on s01, s02, s06 | Field, switch, Send, six boxes ("digit 1 of 6"…), Resend, Verify all labelled | F | ✅ |

### F · One question per step and the Pin moment · S7, S8

Checked on `social_pin` `main` @ `1919857` (2026-12-29); AU-93, AU-94 and AU-96 walked again by hand and every W test re-run on `ddfa2b2` the same day. **W** names the app's test; **H** is the walk by hand (a sign-up by email as `qa.s7.1229a@…`, `!qa.seven`, and one by phone, `+1 202 555 0129`, `!qa.phone1229`; on `ddfa2b2` `qa.s7.1229b@…`, `!qa.resume1229`).

| # | Story | Steps | Expected | Run | Checked |
|---|---|---|---|---|---|
| AU-86 | S7 | Sign up by email and by phone, Verify → the end | How to fill your profile (1) → Name (2) → Pin name (3) → the Pin moment (no counter) → Photo (4) → Job title (5) → Company (6) → City (7) → Interests (8) → First Ring (9) → You're all set; "Step {n} of 9" on each counted step | H + W | ✅ by hand, both walks, every counter as listed; W `sign_up_flow_test` "the steps are counted 1 to 9, the Pin a ninth each" |
| AU-87 | S7 | Read each step | Name: "What's your name?" · "This is the name people will see." · FULL NAME · Continue; Pin name: "Choose your Pin name" · "People type or scan it to find you. You can change it once a year." · "Also free:" · Create my Pin; Photo: "Add a profile photo" · "So people can recognise you at events. You can skip this." · Add a photo · Skip; Job title, Company, City with S7's words, Continue and Skip | H + W | ✅ word for word on screen; W `sign_up_steps_render_test` "each step lays out" (English and Arabic) |
| AU-88 | S7 | Name: empty, spaces, `  Sam  ` | Required; Continue goes on only with a real name, trimmed; the counter reads 0/120 | W + H | ✅ W "requires a name", "with one, on to the Pin name, trimmed"; AU-75 and AU-50 in Patrol |
| AU-89 | S7 | Verify → Name → Pin name, watching the calls | Nothing is written before Create my Pin; Create my Pin sends `complete-registration { onboardingToken, pinName, fullName }` and nothing about the profile | W | ✅ W "Continue registers with everything collected so far", "registering sends no profile details: they come after"; `sign_up_resume_test` "nothing before the account exists" |
| AU-90 | S7 | Photo, Job title, Company, City: Skip each; type in one | Each can be skipped; Continue once something is typed or picked; Skip drops what was there | H + W | ✅ by hand (Skip on Photo, Job title, Company, City); W "Photo skipped: nothing kept, on to Job title", "Continue is offered once something is typed", "Skip drops what was there, imported or typed" |
| AU-91 | S7 | An import that found a name, then the steps | The imported value is already in its field, to check | W | ✅ W "an imported name is already in the field", "a finished import goes on to it"; the imports themselves say *Coming soon* (F-05) |
| AU-92 | S7 | Answer Photo to City; the PATCH fails | After registration: `POST /files` for the photo, then one `PATCH /profiles/:id`; an empty field not sent; a failure keeps them on the phone and sends them again; the account stays | W | ✅ W "leaving City sends them all, kept on the phone first", "Job title and Company send nothing yet"; `profile_basics_sender_test` "uploads the photo, then one PATCH with what was typed", "nothing typed and no photo: nothing is kept or sent", "a failed PATCH keeps them; the next session start sends them" |
| AU-93 | S7 | Type a job title on step 5, close the app, open it | Sign-up opens again at Job title, "QA engineer" still in the field | H + W | ✅ by hand, on `1919857` and again on `ddfa2b2`; W `sign_up_resume_test` "resumes once at the step left, with what was typed", `launch_startup_test` "signed in, sign-up closed partway: sign-up, at that step" |
| AU-94 | S7 | After AU-93, close the app again, open it; read Me | Home; what was typed is sent | H + W | ✅ on `ddfa2b2`: Home, and Me reads "QA engineer" under `!qa.resume1229`; W "closed again after resuming, opens Home and sends what was typed", "closed again on City: sent, it was never left", "closed again past City: not sent twice, leaving City did", "closed again with nothing typed: nothing is sent". Unmet on `1919857` (the job title was never sent) |
| AU-95 | S7 | Finish sign-up | Ends on **You're all set**; no View As step | H + W | ✅ by hand: First Ring → Later → "You're all set" · "People who scan your Pin see your Core card. You can make Rings any time." · Go to the app; W "You're all set has no header and nothing to step back to" |
| AU-96 | S7, S8 | Watch the top of each step | The Pin sits at the top of every step **after it is created**, its ring filling a segment per step, answered or skipped; each answer goes into it | H + W | ✅ on `ddfa2b2`: by hand no Pin on Name or Pin name; from Photo (step 4) the Pin at the top, its ring at four ninths, the initials QR from Job title; W "Name and Pin name are counted, but draw no Pin…", "from Photo, the Pin sits at the top with the initials", "an answer flies into it on the way to the next step". Unmet on `1919857` (the Pin showed from Name) |
| AU-97 | S7 | Both walks | No birth date and no second contact asked (no phone after an email sign-up, no email after a phone one) | H | ✅ |
| AU-98 | S8 | Create my Pin | The moment plays while `complete-registration` runs, about 4 s: the tags (name, `!pinname`, the address) drift in → sparks → the core lights with the initials → three rings → `!pinname` types out; no header, no Back | H + W | ✅ by hand (tags at 1 s, the settled screen by 6 s); W `pin_moment_test` "the tags gather, then the server answers: it lights up", "Create my Pin plays it, full screen, Back held" |
| AU-99 | S8 | Sign up by email; by phone | The contact tag is the address signed up with: the email, or the phone | H + W | ✅ by hand: `qa.s7.1229a@socialpin.test`, then `+12025550129`; W "the contact tag is the address signed up with" |
| AU-100 | S8 | Let it settle; Continue | "Your Pin has been created" · "!{pinname} is yours. It's the centre of your account: everything you add is saved to it, and you choose who sees what." · Continue → Photo; nothing before can be gone back to | H + W | ✅ by hand (`!qa.seven`); W "registered: lit, and Continue goes on to Photo", "once registered there is no going back" |
| AU-101 | S8 | `complete-registration` 409 `E_PROFILE_02` | The sparks scatter; Pin name: "That Pin name was just taken", focus on the field, **"Also free:" refreshed** | W | ✅ on `ddfa2b2`: W "name taken meanwhile: the sparks scatter, then the form…", "name taken meanwhile: "Also free:" is asked again…", "the other failures leave the chips as they were". Unmet on `1919857` (the chips were not asked again) |
| AU-102 | S8 | `complete-registration` 400 `E_AUTH_05` | The sparks scatter; a new code; Verify; what was typed kept | W | ✅ W "an expired sign-up leaves the moment for Verify", "an expired token is caught before calling the API"; AU-35 in Patrol |
| AU-103 | S8 | `complete-registration` 409 `E_AUTH_08` | A sign-in code; sign-in Verify, "already set up" | W | ✅ W "an account already set up gets a sign-in code", "sign-up already finished: a sign-in code instead"; AU-34 in Patrol |
| AU-104 | S8 | The server answers late | The sparks keep circling; the moment never lights before the account exists | W | ✅ W `pin_moment_test` "a slow server: it keeps circling, and never lights up first" |
| AU-105 | S8 | Reduce Motion on → Create my Pin | The final state at once, same words, Continue | W | ✅ W `pin_moment_test` "Reduce Motion: the final state at once" |
| AU-106 | S8 | A small phone | The words and Continue fit; nothing overflows | W | ✅ W `pin_moment_test` "a small phone still fits the words and Continue" |

## Screen states

| Screen | State | Expected rendering |
|---|---|---|
| [[Screen Index#s01\|s01]] | idle | One field with Email / Phone, *Send me a code*, LinkedIn *Coming soon* |
| [[Screen Index#s01\|s01]] | sending | Button disabled, sending indicator |
| [[Screen Index#s01\|s01]] | offline / error | Toast; the address kept |
| [[Screen Index#s02\|s02]] | waiting (sign-up) | Step bar, the address, "It expires in 10 minutes.", six boxes (pre-filled from `devCode`), resend countdown |
| [[Screen Index#s02\|s02]] | waiting (sign-in) | No step bar, back arrow, otherwise the same |
| [[Screen Index#s02\|s02]] | wrong code | Boxes shake and empty, wrong-code copy |
| [[Screen Index#s02\|s02]] | locked | Boxes disabled, too-many-tries copy, only resend |
| [[Screen Index#s02\|s02]] | expired | Boxes disabled, expired copy, resend |
| [[Screen Index#s02\|s02]] | not active | Not-active copy, *Start sign-up again* |
| [[Screen Index#s06\|s06]] | typing / checking / free / taken / can't check | `!` prefix, the rule line, "once a year", suggestion chips |
| Name, Photo to City | one question | "Step {n} of 9", the Pin at the top with its ring, the question, its field, Continue (and Skip after the Pin exists) |
| the Pin moment | creating / waiting / created / failed | tags gather into sparks; sparks circle while the server answers; the core lights, three rings, "Your Pin has been created", Continue; on failure the sparks scatter and the form comes back (Reduce Motion: the final state at once) |
| You're all set | done | The Pin with its Rings, "You're all set", Go to the app; no header |
| [[Screen Index#s68\|s68]] | sign-out sheet | Mentions a code, not a password |
| [[Screen Index#s75\|s75]] | sign-out-everywhere sheet; done | Confirmation; on Welcome, "Signed out everywhere" |

## Flow diagram

```mermaid
flowchart LR
  s01[s01 Welcome] -->|new or unfinished| s02u[s02 Verify · sign-up]
  s01 -->|409 E_AUTH_01| s02i[s02 Verify · sign-in]
  s02u --> fill[1 How to fill your profile] --> name[2 Name] --> s06[3 s06 Pin name]
  s06 -->|Create my Pin| moment[The Pin moment]
  moment -->|201| rest[4–7 Photo · Job title · Company · City] --> rest2[8 Interests · 9 First Ring] --> done[You're all set] --> home[Home]
  moment -->|409 E_PROFILE_02| s06
  s06 -->|400 token expired| s02u
  s06 -->|409 finished elsewhere| s02i
  s02i -->|login/verify| home
  s02i -->|403 E_AUTH_03| s01
  home -->|Sign out · s68| s01
  home -->|Sign out everywhere · s75| s01
  home -->|refresh refused · E_AUTH_04| s01
```

## Error copy

| ErrorCode | Where | Copy shown |
|---|---|---|
| `E_AUTH_01` (409) | s01, sign-up | nothing: a sign-in code is asked for instead |
| — (429 on `sign-up` or `login`) | s01 | "Too many attempts. Wait a moment and try again." (a 4xx that carries a message shows that message: AU-64) |
| `E_AUTH_05` (400) | s02 | "That code is wrong or has expired." |
| `E_AUTH_06` (429, the fifth wrong guess: D-30) | s02 | "Too many tries. Ask for a new code." |
| — (client, `expiresAt` passed) | s02 | "This code has expired. Ask for a new one." |
| — (client) | s02 | "Enter all six digits." |
| `E_AUTH_03` (403) | s02, sign-in verify | "This account isn't active. If you never finished signing up, you can start again." + *Start sign-up again* |
| `E_AUTH_01` (409) after *Start sign-up again* | s02 | "This account can't sign in right now. Contact support if this keeps happening." |
| — (client) | s06 | "Use 3 to 30 characters: letters, numbers, dots and underscores." |
| `E_PROFILE_02` (409, or a bare 409 while sign-up is still open) | s06 | "Taken — try another" |
| `E_AUTH_08` (409, or a bare 409 once sign-up finished) | s06 → s02 | "This account is already set up. We've sent you a code to sign in." |
| `E_AUTH_05` (400, onboarding token expired) | s06 → s02 | "Your verification expired. We've sent you a new code." |
| `E_AUTH_04` (401, refresh refused) | any → s01 | "Your session has expired. Please sign in again." |
| `E_AUTH_03` (401, suspended) | any → s01 | "This account can't sign in right now. Contact support if this keeps happening." (once [[S-87 Error Contract Story\|Error Contract · S4–S8]] ships) |
| `E_USER_01` (404 on `GET /users/me`) | any → s01 | signed out |
| — (no connection) | s01, s02, s06 | "Connection error. Please check your internet and try again." |

Accepted wording (2026-11-05, Omar Fostok): the story's "That code is invalid or has expired" is shown as "That code is wrong or has expired."; S2's "a new code replaces the old one" as "We've sent you a new code."; S1's "says when the code expires" as "It expires in 10 minutes." (the expired state itself follows `expiresAt`).

## Verdict

- **Run on: 2026-12-29** · build: `social_pin` `main` @ `ddfa2b2` (local, not on origin yet; working tree clean), emulator Medium_Phone (Android 16, software rendering that day), `development` flavor, the development API and the fake backend · result: ✅ **passing**, all 106 rows.
  - **Patrol, the ten F-02 files** (`fake/` and `real/` `a`–`e`): 81 of 84 in the full run (24 m 6 s), plus one case the summary counts but reports neither way. Failed: AU-27 (`samk` asked as well) and AU-08 (`verify.submit` not found within 20 s after asking for the code). Re-run of the two files that hold them (`real/a_welcome_test.dart`, `fake/c_claim_pin_test.dart`): 21 of 21, both passing. The six sign-out cases (AU-42, AU-43, AU-46, AU-47, AU-83, AU-84) and the cases brought to S7/S8 (AU-29, AU-36, AU-48/AU-51, AU-79) pass.
  - **Widget and unit tests:** `flutter test test/features/auth test/app/launch_startup_test.dart test/app/startup_test.dart test/features/profile/profile_basics_sender_test.dart test/features/me/me_clean_up_test.dart`: 283 of 283.
  - **By hand** (`qa.s7.1229b@…`, `!qa.resume1229`): no Pin on Name or Pin name, the Pin from Photo (AU-96); a job title typed, the app closed: back at Step 5 with it (AU-93); closed again: Home, and Me reads "QA engineer" (AU-94); Me scrolled to the end: Sign out whole above the tab bar, its sheet opens, signing out lands on Welcome (B-37).
  - [[B-37 Sign out on Me sits under the tab bar|B-37]] re-tested and closed (`done`, `resolution: fixed`). The three S7/S8 parts unmet on `1919857` (AU-94, AU-96, AU-101) are fulfilled: `unmet` cleared. The Patrol cases are on the new flow: `pending` cleared.
  - Worth knowing: AU-27's case is sensitive to a slow emulator (1 failure in 3 runs on `ddfa2b2` and `1919857` together); the debounce itself is checked with a controlled clock in the widget tests.
- **Run on: 2026-12-29** · build: `social_pin` `main` @ `1919857` (has `63f37ff`, S7 and S8; only `devtools_options.yaml` untracked), emulator Medium_Phone (Android 16, started for the run), `development` flavor, the development API and the fake backend · result: ❌ **failing**: three story parts unmet, one bug, four Patrol cases out of date.
  - **Patrol, the ten sign-up files** (`fake/` and `real/` `a`–`e`): 74 of 84 cases pass (42 m 55 s). The ten that fail: AU-42, AU-43, AU-46, AU-47, AU-83, AU-84 on [[B-37 Sign out on Me sits under the tab bar|B-37]] (filed, in `pending`, seen by hand too); AU-27, AU-36, AU-48/AU-51 and AU-79, cases written for the flow before `63f37ff` (in `pending` for `/frontend`, rows ⬜). Re-run of AU-27, AU-46, AU-47: the same, AU-46 and AU-47 now on B-37 (their first stop, Verify not reached, did not come back).
  - **Widget and unit tests:** `flutter test test/features/auth test/app/launch_startup_test.dart` 208 of 208; `test/features/profile/profile_basics_sender_test.dart test/app/startup_test.dart` 55 of 55.
  - **By hand:** a sign-up by email and one by phone, Welcome to You're all set (AU-86 to AU-100), resume once (AU-93, AU-94), Me scrolled to the end (B-37).
  - **Story parts unmet** (to [[FD-05 Auth & Sign-up Frontend Delivery]]): AU-94 what was typed is lost when the app opens Home after the resume (S7); AU-96 the Pin shows from Name, before it exists (S7, S8); AU-101 "Also free:" not refreshed after `E_PROFILE_02` (S8). The last two FD-05 records as deviations; the first it doesn't.
  - Rows AU-12, AU-29 to AU-31, AU-50, AU-75 reworded to the new flow; they pass as Patrol walks it now. AU-51 is replaced by AU-98.
- Run on: 2026-11-23 · build: `social_pin` `rings/F-11/honest-rings` @ `778d9b4` plus the Patrol suite's changes (not committed yet), `development` flavor, emulator Medium_Phone (Android 16), the development API and the fake backend · result: ✅ **passing** · **all 85 rows ✅** (AU-01 to AU-85): 63 faked, 21 against the development API (one real test covers AU-30, AU-31 and AU-32 together).
- The five bugs of the 2026-11-08 run re-tested on this build and passing, each closed `done`, `resolution: fixed`: AU-23 → [[B-18 Sign-in Verify overflows when the not-active message shows|B-18]]; AU-26 → [[B-19 Claim your Pin shows the prefix @ instead of !|B-19]]; AU-47 → [[B-20 In Arabic the code boxes fill right to left|B-20]]; AU-55 → [[B-21 A failed resend restarts the countdown|B-21]]; AU-60 → [[B-22 The code's expiry counts with the phone clock|B-22]]. Nothing is pending.
- Fixed in the tests, not the app: AU-13, AU-14 and AU-62 waited for the code boxes; AU-40, AU-41 and AU-59 no longer lean on Me's account read (gone since `social_pin` `776e6ca`); AU-33 checks the *just taken* state the app shows; AU-45 waits for Me's list; AU-30/32 reads Me's count and label apart.
- Found, not a bug: a 4xx that carries a message is shown with that message (AU-64), so a real throttle answer from the server should carry readable words.
- Story parts unmet: none.
- Not re-checked: the 2026-11-08 observation that a 401 in the first second after signing in brings the person back to the old Verify step instead of Welcome. Still no row and no bug.
- Earlier run: 2026-11-08 on `28d4ee7`, 57 of 62 rows, AU-23, AU-26, AU-47, AU-55 and AU-60 failing (B-18 to B-22).

## Log

- 2026-11-08 · `docs/qa/M-01-identity/F-02-auth/QF-05-written` · written from the client's case list (62 rows, AU-01 to AU-62) to be run with Patrol, real API and faked, against FD-05; the lock per D-30; replaces the Maestro checklist PL-01 to PL-22 and the uncommitted 2026-11-05 draft; stays draft until the suite runs
- 2026-11-08 · `docs/qa/M-01-identity/F-02-auth/QF-05-run-28d4ee7` · run on `social_pin` `28d4ee7`, Medium_Phone (Android 16): 57 of 62 rows pass; failing AU-23, AU-26, AU-47, AU-55, AU-60, filed as B-18 to B-22 against FD-05 and in `pending`; status failing
- 2026-11-23 · `docs/qa/M-01-identity/F-02-auth/QF-05-passing` · rows AU-63 to AU-85 added from the extended case list (all faked); run on `social_pin` `778d9b4` with the uncommitted suite, Medium_Phone (Android 16): all 85 rows pass; B-18 to B-22 re-tested, passed and closed (`resolution: fixed`); `pending` cleared; status passing, on Omar Fostok's word
- 2026-12-29 · `docs/qa/M-01-identity/F-02-auth/QF-05-s7-s8` · AU-86 to AU-106 added for S-02 S7 and S8 (W: the app's widget tests; H: by hand), and the earlier rows re-run, on social_pin main 1919857, emulator Medium_Phone: Patrol 74 of 84, widget and unit 263 of 263, two hand walks. Filed [[B-37 Sign out on Me sits under the tab bar|B-37]] (six sign-out rows); four Patrol cases out of date with 63f37ff in `pending` for /frontend; three story parts in `unmet` to FD-05 (AU-94, AU-96, AU-101); status failing; the FD-05 flag of 2026-12-29 cleared; flagged FD-05 and S-02 · `/qa`
- 2026-12-29 · flagged [[FD-05 Auth & Sign-up Frontend Delivery]]: QF-05 re-run on social_pin main 1919857 is failing. Three S7/S8 parts are unmet to FD-05: AU-94 the second launch opens Home without sending what was typed (S7, not recorded as a deviation); AU-96 the Pin shows from Name; AU-101 'Also free:' not asked again after E_PROFILE_02. B-37 Sign out on Me sits under the tab bar (six sign-out rows) is filed against FD-05: put it in pending. Four Patrol cases (AU-27, AU-36, AU-48/51, AU-79) still walk the flow from before 63f37ff. For /frontend
- 2026-12-29 · flagged [[S-02 Auth & Sign-up Story]]: QF-05 checked S7 and S8 on social_pin main 1919857 (AU-86 to AU-106). Three parts are unmet to FD-05 (AU-94, AU-96, AU-101) and B-37 is open, so S-02 can't be fulfilled yet. For /pm
- 2026-12-29 · `docs/qa/M-01-identity/F-02-auth/QF-05-ddfa2b2` · re-run on social_pin main ddfa2b2 (local), emulator Medium_Phone: Patrol 81 of 84, then the two failing files 21 of 21 (AU-27, AU-08 one-offs); widget and unit 283 of 283; AU-93, AU-94, AU-96 and B-37 by hand. All 106 rows pass; [[B-37 Sign out on Me sits under the tab bar|B-37]] closed (fixed); `pending` and `unmet` cleared; status passing; the FD-05 flag of 2026-12-29 cleared; flagged FD-05 and S-02 · `/qa`
- 2026-12-29 · flagged [[S-02 Auth & Sign-up Story]]: QF-05 passes on social_pin main ddfa2b2 (local), all 106 rows, AU-86 to AU-106 for S7 and S8 included; nothing pending or unmet; B-37 closed (fixed). On the frontend side S-02 is ready to fulfil once ddfa2b2 is on origin; check QB-05 and the open bugs on F-02 too. For /pm
- 2026-12-29 · flagged [[FD-05 Auth & Sign-up Frontend Delivery]]: QF-05 passes on social_pin main ddfa2b2: AU-94, AU-96 and AU-101 fulfilled, B-37 closed (fixed), the Patrol cases pass on the S7/S8 flow. ddfa2b2 is still only on the local main of social_pin. For /frontend
