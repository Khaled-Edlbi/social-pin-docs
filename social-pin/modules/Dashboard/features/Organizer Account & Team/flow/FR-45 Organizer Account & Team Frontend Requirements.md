---
id: FR-45
type: frontend-requirements
module: dashboard
feature: organizer-account
status: ready
scope: feature
screens: []
approvedBy: "khaled"
approvedAt: 2026-12-04
blockedBy: []
depends: []
affects: ["backend-delivery"]
related: ["D-75 Three team roles across all company events", "S-119 Organizer Account & Team Story", "F-02 Auth & Sign-up", "S-02 Auth & Sign-up Story", "D-01 Code-only login", "D-42 An organizer is an approved company", "F-15 Companies", "FR-43 Operator Panel Frontend Requirements", "FR-44 Organizers & Events Oversight Frontend Requirements", "FR-50 Check-in Frontend Requirements", "Frontend Contract"]
pending: []
created: 2026-12-04
updated: 2026-12-22
tags: [frontend-requirements, frontend-requirements/ready, module/dashboard, layer/frontend]
---

# Organizer Account & Team · Frontend Requirements

> ⚠ Affected by [[S-119 Organizer Account & Team Story]] (2026-12-22): S5 follows the licence model (D-78): the owner asks for a licence with a plan and business details in place of asking to organize; drafts at once, publishing and payouts after verification; the screen is S-129 S1. For /frontend

> Blocked by default until [[S-119 Organizer Account & Team Story]] is `approved` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-45 Organizer Account & Team]] · **Status:** 📨 Ready 2026-12-22 for the backend's review (S1–S7 approved 2026-12-04 by khaled; the door scanner as a team role under D-75 added) · **Story:** [[S-119 Organizer Account & Team Story]] · **Backend Integration:** [[BI-29 Organizer Account & Team Backend Integration]]

Written by the **frontend** team, read by the backend: what the Dashboard's way in (sign-in, workspace chooser, the organize request) and the organizer's events team need, and whether each need is met today. The screens are the Start page and Organizer · Team of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-start); they have no ids in [[Screen Index]], so each section links its artboard. Code sign-in exists ([[F-02 Auth & Sign-up]]); everything after it does not.

**Since 2026-12-22** (the story approved by Omar Fostok): the team has the three roles of S6, **Owner, Staff and Door scanner, one per person across all the company's events** ([[D-75 Three team roles across all company events]]). S8 to S12 (roles built from modules, a role for chosen events, sensitive actions, an owner per module, the event's activity log) are **later**: this list asks nothing for them.

## Per screen

### [Sign in](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-Main) (S1)

- Needs: send a 6-digit code to an email or a phone; verify it and receive the session (access and refresh tokens, as the app); the code's `expiresAt` to show "expired" against "wrong". No sign-up.
- Source today: `POST /auth/login { identifier }`, `POST /auth/login/verify { identifier, code }` ([[S-02 Auth & Sign-up Story|S-02]], [[D-01 Code-only login]]). The web client keeps the session as [[Frontend Contract]] says for refresh (single-use, rotating, serialised).

### [Sign-in states](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-SignInStates) (S2)

- Needs: wrong or expired code (one error, told apart by `expiresAt`), five wrong tries (only "Send a new code" left), resend with a 60-second wait, a suspended account on verify and on an open session.
- Source today: `E_AUTH_05`, `E_AUTH_06`, `E_AUTH_03` from the routes above.

### [Choose a workspace](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-Workspace) (S3)

- Needs: the person (initials, name, Pin name); whether they reach the Admin Console and with which platform role (`SUPER_ADMIN`, `ADMIN`); one entry per organizer workspace they work on: company id, initial, name, organizer state (approved), events count, their team role (owner, staff, door scanner). Sign out.
- Source today: the person and platform role from the session's user ([[Frontend Contract]]); the organizer workspaces not yet ([[S-119 Organizer Account & Team Story|S-119]] S3).

### [Signed in, no workspace](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-NoWorkspace) (S4)

- Needs: the same workspaces answer, empty; whether the person owns a company that does not organize yet, to offer the request (S5) rather than this screen. Use another account (sign out).
- Source today: not yet (S3, S4); how the chooser offers a not-yet-organizing company is an open question on the story.

### [Ask to organize events](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgAsk) (S5)

- Needs: the owner's company (id, initial, name, domain, people count) and its request state: not organizing yet, request sent (with the date), approved, not approved (no reason shown). Send a request with an optional note; ask again after a decline. One company per person (MVP), so no company picker.
- Source today: not yet (S5). The company itself is [[F-15 Companies]]'s; the request is reviewed in [[FR-44 Organizers & Events Oversight Frontend Requirements|FR-44]].

### [Organizer · Team](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgTeam) and [People dialogs](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgPeopleDialogs) (S6)

- Needs: the events team of the company: person (initials, name, Pin name), role (owner fixed; staff or door scanner), last here (time, and the door for a scanner); the company's members not on the team yet, to add one with a role; change a role; remove someone. Owner only.
- Source today: not yet (S6). Company membership is [[F-15 Companies]]'s; the team role is new.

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
| My company, if I own one, with its organize-request state | `ownedCompany` on `GET /organizer/workspaces`; `GET /businesses/:id/organizer-request` | ✅ | S4, S5 |
| Send (or send again) an organize request with an optional note | `POST /businesses/:id/organizer-request` `{ note }` | ✅ | S5, [[D-42 An organizer is an approved company]] |
| The events team of a company | `GET /businesses/:id/events-team` | ✅ | S6 |
| Members of the company not on the team | `GET /businesses/:id/events-team/candidates` | ✅ | S6 |
| Add a member to the team with a role; change a role; remove | `POST /businesses/:id/events-team`, `PATCH` / `DELETE /businesses/:id/events-team/:userId` | ✅ staff only; ❌ the **door scanner** role, now decided as a team role across all the company's events ([[D-75 Three team roles across all company events\|D-75]]) | S6 |
| "Last here" per team member (and the door for a scanner) | `lastHereAt` on the team members | ❌ returned but always null until check-in writes it; the door is not returned | S6, [[FR-50 Check-in Frontend Requirements\|FR-50]] |

## Behaviour expectations

- Session: the Dashboard is a web client of the same API; refresh is single-use and rotating, so refreshes are serialised as the contract says. Tokens are kept as the frontend repository decides for the web (not in a place a script on the page can read, where the platform allows).
- Resend: "Send a new code" is disabled for 60 seconds after a send, counted on the client from the send.
- Workspace: the chosen workspace (admin, or a company id) is kept per device and restored on the next visit when it is still in the list; otherwise the chooser opens. "Switch" returns to the chooser.
- Refetch: the workspaces list on every sign-in and on opening the chooser; the request state on opening S5; the team after every change.
- Caching keys: `me`, `me:workspaces`, `company:{id}:organize-request`, `company:{id}:team`, `company:{id}:members:not-on-team`.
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
| 409 a request already open | to be defined by S5 | Show the Request sent state |
| 409 person already on the team, or no longer in the company | to be defined by S6 | Refetch the team and the members list |
| network or 5xx | — | "This didn't load" · Try again |

## Blocked by

- No decision card. Open questions on [[S-119 Organizer Account & Team Story|S-119]]: what the request asks for beyond the note ([[D-42 An organizer is an approved company]]); how the chooser offers a company that does not organize yet; the door scanner is a **team role**, one per person across all the company's events ([[D-75 Three team roles across all company events]]), not a per-event grant; whether the backend reuses the `EVENT_SCANNER` grant of [[FR-43 Operator Panel Frontend Requirements|FR-43]] underneath is its choice, as long as the team rows above return it as a role. S10 and S11 have no rows: they come later, with S8 (answered on D-75, 2026-12-22); until then the three roles of S6 decide who does what, so the screens gate publishing, refunds, export and Email everyone by role only.

## Sign-off

- Approved by: khaled · on: 2026-12-04 (S1–S7 as written then)
- 2026-12-22 · set 📨 ready again by the frontend: the door scanner role as a team role across all the company's events (D-75); S8–S12 later; waiting on the backend's review
- 2026-12-22 · still 📨 ready: S10 and S11 later with S8, answered on D-75; the screens gate the four actions by S6's roles until then; the D-75 flag cleared
