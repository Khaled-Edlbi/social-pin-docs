---
id: BI-18
type: backend-integration
module: platform
feature: error-contract
status: current
scope: feature
screens: [s01, s02, s06, s18, s68]
depends: ["BD-35 Error Contract Backend Delivery"]
affects: ["FR-35 Error Contract Frontend Requirements"]
related: ["S-87 Error Contract Story", "FR-35 Error Contract Frontend Requirements", "Frontend API Guide", "Frontend Contract", "BI-02 Auth & Sign-up Backend Integration", "BI-08 Rings Backend Integration", "BI-07 Ring Projection Backend Integration", "BI-16 Connections Backend Integration", "E_RING_01", "E_RING_11", "E_AUTH_03", "E_AUTH_04", "E_AUTH_05", "E_AUTH_06", "E_USER_01"]
pending: []
created: 2026-11-11
updated: 2026-11-11
tags: [backend-integration, backend-integration/current, module/platform, layer/backend]
---

# 🔌 Error Contract · Backend Integration

**Feature:** [[F-35 Error Contract]] · **Backend:** [[BD-35 Error Contract Backend Delivery]] · **Read first:** [[Frontend Contract]], [[Frontend API Guide]]

Written by the **backend** team for the frontend: how to read every error the API sends. Matches backend `main` `3cef5d7`.

## Screens → calls

No screen and no call of its own: every screen's error state is rendered from the body below. The codes each endpoint carries are in that feature's own Backend Integration note.

| Screen | The user does | Reads |
|---|---|---|
| [[Screen Index#s02|s02]] | types a wrong, burned or expired one-time code | `errorCode` `E_AUTH_05` / `E_AUTH_06` / `E_AUTH_03` |
| [[Screen Index#s06|s06]] | claims a taken pin name | `errorCode` `E_PROFILE_02` (`E_AUTH_08`: already set up) |
| [[Screen Index#s18|s18]] | names a Ring like another of theirs | `errorCode` `E_RING_01` |
| any | anything that fails | the one body |

## Flow

1. Parse every non-2xx response as the body below.
2. If `errorCode` is present, switch on it; an unknown code falls back to the status's generic copy.
3. If it is absent, branch on `statusCode`: 400 with a `message` array is a validation failure, 401 is a stale access token (refresh once), 500 is a generic failure.

## Shapes that matter

A domain error:

```json
{
  "statusCode": 409,
  "errorCode": "E_RING_01",
  "message": "You already have a ring with this name",
  "error": "Conflict",
  "path": "/api/v1/rings",
  "timestamp": "2026-11-11T09:41:22.104Z"
}
```

A validation failure (no `errorCode`, `message` is an array):

```json
{
  "statusCode": 400,
  "message": ["email must be an email", "property isAdmin should not exist"],
  "error": "BadRequest",
  "path": "/api/v1/auth/sign-up",
  "timestamp": "2026-11-11T09:41:22.104Z"
}
```

One domain error carries a field beside its code:

```json
{
  "statusCode": 409,
  "errorCode": "E_CONNECTION_REQUEST_03",
  "message": "They already asked to connect with you",
  "error": "Conflict",
  "path": "/api/v1/connections/requests",
  "timestamp": "2026-11-11T09:41:22.104Z",
  "requestId": "0c0e…"
}
```

| Key | Present | Notes |
|---|---|---|
| `statusCode` | always | the HTTP status |
| `errorCode` | on a domain error only | the stable code; camelCase. Absent on a validation failure, on a plain 401 (access token missing, malformed or expired) and on a 500 |
| `message` | always | a string on a domain error, a string array on a validation failure; English, for display as a fallback only |
| `error` | always | the status's name (`BadRequest`, `Unauthorized`, `Forbidden`, `NotFound`, `Conflict`, `TooManyRequests`, `InternalServerError`); never branch on it |
| `path`, `timestamp` | always | the request path and the server time, UTC |
| other keys | only where a feature's note names them | today: `requestId` on `E_CONNECTION_REQUEST_03` ([[BI-16 Connections Backend Integration]]) |

## State to keep on the client

- None. One parser, one switch.

## Errors to handle

The whole table by status is in [[FR-35 Error Contract Frontend Requirements]] and holds as written, now with the `errorCode` column on the wire. What this delivery changed:

| Status | ErrorCode | Meaning | Show |
|---|---|---|---|
| 409 | `E_RING_01` | another Ring of yours has this name (create, rename, copy); **only** that now | under the name field |
| 400 | `E_RING_11` | `POST /rings` with type `EVENT`, `MINI_EVENT` or `MEETING` (was `E_RING_01`) | on the type step; not reachable while the UI offers only `PERSONAL` and `CORPORATE` |
| 404 | `E_RING_PROFILE_03` | the link is not in the owner's library, or not on this Ring; **only** that now | refresh the editor |
| 400 | `E_RING_PROFILE_05` | a link's `value` does not match its `type` (was `E_RING_PROFILE_03`) | inline at the link, message from the server |
| 404 | `E_RING_PROFILE_06` | the info block is not in the owner's library, or not on this Ring (was `E_RING_PROFILE_03`) | refresh the editor |
| 409 | `E_CONNECTION_REQUEST_03` | they asked you first; the body now carries their `requestId` | open s46 for that request, no refetch needed |

## Rules the UI must respect

- Read `errorCode`, never `ErrorCode`: the PascalCase name is internal and is never sent.
- Read `errorCode` as optional. A body without it is not malformed.
- Never branch on `message` or `error`. `error` changed with this delivery (it read `HttpException` on domain errors and `Bad Request`, with a space, on validation failures) and may change again.
- Refresh the session only on a 401 **without** `errorCode`. A 401 with `E_AUTH_04`, `E_AUTH_03` or `E_AUTH_05` is never fixed by a refresh.
- A 404 `E_USER_01` on an authenticated route means the account is gone: sign out.
- A code's meaning never changes and a retired code (`E_AUTH_02`, `E_USER_04`) never comes back.
- The workaround of reading every `E_RING_01` on create as "name taken" because the client never sends a refused type can go: the code now means only that.

## Not available yet

- Nothing. A structured `{ field, constraints }` validation shape is not planned for the MVP ([[S-87 Error Contract Story]] S8).

## Checklist

- [ ] The parser reads `errorCode` (optional) and ignores unknown keys.
- [ ] The switch on `errorCode` replaces the status-plus-endpoint guesses.
- [ ] `E_RING_11`, `E_RING_PROFILE_05`, `E_RING_PROFILE_06` have their own copy.
- [ ] The 401 refresh rule keys on the absence of `errorCode`.
- [ ] s46 opens from the `requestId` on `E_CONNECTION_REQUEST_03`.
