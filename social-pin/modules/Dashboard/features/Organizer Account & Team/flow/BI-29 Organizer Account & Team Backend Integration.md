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
related: ["FR-45 Organizer Account & Team Frontend Requirements", "S-119 Organizer Account & Team Story", "D-42 An organizer is an approved company", "F-02 Auth & Sign-up", "F-15 Companies", "Frontend Contract", "Frontend API Guide"]
pending: []
created: 2026-12-05
updated: 2026-12-05
tags: [backend-integration, backend-integration/current, module/dashboard, layer/backend]
---

# 🔌 Organizer Account & Team · Backend Integration

**Feature:** [[F-45 Organizer Account & Team]] · **Backend:** [[BD-45 Organizer Account & Team Backend Delivery]] · **Requirements:** [[FR-45 Organizer Account & Team Frontend Requirements]] · **Read first:** [[Frontend Contract]], [[Frontend API Guide]]

Written by the **backend** team for the frontend: how the Dashboard calls what was delivered for [[S-119 Organizer Account & Team Story|S-119]] S1–S6. It matches the backend's `main` as of merge `f288a31` (2026-12-05). The screens are on the Start page and Organizer · Team of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-start); they have no ids in [[Screen Index]]. Every path is under `/api/v1` with the bearer token.

## Screens → calls

| Screen | The user does | Calls |
|---|---|---|
| Sign in (S1, S2) | types an email or phone, then the code | `POST /auth/login`, `POST /auth/login/verify`, as the app ([[F-02 Auth & Sign-up]]) |
| Choose a workspace (S3) | opens the chooser after sign-in | `GET /organizer/workspaces`: the Admin entry when `adminConsoleRole` is not null, one entry per `workspaces[]` item |
| Signed in, no workspace (S4) | has no workspace | the same answer: `workspaces` empty; `ownedCompany` not null and not `APPROVED` → offer S5 instead of this screen |
| Ask to organize events (S5) | opens the request, sends it with a note, asks again after a decline | `GET /businesses/:id/organizer-request`, `POST /businesses/:id/organizer-request` `{ note? }` |
| Organizer · Team (S6) | opens Team | `GET /businesses/:id/events-team` |
| People dialogs, add (S6) | picks a member to add | `GET /businesses/:id/events-team/candidates`, then `POST /businesses/:id/events-team` `{ userId, role: "STAFF" }` |
| Team, change or remove (S6) | changes a role or removes someone | `PATCH /businesses/:id/events-team/:userId` `{ role }`, `DELETE /businesses/:id/events-team/:userId` |

## Flow

1. Sign in by code; keep the session as [[Frontend Contract]] says (single-use rotating refresh, serialised).
2. `GET /organizer/workspaces` once per sign-in and on opening the chooser. Restore the device's last workspace if it is still in the answer, otherwise show the chooser.
3. An owner whose company is not an approved organizer reaches S5 from `ownedCompany` (`businessId`); `GET …/organizer-request` gives the card, `POST` sends. The response is the same shape, so the screen updates from it without a second read.
4. In a workspace, `myRole` decides the frame: Team only for `OWNER`.
5. Every team write answers the whole team: replace the list with the response.

## Shapes that matter

```json
// GET /organizer/workspaces
{
  "adminConsoleRole": "SUPER_ADMIN",
  "workspaces": [
    { "businessId": "uuid", "name": "Alma Events", "logoFileId": null,
      "organizerStatus": "APPROVED", "eventsCount": 0, "myRole": "OWNER" }
  ],
  "ownedCompany": { "businessId": "uuid", "name": "Alma Events",
    "businessStatus": "ACTIVE", "organizerStatus": "APPROVED" }
}

// GET and POST /businesses/:id/organizer-request
{ "businessId": "uuid", "name": "Alma Events", "logoFileId": null, "domain": "alma.example",
  "peopleCount": 6, "organizerStatus": "PENDING", "requestedAt": "2026-12-05T09:00:00.000Z",
  "decidedAt": null, "note": "We run three fairs a year." }

// GET /businesses/:id/events-team (every team write answers the same)
{ "businessId": "uuid", "members": [
  { "userId": "uuid", "isOwner": true, "role": "OWNER", "lastHereAt": null,
    "person": { "pinName": "lina", "displayName": "Lina Haddad", "headline": null, "avatarUrl": null } }
] }

// GET /businesses/:id/events-team/candidates
{ "businessId": "uuid", "people": [ { "userId": "uuid", "person": { "pinName": "omar", "displayName": "Omar K.", "headline": null, "avatarUrl": null } } ] }
```

`organizerStatus` is `NONE | PENDING | APPROVED | DECLINED`; `workspaces[]` only ever carries `APPROVED`. `requestedAt` is null with no request or after a super admin's direct approval. A decline reason and who decided are never sent.

## State to keep on the client

- The chosen workspace (`admin` or a `businessId`), per device; dropped when it is no longer in the answer.
- Caching keys: `me:workspaces`, `company:{id}:organize-request`, `company:{id}:team`, `company:{id}:team:candidates`; refetch the candidates after any team write.

## Errors to handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract]], [[Frontend Contract]]): branch on the status and the endpoint until it is; the codes below are what the server logs and will send.

| Status | ErrorCode | Meaning | Show |
|---|---|---|---|
| 403 | `E_BUSINESS_05` | a member of the company, not its owner | hide the action; on a refusal, "Only the company owner can do this." |
| 404 | `E_BUSINESS_01` | not in the company, or no such company | back to the chooser |
| 409 | `E_BUSINESS_04` | a request is already open | the Request sent state |
| 409 | `E_BUSINESS_06` | already an approved organizer | refetch the workspaces |
| 409 | `E_BUSINESS_10` | the company does not organize events yet (adding to the team) | the S5 request card |
| 409 | `E_EVENTS_TEAM_01` | already on the events team | refetch the team |
| 409 | `E_EVENTS_TEAM_02` | not, or no longer, on the company's team | refetch the team and the candidates |
| 404 | `E_EVENTS_TEAM_03` | not on the events team | refetch the team |
| 409 | `E_EVENTS_TEAM_04` | the owner's place is fixed | the owner row has no actions |
| 400 | — | a note over 1000 characters, an unknown role | the field's error |
| 401 | `E_AUTH_04`, `E_AUTH_03` | session over, account suspended | as S1, S2 |

## Rules the UI must respect

- The server decides who is owner; the frame hides Team for `STAFF`, but every owner-only route refuses on its own.
- The owner's row (`isOwner: true`) is never changed or removed; it carries no actions.
- Only `STAFF` is a role you can send today.
- The lists are unpaged and short; do not send `limit`.

## Not available yet

- "Last here": `lastHereAt` is always null until check-in writes it ([[BD-50 Check-in Backend Delivery|BD-50]]); the scanner's door is not returned.
- `eventsCount` is 0 for every company until Event Setup links events to their company ([[BD-46 Event Setup & Publishing Backend Delivery|BD-46]]).
- The door scanner role: open on [[S-124 Check-in Story|S-124]] (a team role or the `EVENT_SCANNER` grant).
- The backend's `main` is not pushed to a remote: a client can call these routes only on a backend run from that local `main`.

## Checklist

- [ ] The chooser shows the Admin entry from `adminConsoleRole` and one entry per workspace.
- [ ] S4 offers S5 when `ownedCompany` is not approved.
- [ ] S5 sends the note and shows the returned state without a second read.
- [ ] Team replaces its list from each write's response; the owner row has no actions.
- [ ] Each error above maps to its screen.
