---
id: FD-04
type: frontend-delivery
module: identity
feature: account
status: done
scope: feature
deployedTo: []
screens: [s68, s70, s75]
owner: "Omar Fostok"
depends: []
affects: []
related: ["FR-01 Account Frontend Requirements", "F-07 Profiles & Pin Name", "S-06 Files Upload Story", "S-03 Counts Story", "S-94 Linked Accounts (OAuth) Story", "S-82 Devices & NFC Story", "S-71 Subscription (Free vs Pro) Story", "S-87 Error Contract Story"]
pending: []
created: 2026-10-26
updated: 2026-12-27
tags: [frontend-delivery, frontend-delivery/done, module/identity, layer/frontend]
---

# ✅ Account · Frontend Delivery

> ⚠ Affected by [[QF-04 Account QA Frontend]] (2026-12-29): AC-42 passes on social_pin main 1919857 against S7's new words (D-62): the find-me text and the 'Strangers can see my Core Ring' row under it; QF-04's unmet line cleared. Your AC-42 flag of 2026-12-27 and the copy deviation can be closed. For /frontend

> ⚠ Affected by [[QF-04 Account QA Frontend]] (2026-12-27): AC-42 on social_pin 1b49032: the text under the find-me switch ('People who aren't connected with you see your name and photo in Discover, and can send a request. Off: only people in your Rings find you.') lacks S7's 'only' name and photo and 'never anything I share in my Rings'; QF-04 has it in unmet. Change the text, or the PM changes S7; then /qa re-runs AC-42 (/frontend)

**Feature:** [[F-01 Account]] · **Status:** Done · **Built from:** [[BI-01 Account Backend Integration]] · **Against:** [[S-01 Account Story]] · **Requirements:** [[FR-01 Account Frontend Requirements]] · **QA:** [[QF-04 Account QA Frontend]]

What the client shipped for the account section of Me, on `social_pin` `main` @ `47ce960` (s68 in `99b97e7`, the account kept current and the sign-out states in `e032a48`, the Privacy rows in `47ce960`; delete in `461958f`, the header in `a58e6b8`), and on branch `rings/F-11/honest-rings` @ `f462a28`, on `main` since 2026-11-24 at `866240a`, the Me cleanup of 2026-11-05 (initials in `a1c14b1`, no made-up values in `98357f1` and `3064c9d`, Manage account removed in `fbb07c0`, messages inside the tabs in `f462a28`). The QA checklist is AC-01…AC-19, DA-01…DA-08 and RP-12 / RP-13 in the client's `docs/TEST_CASES_2026-10-18.md`.

## Screens shipped

| Screen | State | Note |
|---|---|---|
| [[Screen Index#s68\|s68]] Me | 🟡 | **Slim Me** (`776e6ca`; the pill and the card's loading state `c1f152c`). Title row with a plan pill from `accountType`: "Pro", or "Free · Upgrade" which opens s70. The profile card (name, `!pinName`, the headline under the handle or "Add a headline") opens the profile editor; three count tiles under it, **Rings** (→ the Rings tab), **Connections** (→ Contacts), **Photos** (→ Photo library), each a real count or a dash before it loads. **YOUR THINGS**: Saved scans (new, the count of cards kept on this phone, → Saved scans), Interests, Companies ("Yours and your business account"). **SETTINGS**: *Account & sign-in* ("Email, phone, devices", or "N to verify" while an email or phone is unverified), *Privacy* ("Private fields, blocked people"), Notifications, Language, Help & support. The Linked accounts, Business account and Photo library rows are gone from Me (Photo library is the Photos tile; the business account is under Companies). Language and Help & support work as on 2026-11-09 (`dde0533`). |
| Account & sign-in | 🟡 | New screen behind Me (`776e6ca`): ACCOUNT (email, phone, verified chips, change in a sheet as before), PLAN (the plan card, → s70), My devices (s75, with Sign out of all devices), Delete account ("Asks first, and says what goes with it."). |
| Privacy | 🟡 | New screen behind Me (`776e6ca`): WHAT EACH RING SHOWS (the private fields: birthdate, gender, marital status, which Rings show each, set from the row; the switches simplified in `5cb24ae`), View as (→ View as), Blocked people (→ Blocked people, moved here from Connections). **PEOPLE: Let people find me by Pin name** ([[S-01 Account Story|Account · S7]], `db62e4d`): a switch, on when never set, read from the account's `findableByPinName`; under it "People who aren't connected with you see your name and photo in Discover, and can send a request. Off: only people in your Rings find you." It moves at once and saves; a failed save puts it back with "Couldn't save that. Try again." |
| [[Screen Index#s70\|s70]] Subscription | 🟡 | Free and Pro side by side, the one you are on marked *Current plan* from your account's `accountType` (none marked until the account loads); on Pro there is nothing to buy. Go Pro says Coming soon and charges nothing (`dde0533`): no purchase API yet ([[S-71 Subscription (Free vs Pro) Story\|Subscription (Free vs Pro) · S6]]). |
| [[Screen Index#s75\|s75]] My devices | 🟡 | Sign out of all devices works (`POST /auth/logout-everywhere`, every session, this one included). The device list, the NFC card and the two security rows say Coming soon and open nothing (`dde0533`): no API yet ([[S-82 Devices & NFC Story\|Devices & NFC · S6]]); the sample device list went. |

## Calls made

| Endpoint | Where | Notes (retries, cache keys, optimistic updates) |
|---|---|---|
| `GET /users/me` | startup; Me, the first time it is built; every return to the foreground; after a token refresh | Saved on the phone after every success (secure storage) and held in one app-wide holder; startup shows the saved copy first and waits 10 s for the server. Triggers that coincide make one request. A refresh that fails keeps what is there; a 404 (`E_USER_01`, or the bare status until [[S-87 Error Contract Story|Error Contract · S4–S8]]) ends the session, at startup too. A fresh answer saying `SUSPENDED` or `DELETED` ends it as well (`0aaca9e`, B-24). |
| any authenticated call | network layer | A 401 carrying `E_AUTH_03` ends the session without a refresh (the API sends it, `/auth/refresh` included, since backend `8997be1`). **A 404 `E_USER_01` from any authenticated route ends the session** (decided 2026-12-27 by Omar Fostok, the question B-02 left here: option B): the auth guard answers it for a deleted account on every route, so `CoreTokenInterceptor` ends the session as deleted on the first call that hears it, without a refresh, with the deleted-account message on Welcome, rather than waiting for the next `GET /users/me`. Only with the code: a bare 404, or a 404 with another code (`E_RING_01`), is a missing Ring, card or page and stays the caller's. On `main` @ `036ce8e` (2026-12-27, [[S-01 Account Story|Account · S4]]): `core_token_interceptor.dart`, `token_manager.dart`, two tests in `token_refresh_test.dart` (a 404 with `E_USER_01` ends the session as deleted without a refresh; a bare 404 or another code keeps it). |
| `PATCH /users/me` `{ findableByPinName }` | Privacy, the find-me switch | Optimistic: the held account takes the new value at once, the switch waits while the save is in flight, and the response replaces the held and saved account; a failure restores the old value. The same value again → no request. Opening Privacy asks `GET /users/me` again so a change made on another phone shows (`db62e4d`). |
| `PATCH /users/me` | s68, the change email / phone sheet | Sends only the changed key: email trimmed and lower-cased, phone in E.164 from the country picker. Unchanged value → no request. The response replaces the held and saved account. Not optimistic: one request at a time behind the loader. |
| `DELETE /users/me` | s68, Delete account | Behind a confirmation sheet. On 200 the token store and every cache are cleared and Welcome replaces the whole stack; `POST /auth/logout` is not called. A failure keeps the session. |
| `GET /profiles` | Me header and PRIVACY group | `data[0]`: full name and Pin name, birthdate, gender, marital status ([[F-07 Profiles & Pin Name]]). |
| `PATCH /profiles/:id` | s68 PRIVACY rows | One field per request: `birthdate` as a calendar date (`2001-04-09`), `gender` or `maritalStatus` as the API's value. The same value again → no request. The response replaces the held and saved profile. Sets the value only: no Ring's `show*` changes. |

## State kept on the client

- The account: one holder for the app's lifetime plus a saved copy on the phone; both cleared the moment the session ends, whatever ended it (sign-out, delete, a refresh that fails).
- Why a session ended (session over, account suspended, account deleted) decides the one message shown on Welcome: "Your session has expired…", "This account can't sign in right now. Contact support…", or "Your account has been deleted."
- Verified state is never set on the client: the chip reads `emailVerifiedAt` / `phoneVerifiedAt` from the last answer.
- Errors branch on `ErrorCode` (`E_USER_02`, `E_USER_03`), falling back to a bare 409 until [[S-87 Error Contract Story|Error Contract · S4–S8]] ships; `message` is never shown for these.

## Deviations from the story or the integration note

- **Email and phone are edited in a bottom sheet, not inline** (S2, S3). One field with the same input and checks as Welcome; Cancel sends nothing. A taken address shows under the field and the sheet stays open.
- **The unverified copy** says "Confirming a new email or number isn't in the app yet", shown under the ACCOUNT group while anything is unverified. S2 asks for "must be verified before it can be used to sign in"; the backend does not refuse sign-in on an unverified address, so the copy does not claim it.
- **The "saved" message is a pill inside the tab** (`f462a28`): "Email changed." / "Phone number changed." shows above the tab bar, the same frosted pill as the tab bar, besides the row showing the new value as Unverified. The tab scaffold of auto_route 11.2 is not Flutter's, so the shell now shows short messages itself; errors still use the toast.
- **No Manage account row** (`fbb07c0`): email, phone and delete are already on Me; the design's row went.
- **The profile card opens the profile editor** (`776e6ca`; it opened nothing from `fbb07c0` until the editor existed).
- **No sample values** (`98357f1`, `3064c9d`): a row or count with no API behind it shows nothing rather than a made-up number; the card and My Rings show no Ring count until the Rings load.
- **Pro:** the title row's pill reads "Pro", or "Free · Upgrade" (→ s70) on Free (`776e6ca`); the plan card itself moved into Account & sign-in, where it reads "Pro plan" and hides Upgrade.
- **Me is split** (`776e6ca`): the ACCOUNT and PRIVACY groups that sat on Me are now the *Account & sign-in* and *Privacy* screens, one row each on Me ([[S-01 Account Story|Account · S1]] as rewritten 2026-11-12).
- **The not-active state (S6) is Welcome with a message**, not a screen of its own: the same place a suspended account lands at startup, with the support line in the message.
- **The find-me copy (S7)** says what a stranger sees (name and photo, a request) but not S7's "never anything I share in my Rings"; it holds anyway, since Discover shows strangers only the account name and photo.
- **Privacy rows (S5) open a picker for that one field, not the profile editor**: the client has no profile editor screen yet. Birthdate opens a date picker, gender and marital status a sheet of the API's values. Each row also keeps, under its title, which of your Rings show it; it never says "public".

## Not done yet

- Linked accounts (Coming soon) → [[S-94 Linked Accounts (OAuth) Story|Linked Accounts (OAuth) · S7]]; devices, the NFC card and the security rows on s75 (Coming soon) → [[S-82 Devices & NFC Story|Devices & NFC · S6]]; buying Pro on s70 (Go Pro says Coming soon) → [[S-71 Subscription (Free vs Pro) Story|Subscription (Free vs Pro) · S6]].
- Re-verifying a changed email or phone: no backend route and no task yet ([[F-01 Account#Gaps]]).

## Log

- 2026-10-26 · `main` @ `99b97e7` (social_pin) · s68 ACCOUNT group, change email / phone, plan from `accountType`; delete (`461958f`) and header (`a58e6b8`) shipped earlier · flagged nothing
- 2026-10-26 · `main` @ `e032a48` (social_pin) · the account re-read on resume and after a refresh; 404 on `GET /users/me` and 401 `E_AUTH_03` end the session with their own message · flagged nothing
- 2026-10-26 · `main` @ `47ce960` (social_pin) · s68 PRIVACY rows: what's set on the profile, set it from the row (`PATCH /profiles/:id`) · flagged nothing
- 2026-11-05 · `rings/F-11/honest-rings` @ `f462a28` (social_pin, on `main` since 2026-11-24 at `866240a`) · s68: initials in the default Ring's colour (`a1c14b1`); no made-up connections count, Ring count only (`98357f1`); no sample values, Linked accounts Coming soon, Language as in use (`3064c9d`); Manage account removed, the card opens nothing (`fbb07c0`); "Email changed." / "Phone number changed." inside the tab (`f462a28`) · flagged nothing
- 2026-11-09 · app branch `rings/F-11/honest-rings` @ `f9c19e3` (with `dde0533`, `f801aaa`; social_pin, on `main` since 2026-11-24 at `866240a`) · parts: the Me rows with no API say so ([[S-82 Devices & NFC Story|Devices & NFC · S6]], [[S-71 Subscription (Free vs Pro) Story|Subscription (Free vs Pro) · S6]]), Language and Help & support work · screens: s75 My devices (Coming soon rows, sample devices removed, sign out everywhere kept), s70 Subscription (Coming soon, the real plan from `accountType`), s68 Language sheet and Help & support mail to `hello@brain-socket.com` (all `dde0533`) · bugs: none · flagged nothing; the flags above from B-02 and QF-04 are not settled by this work and stay
- 2026-11-15 · `rings/F-11/honest-rings` @ `778d9b4` (with `776e6ca`, `c1f152c`, `5cb24ae`; social_pin, on `main` since 2026-11-24 at `866240a`; dart analyze 0 errors, flutter test 1752 passed) · [[S-01 Account Story|Account · S1, S5]] · s68 slim Me (plan pill, profile card → editor, Rings / Connections / Photos tiles, Saved scans, Account & sign-in and Privacy rows; Linked accounts, Business account and Photo library rows removed); the new Account & sign-in and Privacy screens · flagged nothing; the "profile card opens nothing" point of QF-04's 2026-11-09 flag is settled (it opens the editor), the rest of that flag and the B-02 flags stay
- 2026-12-27 · `main` @ `db62e4d` (social_pin, 2026-11-23) · [[S-01 Account Story|Account · S7]] · Privacy: "Let people find me by Pin name" (`PATCH /users/me { findableByPinName }`). Recorded too: `0aaca9e` (a SUSPENDED or DELETED answer ends the session, B-24 to B-27); the header shows the real photo since `8939d8e`; the not-active message shows on a 401 `E_AUTH_03` mid-session (QF-04 AC-15); the `rings/F-11/honest-rings` work on `main` since 2026-11-24. The 404 `E_USER_01` question decided by Omar Fostok: any authenticated route ends the session (option B), on `main` @ `036ce8e` in `CoreTokenInterceptor`. The S-01, B-02, QF-04 and BI-02 flags cleared · flagged nothing
- 2026-12-27 · flagged [[S-01 Account Story]]: S7 shipped on social_pin main db62e4d: the find-me switch on Privacy (PATCH /users/me findableByPinName); its 'Not available yet' line is out of date. Also decided 2026-12-27 by Omar Fostok: a 404 E_USER_01 from any authenticated route ends the session (not built yet). For /pm
- 2026-12-27 · flagged [[S-01 Account Story]]: the 404 E_USER_01 decision of the flag below is now built: on social_pin main 036ce8e a 404 E_USER_01 on any authenticated route ends the session as deleted (S4); 'not built yet' there is out of date. For /pm
