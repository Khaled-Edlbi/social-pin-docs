---
id: FD-31
type: frontend-delivery
module: dashboard
feature: organizer-account
status: in-progress
scope: feature
deployedTo: []
screens: []
owner: "Omar Fostok"
depends: ["BI-29 Organizer Account & Team Backend Integration"]
affects: []
related: ["S-119 Organizer Account & Team Story", "FR-45 Organizer Account & Team Frontend Requirements", "BI-34 Licences Backend Integration", "BI-33 Check-in Backend Integration", "S-129 Licences Story", "S-131 Exhibitor Workspace Story", "S-124 Check-in Story", "D-75 Three team roles across all company events", "D-78 Licences in the first release", "D-01 Code-only login", "F-02 Auth & Sign-up", "F-15 Companies", "Frontend Contract"]
pending: []
created: 2026-12-30
updated: 2026-12-30
tags: [frontend-delivery, frontend-delivery/in-progress, module/dashboard, layer/frontend]
---

# 🟡 Organizer Account & Team · Frontend Delivery

> Blocked by default until [[BI-29 Organizer Account & Team Backend Integration]] is `current` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-45 Organizer Account & Team]] · **Status:** In progress · **Built from:** [[BI-29 Organizer Account & Team Backend Integration]] · **Against:** [[S-119 Organizer Account & Team Story]] · **Requirements:** [[FR-45 Organizer Account & Team Frontend Requirements]] · **QA:** [[Organizer Account & Team QA Frontend]]

What the Dashboard built for [[S-119 Organizer Account & Team Story|S-119]] S1–S7. It is in the `social-pin-dashboard` repository on `feat/mvp-pages` @ `9801eae` (2026-12-30), **not merged and not pushed**: `main` is still at `0734d91`. The note stays `in-progress` until the branch is on `main`.

The screens read the Core API when the build has `VITE_DATA_SOURCE=api`; the default, `mock`, is sample data. The API calls are tested with a stubbed `fetch` only: **no check against a running backend is recorded yet**.

## Screens shipped

The screens have no ids in [[Screen Index]]; each row names its artboard in the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-start) and its path in the Dashboard. 🟡 is built on the branch, not merged.

| Screen | State | Note |
|---|---|---|
| Sign in, `/sign-in` (S1) | 🟡 | Email or Phone, **Send code**, then the 6-digit code and **Verify and continue**. The wording is the story's. A phone is sent in E.164, spaces and dashes dropped. No sign-up. |
| Sign-in states, `/sign-in` (S2) | 🟡 | Wrong and expired are told apart by the code's `expiresAt`. Expired, or five wrong tries, leaves only **Send a new code**, then a 60-second wait before another. Suspended has its own notice with **Use another account**. Only the right-hand side changes. |
| Choose a workspace, `/workspaces` (S3) | 🟡 | The Admin Console, the organizer workspace ("Standard licence · 3 events · you're the owner", with its licence tag), the exhibitor workspaces, and **Get a licence** for an owner whose company has no organizer workspace. A company that isn't active yet says to finish its setup in the app instead. |
| Signed in, no workspace, `/no-workspace` (S4) | 🟡 | The two ways in, and **Use another one**, which signs out. |
| Ask for a licence, `/buy-licence` (S5) | 🟡 | The company card ("You own it · {domain} · {n} people" and its licence state), the plan, the business details, **Send the request**. Declined: "Your request wasn't granted this time. You can ask again." with **Ask again**. `/ask-to-organize` redirects here. |
| Organizer · Team, `/org/team` (S6) | 🟡 | The three roles, the table (Person, Role, Last here, Remove) and a confirmation before removing. The owner's row has no actions. |
| Add to the team, a dialog on Team (S6) | 🟡 | The company's people not on the team, a role (Staff first), **Add {name}**. |
| The Organizer Workspace frame, `/org` (S7) | 🟡 | The company and "Organizer · switch", All events, the event in view with its screens, Company, then the person and their role. Under 1024 px it is a drawer. |
| A door scanner's way in, `/scanner` (S6, S7) | 🟡 | A door scanner lands here from any `/org` path and sees only the events on today. **Switch workspace** shows when they have another choice. The scan screen itself belongs to [[F-50 Check-in]]. |

## Calls made

| Endpoint | Where | Notes (retries, cache keys, optimistic updates) |
|---|---|---|
| `POST /auth/login` | Sign in | `{ identifier }`. `devCode`, while the backend returns one, fills the code field. |
| `POST /auth/request-code` | Send a new code | `{ destination, purpose: "LOGIN" }`, to the destination the last answer gave. |
| `POST /auth/login/verify` | Verify and continue | The same identifier as `login`. 400 `E_AUTH_05`, 429 `E_AUTH_06` and 403 `E_AUTH_03` each have their state. |
| `POST /auth/refresh` | the HTTP client | On a 401: one refresh at a time, every waiting request retried once. A refused refresh ends the session. |
| `POST /auth/logout` | Sign out | With the refresh token. The device is signed out even if the server refuses. |
| `GET /users/me`, `GET /profiles`, `GET /organizer/workspaces` | after sign-in; on opening the chooser; after a licence request; after creating an event | Read together to build the session. The chooser shows the saved session until the answer comes (key `me:workspaces`, never kept). |
| `GET /businesses/:id/licence`, `GET /businesses/:id` | Ask for a licence | The second gives the domain and the people count; the card does without them if it fails. |
| `POST /businesses/:id/licence/requests` | Send the request | The plan and all four business details ([[BI-34 Licences Backend Integration\|BI-34]]). |
| `GET /businesses/:id/events-team` | Team | Key `org-team / members`. |
| `GET /businesses/:id/events-team/candidates` | Add to the team | Read when the dialog opens, and again after any team write. |
| `POST /businesses/:id/events-team`, `PATCH` and `DELETE …/:userId` | Team | The list is replaced by the team each write answers. A role change shows at once and is put back on a refusal; every refusal refetches the team and the candidates. |

Reads are retried once and reused for 30 seconds unless the row says otherwise.

## State kept on the client

- **The session and the token pair:** `sessionStorage`, so a reload keeps the person in and closing the tab signs them out. A script on the page can read the tokens, which [[FR-45 Organizer Account & Team Frontend Requirements|FR-45]] asks to avoid where the platform allows; the Dashboard's README plans to ask the backend for an httpOnly cookie.
- **The last workspace:** `localStorage`, per person: the Admin Console, the organizer workspace, or an exhibitor company by id. It is reopened at sign-in while it is still in the answer; otherwise the chooser opens.
- **The code's `expiresAt` and the resend wait:** in memory, on the sign-in screen only.

## Deviations from the story or the integration note

- **The chooser shows only when there is a choice** (S3). With one workspace and nothing else to choose, sign-in opens it directly and the sidebar has no switch. **Get a licence** counts as a choice. An owner with no workspace at all lands on Ask for a licence, not on the chooser.
- **Only the first organizer workspace is shown** (S3): the session keeps one, as a person has one company in the MVP ([[S-29 Companies Story|Companies · P14]]).
- **Licence tags** (S3): "Licence suspended" and "Licence ended" where the story says Suspended and Ended. While waiting, the line reads "{plan} licence asked for". `MORE_DETAILS_ASKED` shows as "Verification pending".
- **No new code before the first one fails** (S2): **Send a new code** appears once the code has expired or is locked, as the story has it. Someone whose code never arrives goes back with **Use another email** and sends it again.
- **The code's expiry is read on the computer's clock** (S2): with a wrong clock, a wrong code can read as expired, or the other way round. The app had the same fault and now counts on the server's clock ([[B-22 The code's expiry counts with the phone clock]]).
- **A session whose account is suspended** (S2) is signed out at once with a message on the sign-in screen, not with the suspended notice FR-45 lists.
- **404 `E_BUSINESS_01` on Team** shows "You're not in this company any more." and refetches; [[BI-29 Organizer Account & Team Backend Integration|BI-29]] sends the person back to the chooser.
- **The door is picked, not typed** (S6): the scan screen offers Door 1 to Door 6, so Last here reads "Today, 09:41 · Door 1". [[S-124 Check-in Story|Check-in]] has the scanner type the door's name.
- **Last here** reads "Now" for the person looking and "Not at the door yet" for someone with no work at the door.
- **The sidebar has more than S7 lists:** Event settings, Modules and Licence are added, and the event's screens are in folding groups that show only the modules switched on.

## Not done yet

- **Merging `feat/mvp-pages` into the Dashboard's `main`.** Then this note goes to `done` and QA Frontend can start.
- **A run against a real backend**, with the Dashboard's origin allowed in CORS.
- **The plan prices** on Ask for a licence are the placeholder "[PRICE] a year" → [[S-129 Licences Story|Licences · S1]].
- **S8–S12** (roles built from modules, per-event roles, sensitive actions, an owner per module, the activity log) are later, not the MVP ([[D-75 Three team roles across all company events]]).

## Tests

At `9801eae`, on 2026-12-30: type-check and lint clean. The 113 unit tests of the shared core, sign-in, the chooser, the licence request, the team and the organizer's events pass. The whole suite is 646 of 650: the four failures are sample-data tests of analytics, exhibitors and orders, in files this commit does not touch. The Playwright run was not repeated for this note.

## Log

- 2026-12-30 · `feat/mvp-pages` @ `9801eae` (sign-in and the session `f8e7e42`, the team `f362033`, the licence request `1e53b42`, matched to BI-29 in `cca4845`) · S1–S7 built, not merged. The gaps found while writing this note were closed in `9801eae`: S1's wording, wrong against expired code, the chooser's refetch and plan, the way to Get a licence, the company card and the declined request, the Team link for staff, the scanner's switch · `/frontend`
