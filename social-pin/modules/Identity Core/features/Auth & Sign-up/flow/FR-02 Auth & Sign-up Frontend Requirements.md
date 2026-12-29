---
id: FR-02
type: frontend-requirements
module: identity
feature: auth
status: approved
scope: feature
screens: [s01, s02, s06, s08, s68, s75]
approvedBy: "khaled"
approvedAt: 2026-11-05
owner: "Omar Fostok"
depends: []
affects: []
related: ["ND-01 Passwordless login", "D-06 Yearly rename, old name freed, case-insensitive", "FR-05 Onboarding Imports Frontend Requirements", "FR-07 Profiles & Pin Name Frontend Requirements", "FR-37 Interests Frontend Requirements", "F-11 Rings", "S-14 Profiles & Pin Name Story", "S-87 Error Contract Story", "S-08 Onboarding Imports Story", "S-18 Rings Story", "S-92 Interests Story", "POST /files", "PATCH /profiles/:id"]
created: 2026-10-18
updated: 2026-12-29
tags: [frontend-requirements, frontend-requirements/approved, module/identity, layer/frontend]
---

# Auth & Sign-up · Frontend Requirements

**Feature:** [[F-02 Auth & Sign-up]] · **Status:** Approved (accepted by the backend 2026-11-05; S7 and S8 added 2026-12-29 with no new endpoint, every row ✅) · **Story:** [[S-02 Auth & Sign-up Story]] · **Backend Integration:** [[BI-02 Auth & Sign-up Backend Integration]]

What the client needs from the backend for the welcome, code, Pin-name and session screens, and whether each need is met today, checked against the client's sign-up as built (2026-10-26; the one-question-per-step order and the Pin moment of [[S-02 Auth & Sign-up Story|S7 and S8]] since 2026-12-29). Everything this feature asks for exists; the one thing missing is the delivery of the code itself, which the backend papers over with `devCode` for now. Passwordless since 2026-10-15 ([[ND-01 Passwordless login]]); the client-side migration is in [[Frontend Passwordless Migration]].

## The sign-up flow in the client

The design's sign-up is longer than this feature's screens. Since [[S-02 Auth & Sign-up Story|S7]] it asks one thing per step, counted "Step {n} of 9" after Verify. Each step, and the note that asks for what it needs:

| # | Step | Calls | Asked for in |
|---|---|---|---|
| — | [[Screen Index#s01|s01]] Welcome | `POST /auth/sign-up`, or `POST /auth/login` for an existing address | this note |
| — | [[Screen Index#s02|s02]] Verify | `POST /auth/verify-code` (sign-up) · `POST /auth/login/verify` (sign-in) · `POST /auth/request-code` | this note |
| 1 | [[Screen Index#s03|s03]] How to fill your profile → an import or *Type it myself* | none yet | [[FR-05 Onboarding Imports Frontend Requirements]] ([[S-08 Onboarding Imports Story|Onboarding Imports · S9]]) |
| 2 | Name: "What's your name?", required | none: kept on the phone for step 3 | this note (S7) |
| 3 | [[Screen Index#s06|s06]] Pin name: "Choose your Pin name", **Create my Pin** | `GET /profiles/pin-name/:pinName/availability` · `POST /auth/complete-registration` (creates the account) | this note (S3, S7) |
| — | Your Pin has been created (the Pin moment, no counter) | the same `complete-registration`, while it plays | this note (S8) |
| 4–7 | Photo, Job title, Company, City: each skippable | `POST /files` (the photo), then one `PATCH /profiles/:id`; nothing for a field left empty | [[FR-07 Profiles & Pin Name Frontend Requirements]] ([[S-14 Profiles & Pin Name Story|Profiles & Pin Name · S9]]) |
| 8 | [[Screen Index#s07|s07]] Interests | none yet | [[FR-37 Interests Frontend Requirements]] ([[S-92 Interests Story|Interests · S1]]) |
| 9 | First Ring: Work or Personal, one tap, or Later | `POST /rings` | [[F-11 Rings]] ([[S-18 Rings Story|Rings · S1]]) |
| — | You're all set | none | [[F-11 Rings]] ([[S-18 Rings Story|Rings · S1]]) |

Nothing before **Create my Pin** writes to the server. The View-as teaser ([[Screen Index#s10|s10]]) is no longer part of sign-up; it stays on each Ring ([[F-12 View As & Pin Views]]). Birth date and the second contact are not asked at sign-up (S7). Sign-in is Welcome and Verify only, then Home.

## Per screen

### [[Screen Index#s01|s01]] Welcome

- One input with an **Email / Phone** switch; a phone is sent in E.164 with the country code from a picker.
- One button, "Send me a code", for sign-up and sign-in alike: the client always calls `POST /auth/sign-up` first; an address that already has an account (409 `E_AUTH_01`) is **switched to `POST /auth/login` by the client**, with the same identifier and no extra tap. The person never says which they are doing.
- An unfinished sign-up gets its code re-issued by `sign-up`, with no error.
- "Continue with LinkedIn" starts the LinkedIn import ([[FR-05 Onboarding Imports Frontend Requirements]]); not served yet.
- Source today: `POST /auth/sign-up` → `201 { destination, channel, expiresAt, devCode }`, 409 `E_AUTH_01`, 400 `E_AUTH_07`. `POST /auth/login { identifier }` → the same challenge shape (no `devCode` for an unknown identifier).

### [[Screen Index#s02|s02]] Verify

- One screen for both codes: sign-up (with the step bar) and sign-in (no step bar); only the submit endpoint and the resend `purpose` differ.
- Six boxes, numeric keyboard, auto-advance. Resend is offered after 60 s (so a double tap can't burn the code on its way); whether the code still works comes from `expiresAt`, and the boxes lock when it passes.
- The sentence under the title says "It expires in 10 minutes" as fixed copy; the expired *state* follows `expiresAt`.
- A wrong code shakes and empties the boxes; five wrong tries lock them until "Send a new code".
- Sign-in: a wrong code shows only "wrong or expired" (the client asks for a sign-in code only after `sign-up` said the account exists, so "sign up instead" never applies). A refused account (403 `E_AUTH_03`) shows "This account isn't active" with **Start sign-up again**.
- `devCode` fills the boxes in debug and staging builds only; never kept beyond this screen.
- Source today: `POST /auth/verify-code { destination, code, purpose: "SIGN_UP" }` → onboarding token; `POST /auth/login/verify { identifier, code }` → session; `POST /auth/request-code { destination, purpose: "SIGN_UP" | "LOGIN" }`.

### Name (step 2 of 9, S7)

- "What's your name?" · "This is the name people will see." · FULL NAME, required, up to 120 characters · **Continue**. A name imported on step 1 is already in the field.
- No call: the name stays on the phone and goes as `fullName` with the handle on step 3.

### [[Screen Index#s06|s06]] Pin name (step 3 of 9; it was *Claim your Pin*)

- "Choose your Pin name" · "People type or scan it to find you. You can change it once a year." · the field, its availability line and the "Also free:" chips · **Create my Pin**.
- The handle only: the full name is collected **before**, on the Name step (S7), and is required there; it reaches the backend as `fullName` in `complete-registration`.
- The `!` is a prefix, never sent; 3–30 letters, digits, `.`, `_`, checked on the client first; availability is asked 300 ms after typing stops.
- **Suggestions are built on the client** from the person's own name and shown as chips, as [[D-06 Yearly rename, old name freed, case-insensitive]] decided; no endpoint needed. Capitals don't matter: the backend already compares names lower-cased.
- The copy "You can change it once a year." is enforced by [[S-14 Profiles & Pin Name Story|Profiles & Pin Name · S12–S13]], not yet.
- This is where the account is created: the onboarding token is dropped once `complete-registration` returns and the steps before can't be gone back to.
- An expired onboarding token sends a new code and goes back to Verify, keeping what was typed; 409 `E_AUTH_08` (already registered) asks for a sign-in code instead.
- Source today: `GET /profiles/pin-name/:pinName/availability` (public) → `{ pinName, available }`; `POST /auth/complete-registration { onboardingToken, pinName, fullName? }` → session, 409 `E_AUTH_08` / `E_PROFILE_02`.

### Your Pin has been created (the Pin moment, S8)

- **Create my Pin** starts the moment and sends `complete-registration` while it plays (about 4 seconds): the tags of the name, `!pinname` and the address signed up with (the phone when by phone, the email when by email) drift in, sparks, the core lights with the initials, three rings form, `!pinname` types out.
- No step counter and no back while it plays. A slow server keeps the sparks turning until the answer comes; the moment never ends before the account exists.
- It settles on "Your Pin has been created" · "!{pinname} is yours. It's the centre of your account: everything you add is saved to it, and you choose who sees what." · **Continue** → Photo. The steps before can no longer be gone back to.
- A failure scatters the sparks and goes back to Pin name with the reason: 409 `E_PROFILE_02` (focus on the field, "Also free:" asked again); 400 `E_AUTH_05` (the onboarding token's 15 minutes are over: a new code, back to Verify, what was typed kept); 409 `E_AUTH_08` (sign in instead). No account is half made.
- Reduce Motion shows the final state at once, with the same words and Continue.
- From here the Pin, with a ring filling a ninth per step, sits at the top of every step; each answer goes into it.
- Source today: the `complete-registration` call above; no other route.

### Photo, Job title, Company, City (steps 4–7 of 9, S7)

- One question each, with the S7 copy; each can be skipped; Continue once something is typed or picked. A value imported on step 1 is already in its field.
- Sent after registration, as *Profile basics* was: `POST /files` for the photo, then `PATCH /profiles/:id` (`headline` for the job title, `company`, `location`); a field left empty is not sent. A failure never undoes the account: the values stay on the phone and are sent again.
- Source today: `POST /files`, `PATCH /profiles/:id` ([[FR-07 Profiles & Pin Name Frontend Requirements]]).

### First Ring and You're all set (step 9 and the end)

- The default Ring already exists, created in the same transaction as the account. Step 9 makes a first Ring of the person's own (Work or Personal, one tap, or Later), then **You're all set**; both are asked for under [[F-11 Rings]] ([[S-18 Rings Story|Rings · S1]]).
- Source today: `POST /rings` ([[BI-08 Rings Backend Integration]]).

### [[Screen Index#s68|s68]] Me · [[Screen Index#s75|s75]] My devices

- **Sign out** is on Me (s68): the refresh token to `POST /auth/logout`, then everything kept for the person is cleared.
- **Sign out everywhere** is on My devices (s75): the access token to `POST /auth/logout-everywhere`, then the same local clear.
- Session renewal is silent: one `POST /auth/refresh` at a time; parallel 401s wait for it and are replayed once.
- No change-password entry anywhere.

## Endpoints required

| Need | Endpoint | Available | Task / decision |
|---|---|---|---|
| Start sign-up with email or phone | `POST /auth/sign-up` | ✅ | — |
| Verify the sign-up code → onboarding token | `POST /auth/verify-code` | ✅ | — |
| Check a Pin name | `GET /profiles/pin-name/:pinName/availability` | ✅ | — |
| Finish registration (pin name, full name) → session | `POST /auth/complete-registration` | ✅ | — |
| Start sign-in with email or phone → code issued | `POST /auth/login` | ✅ | — |
| Verify the sign-in code → session | `POST /auth/login/verify` | ✅ | — |
| Resend a code in either flow | `POST /auth/request-code` (`SIGN_UP` / `LOGIN`) | ✅ | — |
| Rotate the session | `POST /auth/refresh` | ✅ | — |
| Sign out this device / everywhere | `POST /auth/logout`, `POST /auth/logout-everywhere` | ✅ | — |
| The default Ring after registration | `GET /rings` | ✅ | — (listed under [[F-11 Rings]]) |
| Suggested handles on s06 | — (client, from the person's own name) | ✅ | — ([[D-06 Yearly rename, old name freed, case-insensitive]]) |
| The once-a-year rename limit | — | ❌ | [[S-14 Profiles & Pin Name Story|Profiles & Pin Name · S12–S13]] |
| The code actually delivered by email | — | ❌ | [[S-78 Code Delivery Story|Code Delivery · S6]] |
| The code actually delivered by SMS | — | ❌ | [[S-78 Code Delivery Story|Code Delivery · S7]] |
| `devCode` removed from every challenge | — | ❌ | [[S-78 Code Delivery Story|Code Delivery · S8]] |
| Register the device on sign-in (s75) | — | ❌ | [[S-82 Devices & NFC Story|Devices & NFC · S6]] |
| Sign in with LinkedIn | — | ❌ | [[S-94 Linked Accounts (OAuth) Story|Linked Accounts (OAuth) · S7]] |
| Stable `ErrorCode` on the error body | — | ❌ | [[S-87 Error Contract Story|Error Contract · S4–S8]] |

The import steps, *Profile basics*' work fields and Interests are asked for in their own notes (see *The sign-up flow in the client*).

Removed on 2026-10-15 and not coming back: `POST /auth/reset-password`, `POST /auth/change-password`, the `PASSWORD_RESET` purpose, the `password` field on `complete-registration` and `login`.

## Behaviour expectations

- **Sign-up first, sign-in on 409.** One button; the client decides the flow from the answer, never asks the person.
- **One code screen for both flows.** Same boxes, same resend, same expiry handling.
- **Expiry is server-driven.** The expired state and the lock come from `expiresAt`; a resend replaces the previous code. Resend waits 60 s on the client.
- **`devCode` is transitional.** Pre-fill when present, in debug and staging builds only; never require it, never persist it, never infer account existence from it.
- **Refresh is serialised.** One in-flight refresh; 401 callers wait and retry once; a refused refresh (401 `E_AUTH_04`) ends the session: Welcome with "Your session has expired. Please sign in again."
- **The identifier is sent byte-identical** to `login` and `login/verify`.
- **Caching keys.** The session pair per device (secure storage); the onboarding token in memory only, dropped after `complete-registration`.
- **Nothing is written before Create my Pin** (S7): Name and Pin name stay on the phone until `complete-registration`.
- **Resume once** (S7): when the app closes after the Pin is created, the step left and what was typed are kept on the phone; the next launch opens sign-up there **once**; closed again, or past the last step, it opens Home. What was typed is sent, as above.

## Error states the UI must handle

| Status | ErrorCode | Show |
|---|---|---|
| 400 | `E_AUTH_07` | form validation: email or phone, exactly one (the client never sends neither) |
| 409 | `E_AUTH_01` | nothing: the client asks for a sign-in code with the same address |
| 400 | `E_AUTH_05` | "That code is wrong or has expired."; boxes shake and empty |
| 429 | `E_AUTH_06` | boxes locked, "Send a new code" |
| 403 | `E_AUTH_03` | on `login/verify`: "This account isn't active" + Start sign-up again |
| 401 | `E_AUTH_03` | on any other call: signed out to Welcome with "This account can't sign in right now…" (lights up with [[S-87 Error Contract Story|Error Contract · S4–S8]]; until then the refused refresh ends the session) |
| 400 | `E_AUTH_05` | on `complete-registration` (the Pin moment): the sparks scatter, a new code is sent, Verify, what was typed kept |
| 409 | `E_AUTH_08` | "Sign-up already completed": the sparks scatter, a sign-in code is sent instead |
| 409 | `E_PROFILE_02` | the sparks scatter, back to Pin name: "That Pin name was just taken", focus on the field, "Also free:" asked again |
| 401 | `E_AUTH_04` | Welcome, "Your session has expired. Please sign in again." |

`E_AUTH_02` and `E_USER_04` are retired and never returned. Until [[S-87 Error Contract Story|Error Contract · S4–S8]] ships the body carries no `ErrorCode`; the client branches on status and endpoint.

## Blocked by

- Nothing for the flows above. [[S-78 Code Delivery Story|Code Delivery · S6]] / [[S-78 Code Delivery Story|Code Delivery · S7]] decide when `devCode` can go ([[S-78 Code Delivery Story|Code Delivery · S8]]).
- The rename limit on s06 waits on [[S-14 Profiles & Pin Name Story|Profiles & Pin Name · S12–S13]].

## Log

- 2026-11-15 · s06 availability debounce corrected to 300 ms, as the app has asked it since `f9c19e3` ([[FD-05 Auth & Sign-up Frontend Delivery]]); no endpoint changed
- 2026-12-29 · `tickets/frontend/M-01-identity/F-02-auth/FR-02-s7-s8` · [[S-02 Auth & Sign-up Story|S-02 S7 and S8]]: the sign-up flow table in the one-question-per-step order (Step n of 9, Name before Pin name, Photo to City skippable, View As out); new sections Name, Pin name, the Pin moment, Photo to City, First Ring and You're all set; behaviour (nothing written before Create my Pin, resume once); the moment's three failures in the error table. No new endpoint, every row ✅, so the list stays approved. The S-02 flag of 2026-12-21 cleared
