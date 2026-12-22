---
id: FR-45
type: frontend-requirements
module: dashboard
feature: organizer-account
status: approved
scope: feature
screens: []
approvedBy: "khaled"
approvedAt: 2026-12-22
blockedBy: []
depends: []
affects: ["backend-delivery"]
related: ["D-75 Three team roles across all company events", "S-119 Organizer Account & Team Story", "F-02 Auth & Sign-up", "S-02 Auth & Sign-up Story", "D-01 Code-only login", "D-42 An organizer is an approved company", "F-15 Companies", "FR-43 Operator Panel Frontend Requirements", "FR-44 Organizers & Events Oversight Frontend Requirements", "FR-50 Check-in Frontend Requirements", "D-78 Licences in the first release", "FR-55 Licences Frontend Requirements", "FR-46 Event Setup & Publishing Frontend Requirements", "Frontend Contract"]
pending: []
created: 2026-12-04
updated: 2026-12-22
tags: [frontend-requirements, frontend-requirements/approved, module/dashboard, layer/frontend]
---

# Organizer Account & Team · Frontend Requirements

> Blocked by default until [[S-119 Organizer Account & Team Story]] is `approved` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-45 Organizer Account & Team]] · **Status:** Approved 2026-12-22 by khaled, brought to the approved S-119 (Get a licence, the licence tags, the exhibitor workspaces, the Door scanner's door; approved 2026-12-22 by Omar Fostok; S1–S7 first approved 2026-12-04 by khaled; the door scanner as a team role under D-75 added; S5's licence request under D-78 added) · **Story:** [[S-119 Organizer Account & Team Story]] · **Backend Integration:** [[BI-29 Organizer Account & Team Backend Integration]]

Written by the **frontend** team, read by the backend: what the Dashboard's way in (sign-in, workspace chooser, the licence request) and the organizer's events team need, and whether each need is met today. The screens are the Start page and Organizer · Team of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-start); they have no ids in [[Screen Index]], so each section links its artboard. Code sign-in exists ([[F-02 Auth & Sign-up]]); everything after it does not.

**Since 2026-12-22** (the story approved by Omar Fostok): the team has the three roles of S6, **Owner, Staff and Door scanner, one per person across all the company's events** ([[D-75 Three team roles across all company events]]). S8 to S12 (roles built from modules, a role for chosen events, sensitive actions, an owner per module, the event's activity log) are **later**: this list asks nothing for them.

**Since 2026-12-22** ([[D-78 Licences in the first release]]): a company organizes under an **Events manager licence**. Asking to organize (S5) is replaced by **asking for a licence** with a plan and the business details; the company **makes drafts at once**, and publishing and payouts wait until staff verify the business. The request screen and its routes are [[FR-55 Licences Frontend Requirements|FR-55]] S1; this list keeps the company's state as the chooser needs it.

## Per screen

### [Sign in](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-Main) (S1)

- Needs: send a 6-digit code to an email or a phone; verify it and receive the session (access and refresh tokens, as the app); the code's `expiresAt` to show "expired" against "wrong". No sign-up.
- The sign-in side's wording names companies with an Events manager licence and companies that exhibit, not approved organizers: static text, no new need.
- Source today: `POST /auth/login { identifier }`, `POST /auth/login/verify { identifier, code }` ([[S-02 Auth & Sign-up Story|S-02]], [[D-01 Code-only login]]). The web client keeps the session as [[Frontend Contract]] says for refresh (single-use, rotating, serialised).

### [Sign-in states](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-SignInStates) (S2)

- Needs: wrong or expired code (one error, told apart by `expiresAt`), five wrong tries (only "Send a new code" left), resend with a 60-second wait, a suspended account on verify and on an open session.
- Source today: `E_AUTH_05`, `E_AUTH_06`, `E_AUTH_03` from the routes above.

### [Choose a workspace](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-Workspace) (S3)

- Needs: the person (initials, name, Pin name); whether they reach the Admin Console and with which platform role (`SUPER_ADMIN`, `ADMIN`); one entry per organizer workspace they work on that holds a licence or has asked for one: company id, initial, name, plan, licence state (waiting for Social Pin, active, suspended, ended) and verification state (pending, verified), events count, their team role (owner, staff, door scanner), for the card's line "{plan} licence · {n} events · you're the {role}" and its tag (Waiting for Social Pin, Verification pending, Licence active, Suspended, Ended); **Get a licence**: the company the person owns when it has no licence and no request (a card that opens S5; never shown to someone who is not the owner, [[D-78 Licences in the first release]]); the **exhibitor workspaces** listed under them ([[FR-57 Exhibitor Workspace Frontend Requirements|FR-57]] S1). Sign out.
- Source today: the person and platform role from the session's user ([[Frontend Contract]]); the organizer workspaces and the owned company with no licence not yet ([[S-119 Organizer Account & Team Story|S-119]] S3); the exhibitor workspaces are FR-57's.

### [Signed in, no workspace](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-NoWorkspace) (S4)

- Needs: the same workspaces answer, empty (no organizer, exhibitor or admin workspace, and no owned company: an owner with no licence sees the **Get a licence** card of S3 instead). Use another account (sign out).
- Source today: not yet (S3, S4).

### [Start · Buy a licence](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgLicenceBuy) (S5)

- Needs: the owner's company (id, initial, name, domain, people count) and its licence state: no licence yet, waiting for Social Pin (with the date), active with verification pending, active and verified, not granted (no reason shown). Send a licence request with a plan and the business details; ask again after a decline. One company per person (MVP), so no company picker.
- Once the request is sent, the company's workspace appears in the chooser (S3) for drafts; publishing waits for verification ([[FR-46 Event Setup & Publishing Frontend Requirements|FR-46]] S6).
- Source today: not yet (S5): the fields, the routes and the errors are [[FR-55 Licences Frontend Requirements|FR-55]] S1. The company itself is [[F-15 Companies]]'s; staff grant and verify it in FR-55 S8–S9. The design's Ask to organize events screen (OrgAsk), with its optional note, is not built.

### [Organizer · Team](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgTeam) and [People dialogs](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgPeopleDialogs) (S6)

- Needs: the events team of the company: person (initials, name, Pin name), role (owner fixed; staff or door scanner), last here (time, and the door for a scanner); the company's members not on the team yet, to add one with a role; change a role; remove someone. Owner only.
- The door a scanner is at is the name they type on the scan screen ([[FR-50 Check-in Frontend Requirements|FR-50]] S3); the Door scanner role stays when an event's entry control is None or tick-off. Door scanner is a team role of its own, not the platform's `EVENT_SCANNER` grant ([[D-75 Three team roles across all company events]]).
- Source today: not yet (S6). Company membership is [[F-15 Companies]]'s; the team role is new. Whether people can be added before the licence is granted is open on the story (see Blocked by).

### The Organizer Workspace frame (every organizer screen, S7)

- Needs: the company in view (initial, name), the event in view and its screens, the person's team role, to show Team only to the owner and only Check-in to a door scanner.
- Source today: not yet (S3, S6).

## Endpoints required

| Need | Endpoint | Available | Story part / decision |
|---|---|---|---|
| Send a sign-in code | `POST /auth/login` | ✅ | [[S-119 Organizer Account & Team Story\|S-119]] S1, [[S-02 Auth & Sign-up Story\|S-02]] |
| Verify the code, get the session | `POST /auth/login/verify` | ✅ | S1 |
| Refresh and sign out | the app's refresh and logout routes ([[Frontend Contract]]) | ✅ | S1 |
| The person and platform role | the app's current-user route ([[Frontend Contract]]) | ✅ | S3 |
| My organizer workspaces: company, state, events count, my team role | `GET /organizer/workspaces` | ✅ ([[BI-29 Organizer Account & Team Backend Integration\|BI-29]]); `eventsCount` reads 0 until Event Setup | S3 |
| My workspaces with the licence and verification state in place of "approved" | `GET /organizer/workspaces` | ❌ (returns approved organizers only; a company with a waiting request must be listed for drafts) | S3, [[D-78 Licences in the first release\|D-78]] |
| My company, if I own one, with its licence state (for **Get a licence**) | `ownedCompany` on `GET /organizer/workspaces` | ✅ the company; ❌ the licence state (today the organize-request state, `GET /businesses/:id/organizer-request`) | S4, S5 |
| Send (or send again) a licence request: plan and business details | see [[FR-55 Licences Frontend Requirements\|FR-55]] S1 | ❌ (`POST /businesses/:id/organizer-request { note }` is the old model; replaced) | S5, D-78 |
| The events team of a company | `GET /businesses/:id/events-team` | ✅ | S6 |
| Members of the company not on the team | `GET /businesses/:id/events-team/candidates` | ✅ | S6 |
| Add a member to the team with a role; change a role; remove | `POST /businesses/:id/events-team`, `PATCH` / `DELETE /businesses/:id/events-team/:userId` | ✅ staff only; ❌ the **door scanner** role, now decided as a team role across all the company's events ([[D-75 Three team roles across all company events\|D-75]]) | S6 |
| "Last here" per team member (and the door for a scanner) | `lastHereAt` on the team members | ❌ returned but always null until check-in writes it; the door is not returned | S6, [[FR-50 Check-in Frontend Requirements\|FR-50]] |

## Behaviour expectations

- Session: the Dashboard is a web client of the same API; refresh is single-use and rotating, so refreshes are serialised as the contract says. Tokens are kept as the frontend repository decides for the web (not in a place a script on the page can read, where the platform allows).
- Resend: "Send a new code" is disabled for 60 seconds after a send, counted on the client from the send.
- Workspace: the chosen workspace (admin, or a company id) is kept per device and restored on the next visit when it is still in the list; otherwise the chooser opens. "Switch" returns to the chooser.
- Refetch: the workspaces list on every sign-in, on opening the chooser and after a licence request is sent; the licence state on opening S5; the team after every change.
- Caching keys: `me`, `me:workspaces`, `company:{id}:licence` (shared with FR-55), `company:{id}:team`, `company:{id}:members:not-on-team`.
- Pagination / ordering: the team and the members to add are short lists (owner first, then by name); unpaged unless the backend says otherwise.
- Role-aware UI: Team only for the owner; a door scanner lands on Check-in and sees nothing else (S6, S7). The server refuses on its own. A role holds on every event of the company; there is no per-event role to show (D-75).

## Error states the UI must handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract · S4–S8]], [[Frontend Contract]]); branch on status and endpoint until it is.

| Status | ErrorCode | Show |
|---|---|---|
| 400 wrong or expired code | `E_AUTH_05` | "That code isn't right…" or, past `expiresAt`, "This code has expired." with Send a new code |
| 429 too many tries | `E_AUTH_06` | Only Send a new code |
| 403 account suspended on verify | `E_AUTH_03` | "This account is suspended" · Use another account |
| 401 account suspended on an open session | `E_AUTH_03` | Signed out at once, the suspended screen |
| 401 session over | `E_AUTH_04` | Back to Sign in |
| 403 not the owner (request, team) | to be defined by [[S-119 Organizer Account & Team Story\|S-119]] S5, S6 | Hide the action; on a refusal, "Only the company owner can do this." |
| 409 a licence request already waiting, or a licence already held | as [[FR-55 Licences Frontend Requirements\|FR-55]] S1 | Show the Waiting for Social Pin or active state |
| 409 person already on the team, or no longer in the company | to be defined by S6 | Refetch the team and the members list |
| network or 5xx | — | "This didn't load" · Try again |

## Blocked by

- No decision card. Open questions on [[S-119 Organizer Account & Team Story|S-119]]: whether people can be added to the events team **before the licence is granted** (the backend built so far refuses until the company is approved; the add row of S6 waits on the answer). Answered: what the request asks for and how the chooser offers a company with no licence (**Get a licence**) by [[D-78 Licences in the first release]]; the door scanner is a **team role**, one per person across all the company's events ([[D-75 Three team roles across all company events]]), not a per-event grant; whether the backend reuses the `EVENT_SCANNER` grant of [[FR-43 Operator Panel Frontend Requirements|FR-43]] underneath is its choice, as long as the team rows above return it as a role. S10 and S11 have no rows: they come later, with S8 (answered on D-75, 2026-12-22); until then the three roles of S6 decide who does what, so the screens gate publishing, refunds, export and Email everyone by role only.

## Sign-off

- Approved by: khaled · on: 2026-12-04 (S1–S7 as written then)
- 2026-12-22 · set 📨 ready again by the frontend: the door scanner role as a team role across all the company's events (D-75); S8–S12 later; waiting on the backend's review
- 2026-12-22 · still 📨 ready: S10 and S11 later with S8, answered on D-75; the screens gate the four actions by S6's roles until then; the D-75 flag cleared
- 2026-12-22 · still 📨 ready: S5 to the licence model of D-78: the licence request (plan and business details) replaces the organize request and its note, its routes on FR-55; the workspaces carry the licence and verification state; the S-119 flag cleared
- 2026-12-22 · set 📨 ready again by the frontend, to the approved S-119: S3's Get a licence card for an owner with no licence, the plan and the Suspended and Ended tags on each card, the exhibitor workspaces (FR-57); S4 empty only with no owned company; S6 the scanner's door typed on the scan screen, the role kept when entry control is off; the open question on adding people before the licence; the D-78 flag cleared; waiting on the backend's review
- 2026-12-22 · approved by khaled after the backend's review against S-119 · until the open question is answered, adding to the events team stays refused before the licence is granted, as `main` refuses it before the approval · `/backend`
