---
id: S-02
type: story
module: identity
feature: auth
status: verified
scope: feature
screens: [s01, s02, s03, s06, s07, s08, s68, s75]
approvedBy: "Omar Fostok"
approvedAt: 2026-12-21
owner: "Omar Fostok"
related: ["D-06 Yearly rename, old name freed, case-insensitive", "D-01 Code-only login", "FR-02 Auth & Sign-up Frontend Requirements", "F-05 Onboarding Imports", "F-37 Interests", "S-14 Profiles & Pin Name Story", "S-08 Onboarding Imports Story", "S-18 Rings Story", "S-92 Interests Story", "S-19 View As & Pin Views Story"]
created: 2026-10-18
updated: 2026-12-29
tags: [story, story/verified, module/identity, layer/business]
---

# Auth & Sign-up · User Story

**Feature:** [[F-02 Auth & Sign-up]] · **Status:** Fulfilled 2026-12-29 on Omar Fostok's word (S1–S8; [[QF-05 Auth & Sign-up QA Frontend|QF-05]] passing on `social_pin` `main` @ `ddfa2b2`, all 106 rows, and [[QB-05 Auth & Sign-up QA Backend|QB-05]] passing, nothing pending or unmet, no open bug on F-02; `ddfa2b2` was on the local `main` only that day, origin at `1919857`. S7, S8 approved 2026-12-21 by Omar Fostok; S1–S6 fulfilled 2026-11-23, approved 2026-10-25 by khaled) · **Frontend Requirements:** [[FR-02 Auth & Sign-up Frontend Requirements]] · **Backend Integration:** [[BI-02 Auth & Sign-up Backend Integration]]

A person arrives with nothing but an email address or a phone number and leaves with a working identity: an active account, a Pin name, a default Ring and its projection. Coming back later costs them one code, never a password. The welcome screen's promise, *"We send a one-time code. No password to remember"*, is the whole contract ([[ND-01 Passwordless login]], decided 2026-10-15).

## Persona

A **personal user** on their phone, in two moments: the first minute with the app (sign-up, since 2026-12-21: s01 → s02 → s03 How to fill your profile → Name → s06 Pin name → the Pin moment → Photo → Job title → Company → City → s07 Interests → s08 First Ring → You're all set, S7) and every later return (sign-in, s01 → s02 → Home). The steps between s02 and s06 and after s06 belong to [[F-05 Onboarding Imports]], [[F-07 Profiles & Pin Name]], [[F-37 Interests]] and [[F-11 Rings]]; this story covers the code, the Pin name, the session and the first Ring. The same screens serve a visitor arriving from an event invitation and an exhibitor who later upgrades to a business account; auth does not know the difference.

## Stories

### S1 · Start with an email or a phone ([[Screen Index#s01|s01]])

**As a** new user **I want** to type my email or my phone number and tap once **so that** a code is on its way and I never have to invent a password.

Acceptance criteria:
- [ ] One input with an **Email / Phone** switch; a phone is formatted to E.164 with the country code from a picker before sending.
- [ ] One button, *Send me a code*, calls `POST /auth/sign-up`; the screen advances to s02 on 201 and says when the code expires.
- [ ] If the address already finished sign-up (409 `E_AUTH_01`), the client asks for a **sign-in code** with the same address (`POST /auth/login`) and goes to s02 with no extra tap: the person never has to say whether they are signing up or in.
- [ ] If sign-up was started before but never finished, the tap re-issues a code with no error.
- [ ] No password field exists on this screen or any later one.

### S2 · Enter the code ([[Screen Index#s02|s02]])

**As a** user who just received a code **I want** to type six digits, see a resend timer, and recover from a wrong or expired code **so that** a flaky inbox never locks me out.

Acceptance criteria:
- [ ] Six cells, numeric keyboard, auto-advance; submit calls `POST /auth/verify-code` with `purpose: "SIGN_UP"`.
- [ ] The resend button is disabled for 60 seconds after a code is sent, then calls `POST /auth/request-code { purpose: "SIGN_UP" }`; the copy says a new code replaces the old one.
- [ ] A wrong or expired code (400 `E_AUTH_05`) clears the cells and shows "That code is invalid or has expired"; the "expired" state is driven by `expiresAt`, not a client constant.
- [ ] After five wrong tries (429 `E_AUTH_06`) the cells are disabled and only *Send a new code* remains.
- [ ] While delivery is unwired, `devCode` from the challenge pre-fills the cells; the screen works identically when it is absent.
- [ ] **Layout** (sign-up and sign-in Verify alike, S5): the buttons (*Verify*, *Send a new code*, *Start sign-up again*) are **pinned at the bottom**, above the keyboard, while the content above them scrolls; a long message (such as "This account isn't active…") never pushes them off the screen or overflows it (decided by Omar Fostok, 2026-11-09, the fix for [[B-18 Sign-in Verify overflows when the not-active message shows|B-18]]).

### S3 · Claim a Pin name ([[Screen Index#s06|s06]])

The full name is asked **before** this screen, on the **Name** step (S7; it was *Profile basics* until 2026-12-21), where it is required; it reaches the backend with the handle. The button reads **Create my Pin** and starts the Pin moment (S8).

**As a** new user **I want** to pick my `!handle` and see at once whether it is free **so that** I own a name people can scan for.

Acceptance criteria:
- [ ] The `!` is rendered as a prefix and never sent; the field validates 3 to 30 characters of letters, digits, `.` and `_` on the client.
- [ ] A debounced `GET /profiles/pin-name/:pinName/availability` shows free / taken; it never reveals who holds a taken name. Capitals don't matter (`Omar.Fostok` is `omar.fostok`).
- [ ] s06 offers suggestions built **only from my own name** (the full name from *Profile basics*), never from anyone else's ([[D-06 Yearly rename, old name freed, case-insensitive]], [[S-14 Profiles & Pin Name Story]] S1). They are built on the client, as chips, and each is checked with the availability call (`GET /profiles/pin-name/:pinName/availability`): only free ones show.
- [ ] "You can change it once a year." is enforced by [[S-14 Profiles & Pin Name Story|Profiles & Pin Name · S12–S13]]: not available yet.
- [ ] The full name (up to 120 characters) comes from *Profile basics*; it is the same on every Ring.
- [ ] Submit calls `POST /auth/complete-registration { onboardingToken, pinName, fullName? }`; a 409 `E_PROFILE_02` returns focus to the handle.

### S4 · Land on the first Ring ([[Screen Index#s08|s08]])

**As a** user who just registered **I want** to arrive on my default Ring immediately **so that** the app feels ready rather than empty.

Acceptance criteria:
- [ ] On 201 the session pair is stored atomically and the flow continues (since 2026-12-21: the Pin moment, then Photo, Job title, Company, City, Interests and First Ring, S7, S8) without any further auth call; the steps before the Pin is created can no longer be gone back to.
- [ ] The default Ring, its projection and the profile all exist (one transaction on the backend); the first-Ring screen reads them with `GET /rings` and `GET /rings/:id/projection`.
- [ ] The onboarding token is discarded from memory once the session exists.

### S5 · Come back later and sign in with a code ([[Screen Index#s01|s01]] → [[Screen Index#s02|s02]])

**As a** returning user **I want** to type my email or phone, receive a code and be in **so that** signing in is as quick as signing up.

Acceptance criteria:
- [ ] *Sign in* calls `POST /auth/login { identifier }` and advances to the same code screen as S2, with the resend `purpose` set to `LOGIN` and submit going to `POST /auth/login/verify { identifier, code }`.
- [ ] Step 1 never says whether the account exists: an unknown address gets the same screen (the challenge arrives without `devCode`).
- [ ] 403 `E_AUTH_03` on verify shows "This account is not active" and offers *Start sign-up again*; the client cannot tell a suspended account from an unfinished sign-up and does not try.
- [ ] 400 `E_AUTH_05` on verify says the code is wrong or expired and empties the boxes. No *Sign up* is offered: the client asks for a sign-in code only after `sign-up` said the account exists.
- [ ] The identifier sent to verify is byte-identical to the one sent to login.

### S6 · Stay signed in without noticing ([[Screen Index#s68|s68]])

**As a** signed-in user **I want** my session to renew silently and to end everywhere when I ask **so that** I neither re-enter codes every quarter hour nor leave a lost phone logged in.

Acceptance criteria:
- [ ] The access token is refreshed through one serialised `POST /auth/refresh`; concurrent 401s wait for it and retry once.
- [ ] A 401 `E_AUTH_04` on refresh returns the user to s01 with a neutral "please sign in again".
- [ ] *Sign out* (on s68) sends the refresh token to `POST /auth/logout`; *Sign out everywhere* (on [[Screen Index#s75|s75]] My devices) sends the access token to `POST /auth/logout-everywhere` and then clears the local store too.
- [ ] A suspended account (401 `E_AUTH_03` on any call) is signed out at once.
- [ ] There is no "change password" entry anywhere; sign-out-everywhere is the only session control.

### S7 · One question per step (sign-up, from Verify to "You're all set")

*Added 2026-12-21 (sign-up round, 26 Nov points 1, 2, 4, 5), from the design "Social Pin sign-up: before and after", version 2 ([design](https://claude.ai/artifact/9t6JEH3ubZm4KEruCZSHFQ)). New scope: it changes S3 and S4.*

**As a** new user **I want** one short question on each screen, with a counter that says how far I am, and the freedom to skip anything after my Pin exists **so that** sign-up feels quick and I never stop at a long form.

Acceptance criteria:
- [ ] After Verify (S2) the steps are, in this order: **How to fill your profile** (step 1 of 9, [[S-08 Onboarding Imports Story|Onboarding Imports · S9]]) → **Name** (2) → **Pin name** (3) → **Your Pin has been created** (S8, no counter) → **Photo** (4) → **Job title** (5) → **Company** (6) → **City** (7) → **Interests** (8, [[S-92 Interests Story|Interests · S1]]) → **First Ring** (9, [[S-18 Rings Story|Rings · S1]]) → **You're all set**. Welcome (S1) and Verify (S2) are unchanged.
- [ ] Each step shows "Step {n} of 9" and asks one thing:
  - Name: "What's your name?" · "This is the name people will see." · FULL NAME, required · **Continue**;
  - Pin name: "Choose your Pin name" · "People type or scan it to find you. You can change it once a year." · the S3 field, availability and "Also free:" suggestions · **Create my Pin**;
  - Photo: "Add a profile photo" · "So people can recognise you at events. You can skip this." · **Add a photo** · **Skip**;
  - Job title: "What's your job title?" · "For example, Product designer. You can skip this." · **Continue** · **Skip**;
  - Company: "Where do you work?" · "Your company or organisation. You can skip this." · **Continue** · **Skip**;
  - City: "Which city do you live in?" · "It helps people at the same event find you. You can skip this." · **Continue** · **Skip**.
- [ ] **Name and Pin name come before the account is created:** "Create my Pin" sends `POST /auth/complete-registration { onboardingToken, pinName, fullName }` (S3), and nothing before it writes to the server.
- [ ] **Every step after the Pin is created can be skipped**; Continue is offered once something is typed or picked. A value imported on step 1 is already in its field (Name, Photo, Job title, Company, City) and is checked there, one at a time.
- [ ] Photo, Job title, Company and City are sent after registration, as *Profile basics* was ([[S-14 Profiles & Pin Name Story|Profiles & Pin Name · S9]]): `POST /files` for the photo, then `PATCH /profiles/:id`; a field left empty is not sent. A failure never undoes the account: the values stay on the phone and are sent again.
- [ ] **The app closed after the Pin is created:** the next launch resumes **once** at the step they left, with what was typed kept; closed again, or past the last step, it opens Home. What was typed is sent, as today.
- [ ] Sign-up ends on **You're all set** ([[S-18 Rings Story|Rings · S1]]); the View As step (s10) is no longer part of sign-up and stays on each Ring ([[S-19 View As & Pin Views Story]]).
- [ ] **Not asked at sign-up:** birth date, and the second contact (the phone when they signed up by email, or the email when by phone). One code by email or phone stays ([[D-01 Code-only login|D-01]]); both are added later from Me, optional (birth date: [[S-14 Profiles & Pin Name Story|Profiles & Pin Name · S4]]).
- [ ] The Pin (S8) sits at the top of every step after it, and its ring fills a segment as each step is answered or skipped; each answer flies into it.
- [ ] **No backend change:** every step uses a route the app already calls.

### S8 · Your Pin has been created (the Pin moment)

*Added 2026-12-21, same round and design (artboards "Your Pin has been created" and "Pin moment storyboard"). New scope: it replaces the s06 → s08 "new ring forming" motion in States and motion.*

**As a** new user who just chose a Pin name **I want** to watch my Pin being made **so that** I understand that everything I add from now on is saved to it.

Acceptance criteria:
- [ ] Tapping **Create my Pin** (S7) starts the moment and sends `POST /auth/complete-registration` while it plays (about 4 seconds): the tags of what I gave so far (my name, `!pinname`, and the email or phone I signed up with) drift in → sparks → the core lights with my initials → three rings form around it → `!pinname` types out.
- [ ] The contact tag shows **the address I signed up with**: the phone number when I signed up by phone, the email when by email (today it always reads the email).
- [ ] It settles on "**Your Pin has been created**" · "!{pinname} is yours. It's the centre of your account: everything you add is saved to it, and you choose who sees what." · **Continue** (→ Photo, S7).
- [ ] **A slow server** keeps the spiral turning until the answer comes; the moment never ends before the account exists.
- [ ] **A failure** scatters the sparks and goes back to **Pin name** with the reason: the name was taken meanwhile (409 `E_PROFILE_02`, S3: focus on the field, "Also free:" refreshed); the sign-up has expired (400 `E_AUTH_05`, the onboarding token lasts 15 minutes: a new code from Verify, S2, with what was typed kept); the address already finished sign-up (409 `E_AUTH_08`: sign in instead, S5). No account is half made ("Rules the backend already enforces").
- [ ] **Reduce Motion** shows the final state at once, with the same words and Continue.
- [ ] From here on the Pin, with its filling ring, sits at the top of every step (S7).

## States and motion the design asks for

- s01: idle, sending, "already registered" hint. s02: waiting, resend cool-down, wrong code, expired, locked after five tries.
- The code screen is one component in both flows; only the endpoint and the resend purpose change, so the transition s01 → s02 looks the same whichever way the user came.
- The Pin moment (S8) replaces the "new ring forming" motion that played from s06 to s08: it plays while registration runs, not after it returns.
- Reduced-motion users get the same states without the ring animation.

## Rules the backend already enforces

- Codes are 6 digits, bcrypt-hashed at rest, 10 minutes long; five wrong tries burn the code; a resend invalidates the previous code.
- `complete-registration` is one transaction: activate, profile, default Ring, projection. A partial identity never exists.
- `login` and `request-code` answer an unknown destination with the same challenge shape and issue no code; `login/verify` refuses a PENDING or SUSPENDED account with one 403.
- Refresh tokens rotate and are single-use; only the `jti` is hashed. `JwtStrategy` re-reads the user on every request.
- `devCode` is returned on every issued code, in every environment, until delivery is wired ([[F-32 Code Delivery]]); the client must not depend on it.

## Open questions

- Decided: [[D-06 Yearly rename, old name freed, case-insensitive]]: s06 suggests handles from the person's own name (built on the client); a later rename is limited to once a year ([[S-14 Profiles & Pin Name Story|Profiles & Pin Name · S12–S13]]).
- Delivery latency once [[S-78 Code Delivery Story|Code Delivery · S6]] lands: the resend cool-down and the expired state should be tuned on real numbers.

## Log

- 2026-11-09 · `tickets/pm/M-01-identity/F-02-auth/S-02-verify-buttons-pinned` · S2: the Verify screen's buttons are pinned at the bottom while the content scrolls, the fix for B-18; decided by Omar Fostok, the story stays approved
- 2026-11-09 · flagged [[B-18 Sign-in Verify overflows when the not-active message shows]] and [[FD-05 Auth & Sign-up Frontend Delivery]]: the fix is the buttons pinned at the bottom with the content scrolling above them (S-02 S2)
- 2026-11-23 · `tickets/pm/M-01-identity/F-02-auth/S-02-fulfilled` · **fulfilled** on Omar Fostok's word: [[QB-05 Auth & Sign-up QA Backend]] and [[QF-05 Auth & Sign-up QA Frontend]] passing, nothing pending or unmet (QF-05: all 85 rows on `social_pin` `rings/F-11/honest-rings`, 2026-11-23; B-18 to B-22 closed). Two settled flags cleared:
  - FD-05's (2026-11-09): all three Verify buttons are pinned above the keyboard (QF-05 AU-66) and FD-05 has nothing pending. S3 now says the suggestion chips are each checked with the availability call, and only free ones show (AU-76);
  - QB-05's (2026-10-27): settled by [[D-30 The fifth wrong code try locks the code|D-30]], where the fifth wrong try itself answers 429 `E_AUTH_06`, as S2 says (QF-05 AU-16).
- 2026-12-21 · `tickets/pm/M-01-identity/F-02-auth/S-02-sign-up-round` · the sign-up round (APP_READY_PLAN "Sign-up round", design v2): **S7 One question per step** (the new order, Name and Pin name before the account, "Step n of 9", every later step skippable, resume once then Home, no birth date or second contact, View As out of sign-up) and **S8 Your Pin has been created** (the Pin moment during `complete-registration`, the contact tag by sign-up method, failures back to Pin name, Reduce Motion). S3, S4, the persona line and States and motion follow. New scope, waiting on product approval; no backend change
- 2026-12-21 · flagged [[FR-02 Auth & Sign-up Frontend Requirements]]: S7 One question per step (new order, Name and Pin name before the account, Step n of 9, later steps skippable, resume once then Home, View As out of sign-up) and S8 Your Pin has been created (the Pin moment during complete-registration, contact tag by sign-up method, failures back to Pin name) written; new scope, waiting on product approval; no backend change
- 2026-12-29 · `tickets/pm/M-01-identity/F-02-auth/S-02-fulfil` · **fulfilled** on Omar Fostok's word: [[QF-05 Auth & Sign-up QA Frontend]] passing on `social_pin` `main` @ `ddfa2b2` (all 106 rows, AU-86 to AU-106 for S7 and S8; local commit, origin at `1919857` that day) and [[QB-05 Auth & Sign-up QA Backend]] passing, nothing pending or unmet; [[B-37 Sign out on Me sits under the tab bar|B-37]] closed (fixed), no F-02 bug open. Three flags cleared:
  - QF-05's (2026-12-29, the `1919857` run): AU-94, AU-96, AU-101 fulfilled on `ddfa2b2`, B-37 closed;
  - FD-05's (2026-12-29, "keep S7's wording, or take the Pin from Name?"): S7's wording kept; `ddfa2b2` shows the Pin from Photo and asks "Also free:" again after `E_PROFILE_02`, as S7 and S8 say;
  - QF-05's (2026-12-29, the `ddfa2b2` run): the report this fulfilment acts on.
