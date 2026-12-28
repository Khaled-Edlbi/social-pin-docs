---
id: BI-29
type: backend-integration
module: dashboard
feature: organizer-account
status: current
scope: feature
screens: []
depends: ["BD-45 Organizer Account & Team Backend Delivery"]
affects: ["frontend-delivery"]
related: ["FR-45 Organizer Account & Team Frontend Requirements", "S-119 Organizer Account & Team Story", "D-42 An organizer is an approved company", "D-75 Three team roles across all company events", "D-78 Licences in the first release", "BI-34 Licences Backend Integration", "BI-33 Check-in Backend Integration", "F-02 Auth & Sign-up", "F-15 Companies", "Frontend Contract", "Frontend API Guide"]
pending: []
created: 2026-12-05
updated: 2026-12-28
tags: [backend-integration, backend-integration/current, module/dashboard, layer/backend]
---

# 🔌 Organizer Account & Team · Backend Integration

**Feature:** [[F-45 Organizer Account & Team]] · **Backend:** [[BD-45 Organizer Account & Team Backend Delivery]] · **Requirements:** [[FR-45 Organizer Account & Team Frontend Requirements]] · **Read first:** [[Frontend Contract]], [[Frontend API Guide]]

Written by the **backend** team for the frontend: how the Dashboard calls what was delivered for [[S-119 Organizer Account & Team Story|S-119]] S1–S7. It matches the backend's `main` at `929242b` (pushed 2026-12-28). The screens are on the Start page and Organizer · Team of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-start); they have no ids in [[Screen Index]]. Every path is under `/api/v1` with the bearer token.

**Changed since the first version of this note (2026-12-05):** the `/businesses/:id/organizer-request` routes are gone, replaced by the licence request ([[BI-34 Licences Backend Integration|BI-34]]); `organizerStatus` is replaced by `licence`; `exhibitorWorkspaces`, `lastDoor` and the `DOOR_SCANNER` role are new.

## Screens → calls

| Screen | The user does | Calls |
|---|---|---|
| Sign in (S1, S2) | types an email or phone, then the code | `POST /auth/login`, `POST /auth/login/verify`, as the app ([[F-02 Auth & Sign-up]]) |
| Choose a workspace (S3) | opens the chooser after sign-in | `GET /organizer/workspaces` |
| Signed in, no workspace (S4) | has nothing to open | the same answer: no admin role, both lists empty, `ownedCompany` null |
| Get a licence (S5) | asks for a licence, asks again | the licence routes of [[BI-34 Licences Backend Integration\|BI-34]], with `ownedCompany.businessId` |
| Organizer · Team (S6) | opens Team | `GET /businesses/:id/events-team` |
| People dialogs, add (S6) | picks a person and a role | `GET /businesses/:id/events-team/candidates`, then `POST /businesses/:id/events-team` `{ userId, role }` |
| Team, change or remove (S6) | changes a role or removes someone | `PATCH /businesses/:id/events-team/:userId` `{ role }`, `DELETE /businesses/:id/events-team/:userId` |

## Flow

1. Sign in by code; keep the session as [[Frontend Contract]] says (single-use rotating refresh, serialised).
2. `GET /organizer/workspaces` once per sign-in and on opening the chooser. Restore the device's last workspace if it is still in the answer, otherwise show the chooser.
3. Draw the chooser: the Admin Console card when `adminConsoleRole` is not null, one card per `workspaces[]`, one per `exhibitorWorkspaces[]`, and **Get a licence** when `ownedCompany.licence.state` is `NONE` or `NOT_GRANTED`.
4. In a workspace, `myRole` decides the frame: Team only for `OWNER`; `DOOR_SCANNER` lands on Check-in and sees nothing else ([[BI-33 Check-in Backend Integration|BI-33]]).
5. Every team write answers the whole team: replace the list with the response.

## Shapes that matter

```json
// GET /organizer/workspaces
{
  "adminConsoleRole": "SUPER_ADMIN",
  "workspaces": [
    { "businessId": "uuid", "name": "Alma Events", "logoFileId": null,
      "licence": { "state": "ACTIVE", "verification": "PENDING", "plan": "STANDARD",
        "endsAt": "2027-12-22T09:00:00.000Z", "suspendedReason": null },
      "eventsCount": 3, "myRole": "OWNER" }
  ],
  "exhibitorWorkspaces": [
    { "businessId": "uuid", "name": "Khalil Freight", "logoFileId": null, "myRole": "STAFF",
      "booth": { "eventId": "uuid", "eventName": "TechSummit '26", "code": "A07" },
      "invitationsToAnswer": 1 }
  ],
  "ownedCompany": { "businessId": "uuid", "name": "Alma Events", "businessStatus": "ACTIVE",
    "licence": { "state": "ACTIVE", "verification": "PENDING", "plan": "STANDARD",
      "endsAt": "2027-12-22T09:00:00.000Z", "suspendedReason": null } }
}

// GET /businesses/:id/events-team (every team write answers the same)
{ "businessId": "uuid", "members": [
  { "userId": "uuid", "isOwner": true, "role": "OWNER", "lastHereAt": null, "lastDoor": null,
    "person": { "pinName": "lina", "displayName": "Lina Haddad", "headline": null, "avatarUrl": null } },
  { "userId": "uuid", "isOwner": false, "role": "DOOR_SCANNER",
    "lastHereAt": "2026-12-28T07:41:00.000Z", "lastDoor": "1",
    "person": { "pinName": "omar", "displayName": "Omar K.", "headline": null, "avatarUrl": null } }
] }

// GET /businesses/:id/events-team/candidates
{ "businessId": "uuid", "people": [ { "userId": "uuid", "person": { "pinName": "sami", "displayName": "Sami D.", "headline": null, "avatarUrl": null } } ] }
```

| Field | Values |
|---|---|
| `adminConsoleRole` | `SUPER_ADMIN`, `ADMIN` or null |
| `licence.state` | `NONE`, `WAITING`, `NOT_GRANTED`, `ACTIVE`, `SUSPENDED`, `ENDED`; `workspaces[]` only ever carries `WAITING`, `ACTIVE`, `SUSPENDED` and `ENDED` |
| `licence.verification` | `PENDING`, `MORE_DETAILS_ASKED`, `VERIFIED`, or null while there is nothing to verify |
| `licence.plan` | `STARTER`, `STANDARD`, `CUSTOM` or null: the plan granted, or asked for while `WAITING` |
| `licence.endsAt` | null until a licence is granted |
| `licence.suspendedReason` | set only while `SUSPENDED`; always null for a door scanner |
| `myRole`, `role` | `OWNER`, `STAFF`, `DOOR_SCANNER`; you can send only the last two |
| `businessStatus` | `DRAFT`, `PENDING_REVIEW`, `ACTIVE`, `REJECTED`, `SUSPENDED` |
| `booth` | null while no booth is assigned; otherwise the soonest event that is not over, else the last one |
| `lastHereAt`, `lastDoor` | written together by the person's work at the door (a scan, a check-in by name, an undo); both null for the owner, always; `lastDoor` is null when none was named, and after an undo |

## State to keep on the client

- The chosen workspace (`admin` or a `businessId`), per device; dropped when it is no longer in the answer. A company can be in both lists, so keep which kind was chosen too.
- Caching keys: `me:workspaces`, `company:{id}:team`, `company:{id}:members:not-on-team`; refetch the candidates after any team write, and the workspaces after a licence request is sent.

## Errors to handle

`errorCode` is on the error body ([[BI-18 Error Contract Backend Integration|BI-18]]); a validation failure has none.

| Status | ErrorCode | Meaning | Show |
|---|---|---|---|
| 403 | `E_BUSINESS_05` | in the company, but not its owner | hide the action; on a refusal, "Only the company owner can do this." |
| 404 | `E_BUSINESS_01` | not in the company, or no such company | back to the chooser |
| 409 | `E_BUSINESS_10` | adding to the team before a licence was ever granted | the licence state of S5 |
| 409 | `E_EVENTS_TEAM_01` | already on the events team (the owner always is) | refetch the team |
| 409 | `E_EVENTS_TEAM_02` | not, or no longer, on the company's team | refetch the team and the candidates |
| 404 | `E_EVENTS_TEAM_03` | not on the events team | refetch the team |
| 409 | `E_EVENTS_TEAM_04` | the owner's place is fixed | the owner row has no actions |
| 400 | — | `userId` is not a UUID, or an unknown role (`OWNER` included) | the field's error |
| 401 | `E_AUTH_04`, `E_AUTH_03` | session over, account suspended | as S1, S2 |

`E_BUSINESS_04` and `E_BUSINESS_06` are retired; the licence request has its own codes.

## Rules the UI must respect

- The server decides who is owner; the frame hides Team for everyone else, but every owner-only route refuses on its own.
- The owner's row (`isOwner: true`) is never changed or removed; it carries no actions.
- A company that is `WAITING` is a workspace already: it makes drafts. It cannot add people to its team until a licence is granted. A `SUSPENDED` or `ENDED` one still can.
- **Get a licence** can be sent only when `businessStatus` is `ACTIVE`; otherwise the company's setup is finished in the app first.
- A role holds on every event of the company; there is no role per event.
- The lists are unpaged and short; do not send `limit`.

## Not available yet

- The exhibitor workspace itself: `exhibitorWorkspaces[]` lists the cards, but its screens' routes are not on `main` ([[BD-56 Exhibitor Workspace Backend Delivery|BD-56]]).
- Roles built from modules, per-event roles, sensitive actions, module owners and the event's activity log: later ([[S-119 Organizer Account & Team Story|S-119]] S8–S12).

## Checklist

- [ ] The chooser shows the Admin entry from `adminConsoleRole`, and both lists of workspaces.
- [ ] The tag on a card comes from `licence.state` and `licence.verification`.
- [ ] **Get a licence** shows only from `ownedCompany`, while its licence is `NONE` or `NOT_GRANTED`.
- [ ] A door scanner lands on Check-in and sees no other screen.
- [ ] Team replaces its list from each write's response; the owner row has no actions.
- [ ] Each error above maps to its screen.
