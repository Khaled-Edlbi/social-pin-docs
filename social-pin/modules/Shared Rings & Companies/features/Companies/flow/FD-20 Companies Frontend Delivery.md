---
id: FD-20
type: frontend-delivery
module: shared-rings
feature: companies
status: done
scope: feature
deployedTo: []
screens: [s68, s72, s73]
owner: "Omar Fostok"
depends: ["BI-21 Companies Backend Integration"]
affects: []
related: ["FR-15 Companies Frontend Requirements", "S-29 Companies Story", "BD-15 Companies Backend Delivery", "BD-16 Delegated Admins Backend Delivery", "FD-15 Ring Invitations & Join Frontend Delivery", "FD-28 Exhibitor Frontend Delivery", "FR-24 Exhibitor Frontend Requirements", "S-31 Delegated Admins Story", "D-16 Files load from signed links that expire in 15 minutes", "D-33 Work email joining waits for real emails and Companies", "D-35 A join code can be shown as a QR", "D-36 Who it's for stays the owner's alone", "D-39 The company domain and the title switch show in the MVP"]
pending: ["[[FR-24 Exhibitor Frontend Requirements]]: Finish setting up reopens the setup at the step reached (it opens from the start today)", "[[FR-24 Exhibitor Frontend Requirements]]: handle 409 E_BUSINESS_07 for a second business", "[[S-59 Exhibitor Story]]: the Business account row for a company under review, rejected or suspended, once decided"]
created: 2026-11-15
updated: 2026-12-02
tags: [frontend-delivery, frontend-delivery/done, module/shared-rings, layer/frontend]
---

# 🟡 Companies · Frontend Delivery

> ⚠ Affected by [[BD-15 Companies Backend Delivery]] (2026-12-03): Now available on backend main 490c16c: businesses can be created (BI-27), so My companies is no longer empty; Finish setting up {name} opens GET /businesses/:id for meta.ownedBusinessId, which answers the owner their DRAFT with setup (BI-21, BI-27). One business per person (409 E_BUSINESS_07). For /frontend

**Feature:** [[F-15 Companies]] · **Status:** Done 2026-12-02, Partial (three pending items: two wait on F-24, one on S-59's open question) · **Built from:** [[BI-21 Companies Backend Integration]] · **Against:** [[S-29 Companies Story]] · **Requirements:** [[FR-15 Companies Frontend Requirements]] · **QA:** [[QF-10 Companies QA Frontend]]

What the client has for companies on `social_pin` `main` at `b6119d5`: **s72 My companies and s73 Company detail on the Companies API** ([[BI-21 Companies Backend Integration|BI-21]]), and Me's *Companies* count (s68). Built in `e1ccee3` (both screens on `GET /businesses/mine` and `GET /businesses/:id`, Leave, Organize events, Me's count), `0c8b86b` (the waiting section on S-33's invitations and join requests, the real join flow, work identity, colleagues) and `b6119d5` (the title row opens the profile editor, work identity always shown, the row collapsing out after Leave, "Requested {date}" by the day). **The demo data (`my_companies_data.dart`) and the s74 sample screen are deleted**: joining a company Ring goes through S-33's join flow ([[FD-15 Ring Invitations & Join Frontend Delivery|FD-15]]).

## Screens shipped

| Screen | State | Note |
|---|---|---|
| [[Screen Index#s68\|s68]] Me · *Companies* | ✅ | "Companies · N" from `meta.total` of `GET /businesses/mine?limit=1`, read each time Me is built; no number at 0, before it's known, or when the read fails (S-29 S1). Read again after a Leave. |
| [[Screen Index#s72\|s72]] My companies | ✅ | "My companies" / "Where your work identity comes from". **PENDING** (only when not empty, S3): invitations to a company's Rings ("{company} invited you" / "From {name} · {Ring}", *Review* → S-33's review), with *Dismiss* for one no longer valid; my join requests ("Requested {today / yesterday / N days ago} · waiting on their admin", *Cancel*; a declined one "Not approved", *Dismiss*). Only rows that carry a `business`. **MEMBER OF · N** (S2): the company's mark (initials), name, **my title only on the company my profile names** (P11; "Team member" when my profile has no role), the people count when the server sends it ("22 people", "0 people"; none otherwise, P15), an **OWNER** or **ADMIN** badge (P17); a row opens s73. *Join a company Ring* / "Invitation, code or a join QR" → S-33's code entry; *Scan a join QR* → the scanner (D-35). Empty: "You're not part of a company yet" / "Join a company Ring with an invitation, a code or a join QR." The footnote "Leaving a company removes its shared Rings. Connections you made stay yours." under a non-empty list. **YOUR WORK IDENTITY** (S4), always shown: *Shown as* "{role}, {company}" (or the one I have, or "Add your role and company") → the profile editor; *Show company on my Public Ring* / "Strangers see where you work", saved at once on my default Ring (`showCompany` and `showRole`), back on failure ("Couldn't save. Try again."), hidden until read. **YOUR BUSINESS ACCOUNT** (S1, P13): one row from `meta.ownedBusinessStatus`, see below. |
| [[Screen Index#s73\|s73]] Company detail | ✅ | Header: mark, name, **"Verified · {domain}"** when the business has a domain (P6, D-39), "{title} · joined {date}" (or "Joined {date}" with no title), the badge; the header opens the company's card (`cardRingId`, P9), no tap when there is none. **RINGS IT SHARES WITH YOU** (S6): each Ring by name, or "{company} card" when I was placed in it (D-18, P7), "22 people · until 12 Nov" each part only when sent; never what it's for (D-36). A row opens: for the owner, their own Ring; for a `MEMBER_MANAGER`, the Ring they run (its roster); otherwise its card as it shows to me. **YOUR COLLEAGUES · N** (S7) only when the server sends the count, with "{n} already in one of your Rings" (hidden at 0); *See your colleagues* opens the one Ring with people, or "Whose people?" to pick. **MY ROLE HERE** (S8): *Title* (→ the profile editor), *Admin rights* in the level's words with the Ring's name ("Can manage who's in {Ring}", "Can edit what {Ring} shows"), none for a member; *Let {company} update my title* (D-39). **EVENTS** (the owner, S15): *Organize events* / "Ask Social Pin to let {company} organize events." (also after a decline), "Pending · your request is waiting", "You can create events in the Dashboard."; "Sending…" meanwhile. ***Leave company*** (S9): "Leave {company}?" with "You leave its {n} Rings…", the admin clause only for an admin, "You'll no longer be on its team." for a team member in no Ring; "Leaving…", then "You left {company}." and back to s72, where the row collapses out (a fade with reduced motion). The owner sees "You own {company}. Hand it over before you leave." and no *Leave* (P5, S11). A 404 at any read: "You're no longer part of this company" and back to s72 (S5). |

**The *Business account* row** (s72, from `meta.ownedBusinessStatus`, `ownedBusinessName`, `ownedBusinessId`):

| Stored status | Row | Tap |
|---|---|---|
| none owned | *Your business account* | the setup (s63, [[FD-28 Exhibitor Frontend Delivery\|FD-28]]) |
| `ACTIVE` | the company | its s73 |
| `DRAFT` | "Finish setting up {name}" | the setup, **from the start** (deviation below) |
| `PENDING_REVIEW` | "{name} · Being reviewed" | none |
| `REJECTED` | "{name} · Not approved" | *Contact support* (mail) |
| `SUSPENDED` | "{name} · Suspended" | *Contact support* (mail) |

## Calls made

| Endpoint | Where | Notes (retries, cache keys, optimistic updates) |
|---|---|---|
| `GET /businesses/mine` | s72 | Every page read on open, on pull and after any change here (a company left, an invitation answered, a code used, back from the setup); the list and `meta` (`total`, `ownedBusinessId`, `ownedBusinessStatus`, `ownedBusinessName`). A failed read keeps what's on screen; "failed" with *Retry* only when there's nothing to show. |
| `GET /businesses/mine?limit=1` | s68 | `meta.total` only, for Me's count. |
| `GET /businesses/:id` | s73 | On open and after every write and every return from a Ring. 404 or `E_BUSINESS_01`: "You're no longer part of this company", back. |
| `POST /businesses/:id/leave` | s73 | After the confirmation; **not optimistic**, the button waits. 404 counts as left. `E_BUSINESS_02`: "The owner can't leave their company". Then Shared with me and Me's count are read again. |
| `POST /businesses/:id/organizer-request` | s73 | The owner; not optimistic; then `GET /businesses/:id` for the state. `E_BUSINESS_04`, `E_BUSINESS_06`, `E_BUSINESS_05`, `E_BUSINESS_01`: read again, no error; anything else "Couldn't send. Try again." |
| `GET /rings/invitations/mine`, `POST /rings/invitations/:id/dismiss` | s72 PENDING | BI-17; only rows with a `business`. A failed read keeps the last list. |
| `GET /rings/join-requests/mine`, `DELETE /rings/join-requests/:id` | s72 PENDING | *Cancel* / *Dismiss* are optimistic: the row goes at once and comes back on failure ("Couldn't cancel"); 404 counts as done. |
| `GET` / `PATCH /rings/:ringId/projection` (my default Ring) | s72 work identity | *Show company on my Public Ring*: `showCompany` and `showRole` together; back on failure. |
| S-33's join flow, the Ring views | s72 → s74 review, s73 → s14 / Ring detail / managed Ring | Not company calls: [[FD-15 Ring Invitations & Join Frontend Delivery\|FD-15]] and the Rings notes. **The roster is never called to learn a role** (BI-21 Flow 3): a `CONTENT_MANAGER` opens the Ring's card, not its roster. |

## State kept on the client

- Under `lib/src/features/companies/` (data: `CompaniesEndPoints`, the remote source, `business.dart`, `BusinessErrorCode` with `E_BUSINESS_01`, `02`, `04`, `05`, `06`) and `lib/src/features/account/presentation/` (`MyCompaniesController`, `CompanyDetailController`, `CompanyMark`); Me's `CompaniesCountController`.
- `MyCompaniesController`: the list and the owned business (`loadCubit`), the waiting rows (`waitingCubit`), the row being answered (`busyCubit`), the row collapsing out (`leavingCubit`, 280 ms), *Show company on my Public Ring* (`showOnPublicCubit`, null until read).
- `CompanyDetailController`: the company (`loadCubit`), the write under way (`busyCubit`: leaving, requesting), "no longer part" (`goneCubit`).
- **The title switch** (`letCompanyUpdateCubit`): on by default, for the visit only, saved nowhere.
- Nothing is cached across visits; each screen reads on open.

## Deviations from the story or the integration note

- **The *Business account* row for `PENDING_REVIEW`, `REJECTED` and `SUSPENDED`** ("Being reviewed", "Not approved" with *Contact support*, "Suspended" with *Contact support*) **is shown, but [[S-29 Companies Story|S-29]] doesn't decide it**: P13 names only the draft and active cases; the question is open in [[S-59 Exhibitor Story|S-59]]'s *Open questions*. The code's comments cite a "P18" that S-29 doesn't have.
- **"Finish setting up {name}" opens the setup from the start**, not at the step where I stopped (S-29 P13): it waits on F-24, the setup saving step by step and the owner reading their draft ([[FR-24 Exhibitor Frontend Requirements|FR-24]], ready 2026-12-01; the setup itself is a demo, [[FD-28 Exhibitor Frontend Delivery|FD-28]]).
- **`E_BUSINESS_07` (a second business) isn't handled**: the setup sends nothing yet; waits on F-24 (FR-24).
- **Logos are initials**: the API sends `logoFileId` only, no link (D-16); `CompanyMark` shows up to two letters everywhere.
- **The title switch is on screen only** (S-29 P4, D-39): saved nowhere; whether to save it now is S-29's open question.
- **An owner can't leave at all**: the line asks to hand the company over, which isn't in the MVP (S-29 P8).

## Not done yet

- The setup reopening at the step reached, and `E_BUSINESS_07` → [[FR-24 Exhibitor Frontend Requirements]] (F-24).
- The *Business account* row for a company under review, rejected or suspended, once decided → [[S-59 Exhibitor Story]], *Open questions*.
- Logos from files → D-16. A real proof of the domain behind "Verified", and the company updating my title, right after the MVP (D-39). Handing a company over (S-29 P8).

## Tests

- `test/features/account/companies_test.dart`: 21 widget and unit tests against a fake API (`e1ccee3`, extended in `0c8b86b` and `b6119d5`). Replaces `my_companies_demo_test.dart` (deleted with the demo); `join_company_ring_demo_test.dart` deleted with s74.
- `patrol_test/real/companies_test.dart`, on the development API: **CO-01** part of no company (Me shows no number, s72 says so), **CO-02** owning no business (*Business account* opens the setup), **CO-03** a company I'm not part of answers 404 `E_BUSINESS_01`. **Not run on `b6119d5`.**

## Log

- 2026-11-15 · `rings/F-11/honest-rings` @ `dbef63e`, `778d9b4` (social_pin, on `main` since 2026-11-24 at `866240a`; at `778d9b4` `dart analyze` 0 errors, `flutter test` 1752 passed; tests `test/features/account/my_companies_demo_test.dart`) · S-29 S1–S4, S6, S7, S9–S11, P3–P5, P8 · s72, s73, s74 on demo data: roles owner / admin / member with the Owner badge and the rights lines, colleagues only when allowed, no own-Ring row, the owner line with no Leave, the Leave copy, s74 ways in (invitation, code, join QR), the card step after Join · written from what [[FD-15 Ring Invitations & Join Frontend Delivery|FD-15]] recorded until today; status stays `todo` (blocked by the flow: no company Ring API)
- 2026-12-02 · `main` @ `e1ccee3`, `0c8b86b`, `b6119d5` (social_pin) · S-29 S1–S11, S15, P1–P17 · rewritten from the code: s72 and s73 on the Companies API (BI-21), Me's count; the demo data and s74 deleted, joining through S-33's flow; calls, state, and the deviations (the *Business account* row for under review, rejected and suspended shown but not decided; "Finish setting up" from the start and `E_BUSINESS_07` unhandled, both waiting on F-24; initials for logos; the title switch on screen only). Tests `companies_test.dart` (21), Patrol CO-01–CO-03 not run on this commit. Cleared the four BD-15 flags (2026-11-30 ×2, 2026-12-01 ×2) and the BD-16 flag (the roster called only for the owner or a `MEMBER_MANAGER`), and the template's "Blocked by default" line (BI-21 is current). Status kept `todo` for Omar Fostok's review.
- 2026-12-02 · set `done` on Omar Fostok's word, with three `pending` items (Partial): "Finish setting up" at the step reached and `E_BUSINESS_07`, both [[FR-24 Exhibitor Frontend Requirements|FR-24]]'s; the *Business account* row for under review, rejected or suspended, [[S-59 Exhibitor Story|S-59]]'s open question.
