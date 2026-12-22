---
id: BD-35
type: backend-delivery
module: platform
feature: error-contract
status: done
scope: feature
screens: []
depends: ["FR-35 Error Contract Frontend Requirements", "S-87 Error Contract Story"]
affects: ["FR-35 Error Contract Frontend Requirements", "BI-18 Error Contract Backend Integration", "Frontend API Guide", "API Conventions", "Spec Map", "BD-11 Rings Backend Delivery", "BI-08 Rings Backend Integration", "BD-10 Ring Projection Backend Delivery", "BI-07 Ring Projection Backend Integration", "BD-14 Connections Backend Delivery", "BI-16 Connections Backend Integration"]
related: ["F-35 Error Contract", "Frontend Contract", "POST /rings", "E_RING_01", "E_RING_11"]
created: 2026-10-15
updated: 2026-11-11
tags: [backend-delivery, backend-delivery/done, module/platform, layer/backend]
---

# ✅ Error Contract · Backend Delivery

**Feature:** [[F-35 Error Contract]] · **Status:** Done · **Integration guide:** [[BI-18 Error Contract Backend Integration]] · **Requirements:** [[FR-35 Error Contract Frontend Requirements]] · **QA:** [[Error Contract QA Backend]]

What the backend shipped for this feature and how it works. The sum of this feature's task-level Backend Delivery notes (see the *Tasks* table below).

## Endpoints, tables and code

**Endpoints:** none (cross-cutting). Every route's error body changed.

**Tables / models:** none.

**Code:** `src/common/filters/all-exceptions.filter.ts` (+ `all-exceptions.filter.spec.ts`), `src/common/enums/error-code.enum.ts`; the split touched `src/modules/ring/ring.service.ts` and `src/modules/ring-profile/ring-profile.service.ts`.

## How it works

- Services throw `new HttpException({ ErrorCode: ErrorCode.E_RING_02, message: 'Ring not found' }, HttpStatus.NOT_FOUND)`. Every code lives in the one enum, numbered per domain, never reused after retirement.
- `AllExceptionsFilter` catches everything and writes `{ statusCode, errorCode?, message, error, path, timestamp }`:
  - **`errorCode`** is the code the service threw, under its wire name (camelCase). It is set only when the exception carried one, so a validation failure, a plain 401 (missing or expired access token) and a 500 have none. The internal key `ErrorCode` never reaches a client.
  - **`error`** is the name of the status (`BadRequest`, `Unauthorized`, `Forbidden`, `NotFound`, `Conflict`, `TooManyRequests`, `InternalServerError`), for every error, never the exception class. Clients do not branch on it.
  - **What a service puts beside its code travels with it**: today that is `requestId` on 409 `E_CONNECTION_REQUEST_03`. An exception with no code sends nothing extra, and a thrown payload can never overwrite the keys the filter writes itself.
- Validation failures (the global `ValidationPipe`, `whitelist` + `forbidNonWhitelisted`) arrive as a `BadRequestException` whose `message` is a **string array**, one entry per failed constraint; unknown body keys are a 400. No `errorCode` (S8).
- Prisma errors never reach the body: anything that is not an `HttpException` becomes a 500 `"Internal server error"` and is logged.
- **One code, one meaning.** Two codes carried more than one; each extra meaning got a new number and the old code kept its first meaning, so no number was retired or reassigned (S11):

| Meaning | Status | Was | Now |
|---|---|---|---|
| another Ring of yours has this name (create, rename, copy) | 409 | `E_RING_01` | `E_RING_01` |
| the Ring type is created by its own flow (`EVENT`, `MINI_EVENT`, `MEETING` on `POST /rings`) | 400 | `E_RING_01` | **`E_RING_11`** |
| the link is not in the owner's library (or, for a delegated admin, not on this Ring) | 404 | `E_RING_PROFILE_03` | `E_RING_PROFILE_03` |
| the link's `value` does not match its `type` | 400 | `E_RING_PROFILE_03` | **`E_RING_PROFILE_05`** |
| the info block is not in the owner's library (or not on this Ring) | 404 | `E_RING_PROFILE_03` | **`E_RING_PROFILE_06`** |

A link or info block id from another account or another Ring still answers the same "not found" as one that never existed (S10).

### What exists

- The enum, 78 codes across AUTH, USER, PROFILE, RING, RING_MEMBER, RING_INVITATION, RING_JOIN_CODE, RING_JOIN_REQUEST, RING_PROFILE, RING_ACCESS, BADGE, CONNECTION, CONNECTION_REQUEST, BLOCK, FILE and ADMIN; `E_AUTH_02` and `E_USER_04` are retired with the password (kept in the enum, never reused).
- The filter and the one body shape, with `errorCode`; `configureApp` wires it for the app and for every e2e spec.
- [[S-87 Error Contract Story]] S1–S11, backend side: S2 and S4–S8 (the code on the wire), S3 and S9–S11 (the split).

### Gaps

- None in the contract. The e2e assertions for the new body are written but were not run for this delivery (they need a disposable, seeded database); the filter is covered by its unit spec.

## Log

- 2026-10-18 · split out of [[F-35 Error Contract]] when the vault moved to layers
- 2026-10-29 · [[FR-35 Error Contract Frontend Requirements]] approved (branch `tickets/backend/M-08-platform/F-35-error-contract/FR-35-accepted`); this note is no longer blocked by it. Next: Error Contract · S4–S8, `errorCode` on the body.
- 2026-11-11 · backend `main` `3cef5d7` (merge of `BD-35/common/error-code-on-the-wire`, `70068f3` and `cbe617c`; local `main`, not pushed yet) · [[S-87 Error Contract Story|Error Contract · S4–S8]] and [[S-87 Error Contract Story|S9–S11]] shipped: `errorCode` on every domain error, `error` names the status, `requestId` on 409 `E_CONNECTION_REQUEST_03`; new codes `E_RING_11`, `E_RING_PROFILE_05`, `E_RING_PROFILE_06`. No endpoint, no table. [[BI-18 Error Contract Backend Integration]] written, `current`; [[FR-35 Error Contract Frontend Requirements]] rows ✅; [[Frontend API Guide]], [[API Conventions]], [[Spec Map]] updated; the Rings, Ring Projection and Connections delivery and integration notes updated for the new codes and the `requestId`.
