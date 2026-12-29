---
id: S-01
type: story
module: identity
feature: account
status: verified
scope: feature
screens: [s68]
approvedBy: "Omar Fostok"
approvedAt: 2026-11-09
owner: "Omar Fostok"
related: ["ND-20 Whether an unverified new address may sign in", "D-20 The changed address still signs in, the words are corrected", "B-01 An unverified changed email still signs in", "FD-04 Account Frontend Delivery", "QF-04 Account QA Frontend", "F-07 Profiles & Pin Name", "D-41 Discover searches people by part of their Pin name", "S-42 Discover Hub & Search Story"]
created: 2026-10-18
updated: 2026-12-29
tags: [story, story/verified, module/identity, layer/business]
---

# Account · User Story

> ⚠ Affected by [[FD-04 Account Frontend Delivery]] (2026-12-27): the 404 E_USER_01 decision of the flag below is now built: on social_pin main 036ce8e a 404 E_USER_01 on any authenticated route ends the session as deleted (S4); 'not built yet' there is out of date. For /pm

> ⚠ Affected by [[FD-04 Account Frontend Delivery]] (2026-12-27): S7 shipped on social_pin main db62e4d: the find-me switch on Privacy (PATCH /users/me findableByPinName); its 'Not available yet' line is out of date. Also decided 2026-12-27 by Omar Fostok: a 404 E_USER_01 from any authenticated route ends the session (not built yet). For /pm

> ⚠ Affected by [[BD-01 Account Backend Delivery]] (2026-11-09): S4 says deleting an account makes every Ring, projection and session go; DELETE /users/me (backend local main ebdca36) ends the sessions and, since D-25, the connections, requests and blocks, but leaves the account's Rings, memberships and badge codes untouched: a badge code issued before the deletion still opens the card (GET /views/qr/:token) until it expires. Written down as a gap in BD-01 and BD-18; nothing decided

**Feature:** [[F-01 Account]] · **Status:** Fulfilled 2026-12-29 on Omar Fostok's word: [[QB-04 Account QA Backend|QB-04]] and [[QF-04 Account QA Frontend|QF-04]] passing (QF-04 on social_pin 1919857, S7 and the S4 404 rows AC-41 to AC-48 included), nothing pending or unmet, no bug open on F-01 (approved 2026-11-09 by Omar Fostok; first fulfilled 2026-11-09, back to approved 2026-12-27 for S7 and the S4 404 rows) · **Frontend Requirements:** [[FR-01 Account Frontend Requirements]] · **Backend Integration:** [[BI-01 Account Backend Integration]]

A signed-in person opens Me to check which email and phone their account is on, to change one of them, and, rarely, to leave. The account is the thin layer under the profile: it holds the sign-in identity, the verified state of each destination and the Free / Pro type. Everything that describes the person (name, photo, bio) lives on the profile and on Ring projections, so the Me header is composed from three sources, never fetched from one.

## Persona

A personal user on the Me tab ([[Wireframe Brief#Account, subscription & settings|§12]]), between networking moments: they changed phone number, they want to know whether their email is verified, or they decided to delete the account. They are the owner of this data; nobody else ever reaches it, because there is no `GET /users/:id`.

## Stories

### S1 · Open Me / Account ([[Screen Index#s68|s68]])

**As a** signed-in user **I want** to see who I am signed in as **so that** I can trust that the account, the Pin name and the Pro state shown are mine.

Acceptance criteria:
- [ ] **Me is slim.** The header shows:
  - the default profile's full name and `!pinName`, with the headline under the handle, or "Add a headline" when there is none;
  - the profile photo, or initials when there is none;
  - a plan pill: "Pro" when `accountType` is `PRO`, or "Free · Upgrade" on Free (Upgrade leads to s70, which has no backend yet);
  - three tiles: **Rings**, **Connections** and **Photos**.

  It is composed from `GET /profiles` (`data[0]`), the Rings and the counts; `GET /users/me` carries no name and no photo.
- [ ] The header card opens the profile editor ([[S-14 Profiles & Pin Name Story|Profiles & Pin Name · S3]], [[F-07 Profiles & Pin Name]]).
- [ ] Under the header: **YOUR THINGS** (Interests, Companies, …) and **SETTINGS**. Settings holds two rows:
  - **"Account & sign-in"** ("Email, phone, devices", with "{count} to verify" when a destination is unverified) opens its own screen: email and phone (HOW YOU SIGN IN, "A code goes to this email or phone each time you sign in. No password."), the plan (PLAN), My devices, "Sign out of all devices", and Delete account (S2–S4).
  - **"Privacy"** ("Private fields, blocked people") opens its own screen: the private fields (S5), View as for each Ring ("See it as each Ring does"), Blocked people ("They can't see or find you"), and under **PEOPLE** the switch "Let people find me by Pin name" (S7).
- [ ] Email and phone each show a verified / unverified chip, derived from `emailVerifiedAt` / `phoneVerifiedAt` (`null` = unverified).
- [ ] There is no "Manage account" row and no password: sign-in is by code ([[ND-01 Passwordless login]]). Personal info is in the profile editor.
- [ ] The screen refetches on app resume and after any 401 recovery.
- [ ] No code or token is ever rendered or logged; there is no password to show.

### S2 · Change the email ([[Screen Index#s68|s68]])

**As a** user **I want** to replace my sign-in email **so that** codes and the login go to the address I use.

Acceptance criteria:
- [ ] Edit in a sheet from the Email row (one field, Save and Cancel) with client-side email validation; the value is sent lower-cased and trimmed to `PATCH /users/me { email }`.
- [ ] On 200 the row re-renders from the response with the email marked **unverified**. The copy says only that confirming a new address is not in the app yet; it does **not** promise a verification email, and it does **not** say the address must be verified before it can be used to sign in — the new address signs in straight away, unverified, and that is the behaviour the product accepts for now ([[D-20 The changed address still signs in, the words are corrected]]).
- [ ] 409 reads "This email is already on another account", inline, field kept focused.
- [ ] Cancel restores the previous value without a request.

### S3 · Change the phone ([[Screen Index#s68|s68]])

**As a** user **I want** to replace my phone number **so that** SMS codes reach the device I carry.

Acceptance criteria:
- [ ] The same sheet from the Phone row: country-code selector plus number, formatted to E.164 before `PATCH /users/me { phone }`.
- [ ] On 200 the phone shows as unverified, with the same copy as S2.
- [ ] 409 reads "This number is already on another account".
- [ ] Clearing a destination is not offered: the account keeps at least one way to sign in.

### S4 · Delete the account ([[Screen Index#s68|s68]])

**As a** user **I want** to delete my account **so that** my Rings stop resolving and my email and phone are released.

Acceptance criteria:
- [ ] A destructive action behind a confirmation sheet that names the consequence: every Ring, projection and session goes away; the email and phone become free to sign up again.
- [ ] On 200 the token store is cleared and the app returns to Welcome (s01) with no back navigation into the signed-in shell.
- [ ] A later 404 from `GET /users/me` (deleted elsewhere) is treated as a sign-out, not as an error toast.

### S5 · Privacy defaults row ([[Screen Index#s68|s68]])

**As a** user **I want** Me to remind me that birthdate, gender and marital status are shared per Ring **so that** I do not look for a global switch that does not exist.

Acceptance criteria:
- [ ] The rows are on the Privacy screen, under PRIVATE FIELDS, reached from Me › Privacy (S1).
- [ ] The row shows whether each sensitive value is set on the profile (from `GET /profiles`), never whether it is "public".
- [ ] Tapping a row opens a picker for that one value (a date picker for the birthdate, a sheet of the API's values for gender and marital status) and saves it with `PATCH /profiles/:id`; under each row's title, which of your Rings show it, or "Hidden from all Rings". The full profile is edited in the profile editor ([[S-14 Profiles & Pin Name Story]]); the per-Ring opt-in lives on each Ring's "what it shows" screen ([[S-17 Ring Projection Story]]).

### S6 · Lose access while signed in (journey, no prototype screen)

**As a** user whose account was suspended **I want** the app to sign me out cleanly **so that** I am not left on screens that fail one by one.

Acceptance criteria:
- [ ] A 401 `E_AUTH_03` on any call is treated as a sign-out state; no refresh is attempted.
- [ ] The sign-out screen says the account is not active and offers a support contact, not a retry loop.

### S7 · "Let people find me by Pin name" (Me › Privacy, [[Screen Index#s68|s68]])

**As a** user **I want** to choose whether people who aren't in my Rings can find me by my Pin name in Discover **so that** I decide who can reach me ([[D-41 Discover searches people by part of their Pin name|D-41]], [[S-42 Discover Hub & Search Story|Discover · S5]]).

Acceptance criteria:
- [ ] On the Privacy screen, under **PEOPLE**, a switch "Let people find me by Pin name", **on by default**.
- [ ] Under it, what a stranger sees: my name and photo and a Connect button, and my Core Ring too unless I turn off 'Strangers can see my Core Ring' ([[D-62 Signed-in people may open a stranger's Core Ring|D-62]]).
- [ ] **Off:** only people already in my Rings find me in Discover, and I disappear from new searches at once. Blocked people never find me, whichever way it is set.
- [ ] Moving the switch saves at once; if the save fails, it goes back and says so.
- [ ] Not available yet: the account has no such setting. The route to read and save it is proposed in [[FR-19 Discover Hub & Search Frontend Requirements|FR-19]] (`findableByPinName` on `GET` / `PATCH /users/me`).

## States and motion the design asks for

- State: verified / unverified per destination; Free / Pro badge; confirmation sheet for delete.
- State: linked accounts, devices and subscription rows (§12) are placeholders until their features ship; render them as "coming soon", never as empty errors.
- Motion: the Me tab arrives through the tab bar's shared cross-fade ([[D-40 The bell count, the tab cross-fade and Go Pro coming soon stay]]); nothing screen-specific. Respect reduced motion.

## Rules the backend already enforces

- `GET /users/me` reads through a narrow select of the `users` row; there is no password column since 2026-10-15 ([[ND-01 Passwordless login]]).
- `PATCH /users/me` normalises (email lower-cased and trimmed, phone to E.164), checks uniqueness (409 `E_USER_02` / `E_USER_03`) and clears the matching `…VerifiedAt`, so the destination reads as unverified. The cleared flag is **not** a gate: `POST /auth/login` and `POST /auth/login/verify` accept the changed address at once ([[B-01 An unverified changed email still signs in]], accepted by [[D-20 The changed address still signs in, the words are corrected]]).
- `DELETE /users/me` is a soft delete: the row stays (meetings, orders and audit logs reference it), the unique email and phone are released, every refresh token is revoked.
- There is no `GET /users/:id` and no user search today. Another person is reachable only through a Ring projection. The Discover search by part of a Pin name ([[D-41 Discover searches people by part of their Pin name|D-41]]) is not built yet; it will show strangers only the account name and photo (S7).

## Open questions

- No decision blocks this feature. Re-verifying a changed email or phone has no dedicated route; it is recorded in [[F-01 Account#Gaps]] and is not a part of this story yet.
- Whether an unverified new address may sign in was answered **for now**, not for good: [[D-20 The changed address still signs in, the words are corrected]] leaves the gate out while `POST /auth/login` still returns `devCode`, and asks for the question again when [[S-78 Code Delivery Story|Code Delivery · S8]] lands. S2's and S3's copy changes back with it.
- The connection count and linked accounts on s68 belong to [[F-03 Counts]] and [[F-38 Linked Accounts (OAuth)]].

## Log

- 2026-11-12 · `tickets/pm/M-01-identity/F-01-account/S-01-app-778d9b4` · S1 Me made slim: a header with the plan pill, the headline and three tiles (Rings, Connections, Photos); "Account & sign-in" holds email, phone, plan, My devices, sign out of all devices and Delete; "Privacy" holds the private fields, View as and Blocked people; S5 moved onto the Privacy screen; motion is the tab cross-fade (D-40). Decided by Omar Fostok 2026-11-11, app 778d9b4. Status kept: this records what shipped
- 2026-11-12 · flagged [[FD-04 Account Frontend Delivery]] and [[FR-01 Account Frontend Requirements]]: the slim Me layout (S1, S5)
- 2026-11-17 · `tickets/pm/M-04-discovery/F-19-discover-hub/S-42-open-questions` · S7 added: "Let people find me by Pin name" under PEOPLE on the Privacy screen, on by default, with what a stranger sees; off, only people in my Rings find me, at once (D-41, decided by Omar Fostok 2026-11-17; S-42 Q3). S1's Privacy line and "no user search" brought to it. New scope on a fulfilled story; status kept until Omar Fostok says. Cleared the D-41 and S-42 flags
- 2026-12-27 · `docs/qa/M-01-identity/F-01-account/QF-04-s7-s4-rows` · moved from verified back to approved on Omar Fostok's word: S7 (new scope since 2026-11-17) and the S4 404 on any route are not fully checked; QF-04's run on social_pin 036ce8e left AC-42 and AC-45 to AC-48 not run (pending). approvedBy / approvedAt kept (2026-11-09). The two FD-04 flags of 2026-12-27 stay for the S7 and S4 update · `/pm`
- 2026-12-29 · `tickets/pm/M-01-identity/F-01-account/S-01-s7-d62` · S7's second criterion follows [[D-62 Signed-in people may open a stranger's Core Ring|D-62]] (decided by Omar Fostok 2026-12-21), on Omar Fostok's word: a stranger sees my name and photo and a Connect button, and my Core Ring too unless I turn off 'Strangers can see my Core Ring'; "only … never anything I share in my Rings" removed. Status kept (approved). Flagged [[QF-04 Account QA Frontend]] to re-check AC-42 · `/pm`
- 2026-12-29 · flagged [[QF-04 Account QA Frontend]]: S7's second criterion now follows D-62: under the find-me switch, a stranger sees my name and photo and a Connect button, and my Core Ring too unless I turn off 'Strangers can see my Core Ring'. Re-check AC-42 against the new words; its unmet line was written against the old ones. For /qa
- 2026-12-29 · `tickets/pm/M-01-identity/F-01-account/S-01-fulfil` · fulfilled (verified) on Omar Fostok's word: QB-04 passing; QF-04 passing on social_pin main 1919857 (AC-42 re-checked against S7's new words, the Patrol case and the screen); both with nothing pending or unmet; no bug open on F-01. The two FD-04 flags of 2026-12-27 (S7's 'Not available yet' line, the S4 404 rule) still stand for a later edit · `/pm`
