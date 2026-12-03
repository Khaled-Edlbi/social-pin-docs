---
id: BI-27
type: backend-integration
module: events
feature: exhibitor
status: current
scope: feature
screens: [s56, s63, s72]
depends: ["BD-24 Exhibitor Backend Delivery"]
affects: ["FR-24 Exhibitor Frontend Requirements", "FD-28 Exhibitor Frontend Delivery"]
related: ["S-59 Exhibitor Story", "BI-21 Companies Backend Integration", "BI-03 Files Upload Backend Integration", "BI-26 Events During Backend Integration", "POST /businesses", "PATCH /businesses/:id", "POST /businesses/:id/finish", "GET /businesses/:id", "GET /businesses/:id/events/:eventId/team", "PUT /businesses/:id/events/:eventId/team", "E_BUSINESS_01", "E_BUSINESS_05", "E_BUSINESS_07", "E_BUSINESS_08", "E_BUSINESS_09", "E_EXHIBITOR_02", "E_EXHIBITOR_03", "E_EXHIBITOR_04", "E_EVENT_01", "E_FILE_04"]
pending: []
created: 2026-12-03
updated: 2026-12-03
tags: [backend-integration, backend-integration/current, module/events, layer/backend]
---

# 🔌 Exhibitor · Backend Integration

**Feature:** [[F-24 Exhibitor]] · **Backend:** [[BD-24 Exhibitor Backend Delivery]] · **Read first:** [[Frontend Contract]], [[Frontend API Guide]]

How the app calls the business account setup (s63, [[S-59 Exhibitor Story|S-59 S1]], since backend `main` `490c16c`) and the team on the stand (s63, S2, since `5ba81b1`; both pushed 2026-12-03). The rest of the exhibitor's side (the booth, *Discoverable*, analytics and leads) is not built: *Not available yet*. The company's reads (My companies, Company detail) are [[BI-21 Companies Backend Integration|BI-21]]'s.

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
| s63 Team | invites a colleague | the Ring invitation to the company's card Ring (`cardRingId`), [[BI-17 Ring Invitations & Join Backend Integration\|BI-17]]; accepting it puts them on the team |
| s63 Team on the stand, for an event | opens it | `GET /businesses/:id/events/:eventId/team` |
| s63 Team on the stand | adds or removes people, saves | `PUT /businesses/:id/events/:eventId/team { userIds }`, the whole list |
| [[Screen Index#s56\|s56]] Pass, for a stand member | opens the pass | `POST /rings/:eventRingId/pass` as any attendee ([[BI-26 Events During Backend Integration\|BI-26]]); `levelLabel` reads "Exhibitor · {company}" |

## Flow

1. **Step 1.** `POST /businesses { name, website, industry?, activity? }` → 201 `{ businessId, ringId, status: "DRAFT" }`. The company and its card Ring exist from here, both or neither. Never create the Ring yourself.
2. **Each later step.** `PATCH /businesses/:id` with only that step's fields and `setupStep` (the step just done) → 200, the owner's detail (as `GET /businesses/:id`), whose `setup.missing` says what *Finish* would still refuse for.
3. **Finish.** `POST /businesses/:id/finish` → 201 `{ businessId, ringId, status: "ACTIVE" }`. On 400 `E_BUSINESS_08`, go to the step that holds `missing[0]` and mark each field `missing` names.
4. **Reopening.** `GET /businesses/:id` → read `setup` and reopen at the step after `setup.setupStep`, with the fields filled.
5. **The team.** The owner invites colleagues to the company's **card Ring** (`cardRingId` on `GET /businesses/:id`) with the Ring invitations of [[BI-17 Ring Invitations & Join Backend Integration|BI-17]]. Accepting puts them on the team, once the company is `ACTIVE`; nothing else does (not a join code, not a join request, not an invitation to another company Ring). Refetch `GET /businesses/:id` to see them.
6. **The team on the stand.** `GET /businesses/:id/events/:eventId/team` → who is on the stand (`members`) and who could be (`available`). Let the owner pick, then `PUT` the **whole** list as `{ userIds }`; the answer is the new state. Each person put on the stand is registered for the event as an exhibitor, with their own Event Ring and pass, no ticket: their Rings and their pass need a refetch on their own phone, not the owner's.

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

`GET /businesses/:id/events/:eventId/team` → 200 (and `PUT`'s answer):

```json
{
  "businessId": "3f0c…",
  "eventId": "7b44…",
  "exhibitorStatus": "DRAFT | PENDING_REVIEW | APPROVED | REJECTED | CANCELLED",
  "editable": true,
  "levelLabel": "Exhibitor · Acme Robotics",
  "members": [
    { "userId": "a1…", "isOwner": true, "onStandSince": "2026-12-03T10:00:00.000Z",
      "person": { "pinName": "omar", "displayName": "Omar", "headline": "Founder", "avatarUrl": "… | null" } }
  ],
  "available": [
    { "userId": "b2…", "isOwner": false, "onStandSince": null, "person": { "pinName": "lina", "displayName": "Lina", "headline": "Sales", "avatarUrl": null } }
  ]
}
```

`members` are on the stand, oldest first; `available` is the rest of the team, the owner first, then A to Z. `editable` is false unless the exhibitor is `APPROVED` and the event is published or live and not over: show the list read-only then. No Event Ring or registration id is sent.

`PUT /businesses/:id/events/:eventId/team`:

```json
{ "userIds": ["a1…", "b2…"] }
```

At most 50; duplicates count once; `[]` empties the stand. `E_BUSINESS_09` and `E_EXHIBITOR_04` name the people in `userIds`:

```json
{ "statusCode": 409, "errorCode": "E_EXHIBITOR_04", "message": "…", "userIds": ["b2…"] }
```

## State to keep on the client

- `businessId` from step 1 (also `meta.ownedBusinessId` on `GET /businesses/mine`); cache key `business:{id}`, dropped on sign-out.
- The step to reopen comes from `setup.setupStep`, never from local storage.
- The stand team by (business, event): cache key `stand:{businessId}:{eventId}`; refetch on open and use `PUT`'s answer as the new state. No optimistic save.

## Errors to handle

The body carries `errorCode` (camelCase) beside `message`.

| Status | ErrorCode | Meaning | Show |
|---|---|---|---|
| 409 | `E_BUSINESS_07` | I already own a business, draft or active (also under review, rejected or suspended) | "You already have a business account"; refetch `GET /businesses/mine` and open it, or reopen its draft |
| 400 | `E_BUSINESS_08` | *Finish* with required fields empty; `missing` names them | go to the step holding `missing[0]`, each field marked |
| 400 | `E_FILE_04` | the logo or a file is not one of mine | "Choose a file you uploaded" |
| 403 | `E_BUSINESS_05` | part of the company, not its owner | hide the owner's controls |
| 404 | `E_BUSINESS_01` | no such business, someone else's draft, or not part of it | "You're no longer part of this company" |
| 404 | `E_EVENT_01` | stand team: no such event, or one not published or live, or already over (`PUT`) | "This event isn't available" |
| 404 | `E_EXHIBITOR_02` | stand team: the company doesn't exhibit at this event | hide the stand team for this event |
| 409 | `E_EXHIBITOR_03` | stand team `PUT`: the exhibitor isn't approved yet | "Waiting for the organizer's approval"; refetch, show it read-only |
| 400 | `E_BUSINESS_09` | stand team `PUT`: someone listed isn't the owner or on the team; `userIds` names them | refetch, mark those people "No longer on your team" |
| 409 | `E_EXHIBITOR_04` | stand team `PUT`: someone listed is on another company's stand at this event, or registered in another role; `userIds` names them | mark those people "Already registered for this event" |
| 400 | — (validation) | a field too long, a bad URL or phone, `null` on a field that can't be cleared; more than 50 `userIds` | the field's own message |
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
- **Only an invitation to the card Ring** puts someone on the team; a join code or join request lets them into the Ring (and the company's list) but not onto a stand.
- **The stand is set as a whole list**: send everyone who should be on it, never a delta.
- **Taken off the stand, a person keeps their Event Ring** in their Rings, but event mode and the pass no longer open on it for them.
- **A visitor RSVP is taken over** by the stand: the person's existing registration becomes the stand's.
- **Leaving the company** takes the person off its stands at events not over yet.
- A stand member's pass shows `levelLabel` ("Exhibitor · {company}") and no price ([[BI-26 Events During Backend Integration|BI-26]]).

## Not available yet

- **An exhibitor record to set a stand for**: nothing in the app makes one yet (the organizer's side, [[F-49 Exhibitors & Booths]], and S3's accept), so `GET` answers 404 `E_EXHIBITOR_02` for every event except those set up by hand or by the seed
- Removing someone from the **team** (only from a stand), and a notification when put on or taken off a stand → S-59 S2
- The organizer's invitations, the booth, the payment status, file requests → S-59 S3
- *Discoverable via Gemma* → S-59 S5
- Booth analytics, leads, the leads CSV → S-59 S6

## Checklist

- [ ] Step 1 creates the business once; a second attempt shows the "already have one" state
- [ ] Each step saves on *Next* with `setupStep`; a failed save keeps the step open
- [ ] Reopening a draft lands on the step after `setup.setupStep`, fields filled
- [ ] *Finish* with a field missing opens the step of `missing[0]`
- [ ] After *Finish*: `GET /businesses/mine` and `GET /rings` refetched, the Ring-forming motion once
- [ ] Colleagues are invited to the card Ring; the team list refetched after
- [ ] The stand team saves the whole list; `editable: false` shows it read-only; `E_BUSINESS_09` and `E_EXHIBITOR_04` mark the people `userIds` names
- [ ] A stand member's pass shows `levelLabel` and no price
