---
id: BI-27
type: backend-integration
module: events
feature: exhibitor
status: current
scope: feature
screens: [s63, s72]
depends: ["BD-24 Exhibitor Backend Delivery"]
affects: ["FR-24 Exhibitor Frontend Requirements", "FD-28 Exhibitor Frontend Delivery"]
related: ["S-59 Exhibitor Story", "BI-21 Companies Backend Integration", "BI-03 Files Upload Backend Integration", "POST /businesses", "PATCH /businesses/:id", "POST /businesses/:id/finish", "GET /businesses/:id", "E_BUSINESS_01", "E_BUSINESS_05", "E_BUSINESS_07", "E_BUSINESS_08", "E_FILE_04"]
pending: []
created: 2026-12-03
updated: 2026-12-03
tags: [backend-integration, backend-integration/current, module/events, layer/backend]
---

# 🔌 Exhibitor · Backend Integration

**Feature:** [[F-24 Exhibitor]] · **Backend:** [[BD-24 Exhibitor Backend Delivery]] · **Read first:** [[Frontend Contract]], [[Frontend API Guide]]

How the app calls the business account setup (s63, [[S-59 Exhibitor Story|S-59 S1]]), as on backend `main` `490c16c` (pushed 2026-12-03). The rest of the exhibitor's side (the stand team, the booth, *Discoverable*, analytics and leads) is not built: *Not available yet*. The company's reads (My companies, Company detail) are [[BI-21 Companies Backend Integration|BI-21]]'s.

## Screens → calls

| Screen | The user does | Calls |
|---|---|---|
| [[Screen Index#s72|s72]] My companies | taps *Business account* with no business (`meta.ownedBusinessStatus` `null`, [[BI-21 Companies Backend Integration\|BI-21]]) | nothing: opens the setup at step 1 |
| [[Screen Index#s63|s63]] Setup, step 1 | fills the name and website (industry and activity if step 1 has them), *Next* | `POST /businesses` → keep `businessId` |
| s63, a later step | fills that step's fields, *Next* | `PATCH /businesses/:id` with the step's fields and `setupStep` |
| s63, logo, video, files | picks a file | `POST /files` ([[BI-03 Files Upload Backend Integration\|BI-03]]) first, then its id in `PATCH` (`logoFileId`, `fileIds[]`) |
| s63, last step | taps *Finish* | `POST /businesses/:id/finish` |
| s72 | taps "Finish setting up {name}" (`meta.ownedBusinessStatus` `DRAFT`) | `GET /businesses/:id` for `meta.ownedBusinessId` → reopen at `setup.setupStep + 1` |
| s63, after *Finish* | sees the Ring form | `GET /businesses/mine` and `GET /rings` again |

## Flow

1. **Step 1.** `POST /businesses { name, website, industry?, activity? }` → 201 `{ businessId, ringId, status: "DRAFT" }`. The company and its card Ring exist from here, both or neither. Never create the Ring yourself.
2. **Each later step.** `PATCH /businesses/:id` with only that step's fields and `setupStep` (the step just done) → 200, the owner's detail (as `GET /businesses/:id`), whose `setup.missing` says what *Finish* would still refuse for.
3. **Finish.** `POST /businesses/:id/finish` → 201 `{ businessId, ringId, status: "ACTIVE" }`. On 400 `E_BUSINESS_08`, go to the step that holds `missing[0]` and mark each field `missing` names.
4. **Reopening.** `GET /businesses/:id` → read `setup` and reopen at the step after `setup.setupStep`, with the fields filled.

## Shapes that matter

`POST /businesses`, request and 201:

```json
{ "name": "Acme Robotics", "website": "acme.io", "industry": "Robotics", "activity": "Warehouse automation" }
```

```json
{ "businessId": "3f0c…", "ringId": "9a21…", "status": "DRAFT" }
```

`PATCH /businesses/:id`, any subset (a field left out is untouched; a list replaces the stored one, `[]` empties it; `null` clears `industry`, `activity`, `address`, `phone`, `email`, `poBox`, `about`, `logoFileId`, `videoUrl`, and is a 400 on the others):

```json
{
  "tags": ["robotics", "logistics"],
  "address": "Hall 4, Dubai Silicon Oasis",
  "phone": "+971501234567",
  "email": "hello@acme.io",
  "poBox": "12345",
  "socialLinks": ["https://linkedin.com/company/acme"],
  "about": "We build warehouse robots.",
  "logoFileId": "c7d2…",
  "videoUrl": "https://youtu.be/…",
  "fileIds": ["e1a0…"],
  "setupStep": 3
}
```

`setup` on `GET /businesses/:id` (and the `PATCH` answer), the owner's only, `null` for anyone else:

```json
"setup": {
  "status": "DRAFT",
  "setupStep": 3,
  "website": "acme.io",
  "industry": "Robotics",
  "activity": "Warehouse automation",
  "about": null,
  "tags": ["robotics", "logistics"],
  "address": "Hall 4, Dubai Silicon Oasis",
  "phone": "+971501234567",
  "email": "hello@acme.io",
  "poBox": "12345",
  "socialLinks": ["https://linkedin.com/company/acme"],
  "videoUrl": null,
  "fileIds": ["e1a0…"],
  "missing": ["about"]
}
```

The name and the logo are the detail's own `name` and `logoFileId` ([[BI-21 Companies Backend Integration|BI-21]]). `missing` is always `[]` once `ACTIVE`.

`E_BUSINESS_08`, 400:

```json
{ "statusCode": 400, "errorCode": "E_BUSINESS_08", "message": "The business setup is not complete", "missing": ["industry", "about"] }
```

**Required for *Finish*, in the setup's order:** `name`, `website`, `industry`, `email`, `about`. `missing` keeps that order, so `missing[0]` is the earliest step to open.

## State to keep on the client

- `businessId` from step 1 (also `meta.ownedBusinessId` on `GET /businesses/mine`); cache key `business:{id}`, dropped on sign-out.
- The step to reopen comes from `setup.setupStep`, never from local storage.

## Errors to handle

The body carries `errorCode` (camelCase) beside `message`.

| Status | ErrorCode | Meaning | Show |
|---|---|---|---|
| 409 | `E_BUSINESS_07` | I already own a business, draft or active (also under review, rejected or suspended) | "You already have a business account"; refetch `GET /businesses/mine` and open it, or reopen its draft |
| 400 | `E_BUSINESS_08` | *Finish* with required fields empty; `missing` names them | go to the step holding `missing[0]`, each field marked |
| 400 | `E_FILE_04` | the logo or a file is not one of mine | "Choose a file you uploaded" |
| 403 | `E_BUSINESS_05` | part of the company, not its owner | hide the owner's controls |
| 404 | `E_BUSINESS_01` | no such business, someone else's draft, or not part of it | "You're no longer part of this company" |
| 400 | — (validation) | a field too long, a bad URL or phone, `null` on a field that can't be cleared | the field's own message |
| 401 | — | the access token lapsed (a plain 401 with no code) | refresh, then sign in again |

## Rules the UI must respect

- **Save each step when it's done**, never on every keystroke; a step that fails to save stays open with "Couldn't save. Try again."
- Send only the step's fields; a list sent replaces the stored one.
- `setupStep` only ever goes up: sending a lower one is ignored, so going back to an earlier step and saving it keeps the draft where it was.
- **Upload first** (`POST /files`), then send the file's id.
- *Finish* is safe to repeat: on an `ACTIVE` business it changes nothing and answers the same 201.
- **A draft's Ring is in the owner's `GET /rings`** before *Finish*, with no members. Whether My Rings should show it is not decided ([[S-59 Exhibitor Story|S-59]], *Open questions*).
- **A company under review, rejected or suspended** is 404 `E_BUSINESS_01` on `GET /businesses/:id`, `PATCH` and *Finish*, its owner included; only `meta.ownedBusinessStatus` on `GET /businesses/mine` tells the owner it exists. What *Business account* reads then is not decided (S-59, *Open questions*).
- Renaming the company does not rename its Ring.

## Not available yet

- The stand team, each with their own Event Ring and pass; an accepted company Ring invitation making a team member → [[S-59 Exhibitor Story|S-59 S2]]
- The organizer's invitations, the booth, the payment status, file requests → S-59 S3
- *Discoverable via Gemma* → S-59 S5
- Booth analytics, leads, the leads CSV → S-59 S6

## Checklist

- [ ] Step 1 creates the business once; a second attempt shows the "already have one" state
- [ ] Each step saves on *Next* with `setupStep`; a failed save keeps the step open
- [ ] Reopening a draft lands on the step after `setup.setupStep`, fields filled
- [ ] *Finish* with a field missing opens the step of `missing[0]`
- [ ] After *Finish*: `GET /businesses/mine` and `GET /rings` refetched, the Ring-forming motion once
