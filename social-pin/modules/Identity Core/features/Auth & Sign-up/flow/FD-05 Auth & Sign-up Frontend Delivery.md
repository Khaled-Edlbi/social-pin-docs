---
id: FD-05
type: frontend-delivery
module: identity
feature: auth
status: done
scope: feature
deployedTo: []
screens: [s01, s02, s06, s08, s68, s75]
owner: "Omar Fostok"
depends: ["BI-02 Auth & Sign-up Backend Integration"]
affects: []
related: ["FR-02 Auth & Sign-up Frontend Requirements", "S-02 Auth & Sign-up Story", "F-32 Code Delivery", "S-78 Code Delivery Story", "S-87 Error Contract Story", "S-14 Profiles & Pin Name Story", "S-94 Linked Accounts (OAuth) Story", "S-82 Devices & NFC Story", "FD-04 Account Frontend Delivery", "B-05 Expired onboarding token answers 401, not the documented 400"]
pending: ["@frontend: S-02 S8 · ask the 'Also free:' chips again after a 409 E_PROFILE_02 during the Pin moment (asked once when Pin name opens, social_pin 63f37ff)"]
created: 2026-11-05
updated: 2026-12-29
tags: [frontend-delivery, frontend-delivery/done, module/identity, layer/frontend]
---

# ✅ Auth & Sign-up · Frontend Delivery

> ⚠ Affected by [[QF-05 Auth & Sign-up QA Frontend]] (2026-12-29): QF-05 re-run on social_pin main 1919857 is failing. Three S7/S8 parts are unmet to FD-05: AU-94 the second launch opens Home without sending what was typed (S7, not recorded as a deviation); AU-96 the Pin shows from Name; AU-101 'Also free:' not asked again after E_PROFILE_02. B-37 Sign out on Me sits under the tab bar (six sign-out rows) is filed against FD-05: put it in pending. Four Patrol cases (AU-27, AU-36, AU-48/51, AU-79) still walk the flow from before 63f37ff. For /frontend

**Feature:** [[F-02 Auth & Sign-up]] · **Status:** Done · **Built from:** [[BI-02 Auth & Sign-up Backend Integration]] · **Against:** [[S-02 Auth & Sign-up Story]] · **Requirements:** [[FR-02 Auth & Sign-up Frontend Requirements]] · **QA:** [[QF-05 Auth & Sign-up QA Frontend]]

What the client shipped for sign-up, sign-in and the session. The flow is on `social_pin` `main` @ `839e74f` (the real API in `68085f3`, passwordless from one Welcome screen in `4231492`, Maestro flows in `157d303`); the registration-error fix, the retired `PASSWORD_RESET` and pre-filling the code in production are on `rings/F-11/honest-rings` @ `76e5f6b` (2026-11-05), on `main` since 2026-11-24 at `866240a`. The QA checklist is PL-01…PL-22 in the client's `.maestro/auth/`. Checked against [[BI-02 Auth & Sign-up Backend Integration#Checklist]] in the client's `docs/BI-02 Auth gap review.md` (2026-11-05).

## Screens shipped

| Screen | State | Note |
|---|---|---|
| [[Screen Index#s01\|s01]] Welcome | ✅ | One field with an Email / Phone switch (phone in E.164 from the country picker), one button *Send me a code*. Sign-up first; an address that already has an account (409 `E_AUTH_01`) quietly asks for a sign-in code. "Continue with LinkedIn" is shown and says Coming soon. |
| [[Screen Index#s02\|s02]] Verify | ✅ | One screen for both codes: six boxes, auto-advance, resend after 60 s with the right `purpose`, expiry from `expiresAt` counted on the server's clock (the `Date` header of the last answer, `f801aaa`, B-22). The boxes and their digits stay left to right in Arabic too, the screen around them right to left (`f9c19e3`, B-20). A failed resend (a server error, offline) shows the error and leaves the countdown and the boxes as they were; the countdown restarts only when a new code was sent (`f9c19e3`, B-21). The footer is pinned at the bottom while the rest scrolls: *Verify and continue*, Resend and *Start sign-up again* (`c1f152c`), and "Use a different …"; nothing overflows and none of them scrolls out of sight with the keyboard up (B-18, `f9c19e3` and `c1f152c`). Sign-up shows the step bar; sign-in has none, with a back arrow. "Use a different email" goes back to Welcome. |
| Name (step 2 of 9, S7) | ✅ | `63f37ff`: "What's your name?" · "This is the name people will see." · FULL NAME, required · **Continue**; an imported name is already in the field. No call: the name waits for step 3. |
| [[Screen Index#s06\|s06]] Pin name (step 3 of 9) | ✅ | Since `63f37ff`: "Choose your Pin name" · "People type or scan it to find you. You can change it once a year." · "Also free:" chips · **Create my Pin**, which creates the account and plays the Pin moment on this step. Before: `!` as a prefix (`f9c19e3`, B-19; it read `@` before), 3–30 letters, digits, `.` and `_` checked first, availability asked 300 ms after typing stops (`f9c19e3`), suggestions as chips from the person's own name, each asked about first with the same availability call, so only the free ones show (`f9c19e3`). The dashed Gemma chip and the "code ready" card are gone (`dde0533`). |
| Your Pin has been created (S8) | ✅ | `63f37ff`, `pin_moment.dart`: plays while `complete-registration` runs, about 4 s (gather 2.1 s: the name, `!pinname` and the address signed up with drift in as tags and melt into sparks; reveal 2 s: the core lights with the initials, three rings draw and orbit, `!pinname` types out). No header and no back while it plays. A slow server keeps the sparks circling until the answer; the reveal never starts before the account exists. Settles on "Your Pin has been created" · "!{handle} is yours. It's the centre of your account: everything you add is saved to it, and you choose who sees what." · **Continue** → Photo, replacing the history, so nothing before can be gone back to. A failure scatters the sparks and gives the form back with the reason (*Calls made*). Reduce Motion: no motion, the final state at once. The contact tag is the address as the API normalised it (`destination`), so the phone for a phone sign-up. |
| Photo, Job title, Company, City (steps 4–7, S7) | ✅ | `63f37ff`, with the S7 copy word for word; Photo has **Add a photo** (then "Choose another") and **Skip**, the others **Continue** once something is typed, and **Skip**. Imported values are already in their fields. No back arrow on Photo: the account exists. Each answer pulses into the Pin at the top and adds an orbit round it. |
| [[Screen Index#s08\|s08]] → First Ring, You're all set | ✅ | `63f37ff`: step 9 is First Ring, Work or Personal with one tap, or Later; then **You're all set** ("Go to the app"). Both belong to [[S-18 Rings Story|Rings · S1]] ([[F-11 Rings]]); the View As step (s10) is no longer part of sign-up. Before `63f37ff`: "Your Pin is live", then the offer to create a first Ring. |
| [[Screen Index#s68\|s68]] Me · Sign out | ✅ | The button under the groups; the copy says signing in again takes a code. |
| [[Screen Index#s75\|s75]] My devices · Sign out everywhere | ✅ | The only session control; the device list itself waits ([[S-82 Devices & NFC Story\|Devices & NFC · S6]]). |

The steps between Verify and Claim your Pin (Start from, the imports, *Profile basics*) and after it (Interests, Create first Ring, View as) are shipped in the client but belong to [[F-05 Onboarding Imports]], [[F-07 Profiles & Pin Name]], [[F-37 Interests]] and [[F-11 Rings]], as [[FR-02 Auth & Sign-up Frontend Requirements#The sign-up flow in the client]] splits them. What changed in them on `rings/F-11/honest-rings` up to `778d9b4`:

- **Start from** ([[Screen Index#s03|s03]], `778d9b4`): imports with no backend show a "Coming soon" label and don't open; LinkedIn's line reads "Photo, name and email"; the "Me › Import" footer is gone ([[F-05 Onboarding Imports]] has no delivery note yet).
- **First Ring** ([[Screen Index#s09|s09]], `e03ddf9`) is one screen: name with "Only you see this name, unless someone joins it with an invitation or a code.", colour, WHAT {ring} SEES with Your Pin / Own here / Hidden per field, a dates row, "More options" into the New Ring wizard, and Later ("Make Rings any time from the Rings tab."); recorded in [[FD-12 Rings Frontend Delivery]].
- **View as** ([[Screen Index#s10|s10]], `e03ddf9`) shows the labelled card with no flip, "This is what {ring} sees" and "Go to the app"; recorded in [[FD-17 View As & Pin Views Frontend Delivery]].

Since `social_pin` `63f37ff` (2026-12-21, on `main`; [[S-02 Auth & Sign-up Story|S7 and S8]]) the sign-up asks one thing per step, in S7's order: How to fill your profile (1) → Name (2) → Pin name (3) → the Pin moment (no counter) → Photo (4) → Job title (5) → Company (6) → City (7) → Interests (8) → First Ring (9) → You're all set. Each counted step shows "Step {n} of 9" between the back arrow and an empty slot. *Profile basics*, Review import, the old First Ring editor and the View As step are gone from sign-up (How to fill your profile: [[S-08 Onboarding Imports Story|Onboarding Imports · S9]]; First Ring: [[S-18 Rings Story|Rings · S1]]). Birth date and the second contact are not asked.

## Calls made

| Endpoint | Where | Notes (retries, cache keys, optimistic updates) |
|---|---|---|
| `POST /auth/sign-up` | s01 | Exactly one of `email` / `phone`. 201 → s02 with the challenge; 409 `E_AUTH_01` → `POST /auth/login` with the same identifier, no tap. Also asked on s06 to tell a bare 409 apart (below). |
| `POST /auth/login` | s01 | Same challenge shape; no `devCode` for an unknown identifier, and the screen is the same. |
| `POST /auth/verify-code` | s02, sign-up | `purpose: "SIGN_UP"` → the onboarding token, kept in memory only. |
| `POST /auth/login/verify` | s02, sign-in | `{ identifier, code }`, the identifier byte-identical to `login`'s → the session pair. |
| `POST /auth/request-code` | s02, resend | `SIGN_UP` or `LOGIN`; the new code replaces the old one and empties the boxes. One request at a time; the countdown restarts only on a 2xx (B-21). |
| `GET /profiles/pin-name/:pinName/availability` | s06 | Debounced 300 ms; never says who holds a name. Also asked once per suggestion when s06 opens, all at once; a suggestion that is taken or could not be checked is not shown. |
| `POST /auth/complete-registration` | s06, Create my Pin | `{ onboardingToken, pinName, fullName? }`, `fullName` from the Name step (from *Profile basics* before `63f37ff`), at most 120 characters; the first call of sign-up that writes anything. A token known to be past its expiry is not sent: a new code and Verify at once. 201 → the session pair, the onboarding token dropped, the moment reveals. Failures, the sparks scattering first: 409 `E_PROFILE_02` → back to Pin name, "That Pin name was just taken", focus on the field; 400 `E_AUTH_05` → a new code (`request-code`, `SIGN_UP`), "Your verification expired. We've sent you a new code.", Verify, what was typed kept; 409 `E_AUTH_08` → `POST /auth/login`, sign-in Verify. Without an `ErrorCode` a bare 409 is told apart by `POST /auth/sign-up` as before. |
| `POST /files`, `PATCH /profiles/:id` | leaving City (step 7) | `63f37ff`: Photo, Job title (`headline`), Company and City (`location`) wait in the flow and go together when City is left, skipped or answered: the photo first, then one `PATCH`; a field left empty is not sent. Kept on the phone first; a failure is sent again at the next launch. Never undoes the account. |
| `GET /rings` | s08 | The default Ring created with the account. |
| `POST /auth/refresh` | network layer | One refresh at a time; every request that got a 401 waits for it and is retried once. A refused refresh ends the session. |
| `POST /auth/logout` | s68 | The refresh token; then everything kept for the person is cleared. |
| `POST /auth/logout-everywhere` | s75 | The access token; then the same local clear. |

## State kept on the client

- The session pair, per device, in secure storage, replaced together on every refresh and registration.
- The onboarding token: memory only, dropped once `complete-registration` answers.
- The sign-up / sign-in flow goes back to Welcome with nothing kept (no step history, no gathered data) when the session ends, so a session ended just after signing in starts the flow fresh instead of showing the old Verify step (`f9c19e3`).
- The server's clock: the offset from the `Date` header of every answer, error or not; zero until one has been seen.
- Sign-up progress (`63f37ff`, `sign_up_progress_local_data_source.dart`): once the account exists, the step left and what was typed. The next signed-in launch opens sign-up there **once** and marks it resumed; a second launch without finishing opens Home and forgets it. "You're all set" is never resumed, nor First Ring once it was made (it would make a second one).
- `devCode`: fills the boxes, then is dropped from memory; never logged, never stored. Request logging is on in debug builds only.
- Errors branch on `ErrorCode` first and fall back to the status while the body carries none ([[S-87 Error Contract Story|Error Contract · S4–S8]]).

## Deviations from the story or the integration note

- **`devCode` pre-fills in production builds too** (`76e5f6b`), not only in debug and staging as [[FR-02 Auth & Sign-up Frontend Requirements]] says: with no code delivered, a production build could sign nobody in or up. Decided 2026-11-05 by Omar Fostok in the client; one switch, `DevCode.untilCodeDelivery`, goes to `false` when [[S-78 Code Delivery Story|Code Delivery · S8]] ships. The risk [[BI-02 Auth & Sign-up Backend Integration]] names applies to production now: anyone who knows an account's email or phone can sign in as it.
- **Registration errors without an `ErrorCode`** (`76e5f6b`): a 400 from `complete-registration` (the onboarding token expired, [[B-05 Expired onboarding token answers 401, not the documented 400]]) sends a new code and returns to Verify; a bare 409 asks `POST /auth/sign-up` with the same address: 409 → sign-up was finished, switch to sign-in; 201 → the Pin name went meanwhile, "taken" on s06; no answer (offline) → the error toast, Continue can be tapped again. The old guess that an expired token answers 401 is gone. When [[S-87 Error Contract Story|Error Contract · S4–S8]] ships, the `E_AUTH_05` / `E_AUTH_08` / `E_PROFILE_02` branches take over with no change.
- **`PASSWORD_RESET` removed from the client** (`76e5f6b`). The client's copy of the OpenAPI spec (2026-11-01) still lists it in `VERIFICATION_PURPOSE`; the client test allows for that one retired value.
- **"Continue with LinkedIn" is on s01 and says Coming soon**; the flow is built and switched off until [[S-94 Linked Accounts (OAuth) Story|Linked Accounts (OAuth) · S7]].
- **The sign-up is longer than S-02's screens**: since `63f37ff` it follows S7's order; How to fill your profile, Interests and First Ring are other features' parts (see *Screens shipped*).
- **The Pin sits at the top from the Name step** (`63f37ff`), not only after it is created as [[S-02 Auth & Sign-up Story|Auth & Sign-up · S7]] says: on Name and Pin name it shows the initials as they are typed, its ring already filled two and three ninths. The ring fills by the step's number, so a skipped step fills it as an answered one does, as S7 asks.
- **"Also free:" is not asked again after a 409 `E_PROFILE_02`** (`63f37ff`): [[S-02 Auth & Sign-up Story|Auth & Sign-up · S8]] says the chips are refreshed; they are asked once when Pin name opens, so a chip that was just taken can still show (tapping it reads "taken" after 300 ms, and registration refuses it).
- **Photo to City go together when City is left** (`63f37ff`), not as each step is answered; S7 asks only that they go after registration and never undo it. Closed before City, the values are kept with the resumed step.
- **s06 suggestions ask the availability endpoint** (`f9c19e3`): [[S-02 Auth & Sign-up Story|Auth & Sign-up · S3]] says the chips are built on the client with no endpoint; they still are, then each is checked with the existing availability call, so a taken name is never offered.

## Not done yet

- The 2026-11-09 work (`f801aaa`, `dde0533`, `f9c19e3`) and the 2026-11-15 work (`c1f152c`, `e03ddf9`, `778d9b4`) are on `rings/F-11/honest-rings`; they reach `main` with that branch.
- The code delivered by email or SMS, and `devCode` gone → [[S-78 Code Delivery Story|Code Delivery · S6–S8]]; then `DevCode.untilCodeDelivery` goes to `false`.
- "You can change it once a year." is copy only → [[S-14 Profiles & Pin Name Story|Profiles & Pin Name · S12–S13]].
- "Also free:" refreshed after the name was taken during the Pin moment → [[S-02 Auth & Sign-up Story|Auth & Sign-up · S8]] (see *Deviations*).
- A suspended account mid-session reads "Your session has expired" until `E_AUTH_03` is on the wire, and a 404 `E_USER_01` ends the session only on `GET /users/me` → [[S-87 Error Contract Story|Error Contract · S4–S8]] ([[FD-04 Account Frontend Delivery]]).
- Registering the device on sign-in → [[S-82 Devices & NFC Story|Devices & NFC · S6]]; LinkedIn → [[S-94 Linked Accounts (OAuth) Story|Linked Accounts (OAuth) · S7]].

## Log

- 2026-10-18 · `main` @ `4231492` (social_pin) · s01, s02, s06, s08: passwordless sign-up and sign-in from one Welcome screen; Maestro flows in `157d303` · flagged nothing
- 2026-11-05 · `rings/F-11/honest-rings` @ `76e5f6b` (social_pin, on `main` since 2026-11-24 at `866240a`) · s06 registration errors without a code; `PASSWORD_RESET` removed; `devCode` pre-filled in production until Code Delivery · S8 · flagged F-32
- 2026-11-05 · flagged [[F-32 Code Delivery]]: the client pre-fills devCode in production builds too, decided 2026-11-05 by Omar Fostok: no code is delivered yet, so a production build could sign nobody in. Anyone who knows an account's email or phone can sign in as it until Code Delivery · S8; DevCode.untilCodeDelivery goes to false then. /owner records the decision here
- 2026-11-09 · app branch `rings/F-11/honest-rings` @ `f9c19e3` (with `dde0533`, `f801aaa`; social_pin, on `main` since 2026-11-24 at `866240a`) · parts: [[S-02 Auth & Sign-up Story|Auth & Sign-up · S2, S3, S5]] · screens: s02 (footer pinned, LTR code boxes, resend restarts only on success, expiry on the server clock), s06 (`!` prefix, 300 ms, only free suggestions, Gemma chip and code card removed), the flow back to Welcome when the session ends · bugs: [[B-18 Sign-in Verify overflows when the not-active message shows|B-18]], [[B-19 Claim your Pin shows the prefix @ instead of !|B-19]], [[B-20 In Arabic the code boxes fill right to left|B-20]], [[B-21 A failed resend restarts the countdown|B-21]] fixed in `f9c19e3`, [[B-22 The code's expiry counts with the phone clock|B-22]] in `f801aaa`: all five `ready` for QA's re-test (AU-23, AU-26, AU-47, AU-55, AU-60) · flagged [[S-02 Auth & Sign-up Story]]: S2's layout is pinned only in part (Resend and Start sign-up again scroll); the S-02 flag above stays until they are pinned too
- 2026-11-15 · `rings/F-11/honest-rings` @ `778d9b4` (with `c1f152c`, `e03ddf9`; social_pin, on `main` since 2026-11-24 at `866240a`; dart analyze 0 errors, flutter test 1752 passed) · [[S-02 Auth & Sign-up Story|Auth & Sign-up · S2]] · s02 Resend and Start sign-up again pinned in the footer with Verify (`c1f152c`): the pending item is cleared, and so is the S-02 flag of 2026-11-09; in the sign-up flow, s03 Coming soon imports and LinkedIn "Photo, name and email" (`778d9b4`), the one-screen s09 and the labelled-card s10 (`e03ddf9`) · flagged nothing
- 2026-12-29 · `main` @ `63f37ff` (social_pin, 2026-12-21) · parts: [[S-02 Auth & Sign-up Story|Auth & Sign-up · S7, S8]] · one question per step in S7's order with "Step n of 9", Name before Pin name, Create my Pin as the first write, Photo to City skippable and sent together after City, resume once then Home, View As out of sign-up; the Pin moment during `complete-registration` with the contact by sign-up method, the three failures back to the form, Reduce Motion · deviations: the Pin shows from Name, "Also free:" not refreshed after `E_PROFILE_02`, Photo to City sent at City · flagged [[QF-05 Auth & Sign-up QA Frontend]] · `/frontend`
- 2026-12-29 · flagged [[QF-05 Auth & Sign-up QA Frontend]]: social_pin main 63f37ff shipped S-02 S7 (one question per step, Step n of 9, Name before Pin name, Photo to City skippable and sent together when City is left, resume once then Home, View As out of sign-up) and S8 (the Pin moment during complete-registration, the contact tag by sign-up method, the three failures back to the form, Reduce Motion). Deviations in FD-05: the Pin shows from the Name step; 'Also free:' is not asked again after E_PROFILE_02 (pending). Rows to add and run. For /qa
- 2026-12-29 · flagged [[S-02 Auth & Sign-up Story]]: social_pin main 63f37ff shipped S7 and S8, with two differences: the Pin sits at the top from the Name step (S7 says after it is created), and 'Also free:' is not asked again after a 409 E_PROFILE_02 during the Pin moment (S8 says refreshed; pending on FD-05). Keep S7's wording, or take the Pin from Name? For /pm
