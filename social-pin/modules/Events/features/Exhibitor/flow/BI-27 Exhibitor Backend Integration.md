---
id: BI-27
type: backend-integration
module: events
feature: exhibitor
status: current
scope: feature
screens: [s55, s56, s63, s64, s65, s72]
depends: ["BD-24 Exhibitor Backend Delivery"]
affects: ["FR-24 Exhibitor Frontend Requirements", "FD-28 Exhibitor Frontend Delivery"]
related: ["S-59 Exhibitor Story", "BI-21 Companies Backend Integration", "BI-03 Files Upload Backend Integration", "BI-26 Events During Backend Integration", "BI-28 Post-Event Backend Integration", "D-16 Files load from signed links that expire in 15 minutes", "D-51 A lead is someone who connected or met", "B-34 Discoverable switch turns on for any string", "POST /businesses", "PATCH /businesses/:id", "POST /businesses/:id/finish", "GET /businesses/:id", "GET /businesses/:id/events/:eventId/team", "PUT /businesses/:id/events/:eventId/team", "GET /businesses/:id/event-invitations", "POST /businesses/:id/event-invitations/:eventId/accept", "POST /businesses/:id/event-invitations/:eventId/decline", "PUT /businesses/:id/event-invitations/:eventId/file-requests/:requestId", "PATCH /businesses/:id/events/:eventId", "GET /businesses/:id/events/:eventId/analytics", "GET /businesses/:id/events/:eventId/leads", "GET /businesses/:id/events/:eventId/leads.csv", "POST /events/:id/exhibitors/:exhibitorId/views", "E_BUSINESS_01", "E_BUSINESS_05", "E_BUSINESS_07", "E_BUSINESS_08", "E_BUSINESS_09", "E_EXHIBITOR_01", "E_EXHIBITOR_02", "E_EXHIBITOR_03", "E_EXHIBITOR_04", "E_EXHIBITOR_05", "E_EVENT_01", "E_EVENT_04", "E_FILE_04"]
pending: []
created: 2026-12-03
updated: 2026-12-04
tags: [backend-integration, backend-integration/current, module/events, layer/backend]
---

# 🔌 Exhibitor · Backend Integration

> ⚠ Affected by [[BD-53 Event Settings & Templates Backend Delivery]] (2026-12-30): main ca2d955: an event carries its access, and a part the organizer switched off is absent (levels, sessions, speakers, stands); registering, ordering and the event badge can answer E_EVENT_REGISTRATION_06 or E_EVENT_MODULE_01. The shapes are in BI-35, In the app, and BI-32

**Feature:** [[F-24 Exhibitor]] · **Backend:** [[BD-24 Exhibitor Backend Delivery]] · **Read first:** [[Frontend Contract]], [[Frontend API Guide]]

How the app calls the business account setup (s63, [[S-59 Exhibitor Story|S-59 S1]], since backend `main` `490c16c`), the team on the stand (s63, S2, since `5ba81b1`), the booth (s64, s65, S3, since `056bbe7`; all three pushed 2026-12-03), *Discoverable via Gemma* (s64, S5, since `86a4826`, a JSON boolean only since `6dfabe5`) and booth analytics and leads (s65, S6, since `3f453a7`; the deck and video views, reported from the attendee's stand in event mode, s55, since `7b1af11`; S5, S6, the fix and the views on local `main`, not pushed yet). Not built: a paid booth's checkout: *Not available yet*. The company's reads (My companies, Company detail) are [[BI-21 Companies Backend Integration|BI-21]]'s.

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
| [[Screen Index#s64\|s64]], [[Screen Index#s65\|s65]] The booth | opens it | `GET /businesses/:id/event-invitations` (one row per event that invited the company) |
| s64 | accepts or declines the invitation | `POST /businesses/:id/event-invitations/:eventId/accept` or `…/decline` |
| s65 File requests | uploads a file for a request | `POST /files` ([[BI-03 Files Upload Backend Integration\|BI-03]]) first, then `PUT /businesses/:id/event-invitations/:eventId/file-requests/:requestId { fileId }` |
| s64 Discoverable via Gemma | turns the switch on or off | `PATCH /businesses/:id/events/:eventId { discoverable }`; its state is `discoverable` on the invitation row |
| s65 Booth analytics | opens it, picks a day | `GET /businesses/:id/events/:eventId/analytics?day=` |
| s65 Leads | opens the list, scrolls | `GET /businesses/:id/events/:eventId/leads?limit=&skip=` |
| s65 | taps *Export leads* | `GET /businesses/:id/events/:eventId/leads.csv` once, then the share sheet |
| [[Screen Index#s55\|s55]] The stand, in event mode (an **attendee**, not the company) | opens the stand's deck or plays its video | `POST /events/:id/exhibitors/:exhibitorId/views { kind: "DECK" \| "VIDEO" }`, once per open, alongside opening it |

## Flow

1. **Step 1.** `POST /businesses { name, website, industry?, activity? }` → 201 `{ businessId, ringId, status: "DRAFT" }`. The company and its card Ring exist from here, both or neither. Never create the Ring yourself.
2. **Each later step.** `PATCH /businesses/:id` with only that step's fields and `setupStep` (the step just done) → 200, the owner's detail (as `GET /businesses/:id`), whose `setup.missing` says what *Finish* would still refuse for.
3. **Finish.** `POST /businesses/:id/finish` → 201 `{ businessId, ringId, status: "ACTIVE" }`. On 400 `E_BUSINESS_08`, go to the step that holds `missing[0]` and mark each field `missing` names.
4. **Reopening.** `GET /businesses/:id` → read `setup` and reopen at the step after `setup.setupStep`, with the fields filled.
5. **The team.** The owner invites colleagues to the company's **card Ring** (`cardRingId` on `GET /businesses/:id`) with the Ring invitations of [[BI-17 Ring Invitations & Join Backend Integration|BI-17]]. Accepting puts them on the team, once the company is `ACTIVE`; nothing else does (not a join code, not a join request, not an invitation to another company Ring). Refetch `GET /businesses/:id` to see them.
6. **The team on the stand.** `GET /businesses/:id/events/:eventId/team` → who is on the stand (`members`) and who could be (`available`). Let the owner pick, then `PUT` the **whole** list as `{ userIds }`; the answer is the new state. Each person put on the stand is registered for the event as an exhibitor, with their own Event Ring and pass, no ticket: their Rings and their pass need a refetch on their own phone, not the owner's.
7. **The booth.** `GET /businesses/:id/event-invitations` → the invitations, latest event first. For an `INVITED` row: *Accept* → `POST …/accept`; a free booth (`boothPrice` `"0.00"`) answers the row `ACCEPTED`, and the stand team becomes `editable`; **a paid booth answers 403 `E_EVENT_04` today**: show "Not on sale yet" and keep the row as it was. *Decline* → `POST …/decline`. Either answer is final. Use the answer as the new row.
8. **A file per request.** `POST /files` → `fileId`, then `PUT …/file-requests/:requestId { fileId }` → the request with `file { name, url }`. Sending another file replaces it.
9. **Discoverable.** Read `discoverable` on the invitation row; `PATCH /businesses/:id/events/:eventId { "discoverable": true | false }` → `{ businessId, eventId, discoverable }`, the new state.
10. **Analytics and leads.** `GET …/analytics` (today by default; `days` lists the event's days for the picker, `?day=` one of them) and `GET …/leads` paged; *Export leads* fetches `…/leads.csv` once and hands the file to the share sheet.
11. **Deck and video views** (the attendee's app, on s55). When the attendee opens the stand's deck or plays its video, send `POST /events/:id/exhibitors/:exhibitorId/views` with `{ "kind": "DECK" }` or `{ "kind": "VIDEO" }`, fire and forget: open the material whatever the answer. The server cannot see a deck or video load, so a view the app does not report is never counted.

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

`GET /businesses/:id/event-invitations?limit=&skip=` → 200 (the house envelope, `limit` 20 by default, at most 50); a row is also the answer of accept and decline:

```json
{
  "data": [
    {
      "eventId": "54227ce3…",
      "eventName": "TechSummit '26",
      "dates": { "startsAt": "2026-12-14T06:00:00.000Z", "endsAt": "2026-12-15T15:00:00.000Z", "timezone": "Asia/Beirut" },
      "status": "INVITED | ACCEPTED | DECLINED",
      "boothPrice": "900.00",
      "currency": "USD",
      "payment": { "status": "NONE" },
      "booth": { "code": "A07", "hall": "Main hall" },
      "discoverable": false,
      "fileRequests": [
        { "id": "…051", "label": "Trade licence", "dueAt": "2026-12-09T00:00:00.000Z", "file": null }
      ]
    }
  ],
  "meta": { "total": 1 }
}
```

`boothPrice` is a decimal string, `"0.00"` a free booth, whose `currency` may be `null`. `payment.status` is `NONE | PAID | SIMULATED | FAILED`, always `NONE` today. `booth` is `null` until the organizer assigns it. File requests come soonest `dueAt` first, those with none last.

`PUT …/file-requests/:requestId`:

```json
{ "fileId": "c7d2…" }
```

→ 200 the one request; `url` is a signed link for 15 minutes ([[D-16 Files load from signed links that expire in 15 minutes|D-16]]): fetch it when shown, refetch the list when it lapses.

```json
{ "id": "…051", "label": "Trade licence", "dueAt": "2026-12-09T00:00:00.000Z", "file": { "name": "trade-licence.pdf", "url": "https://…/files/content/…" } }
```

`PATCH /businesses/:id/events/:eventId` takes **one JSON boolean**, required; a string (`"false"` too), a number, `null`, a missing field or another field is 400 validation and nothing changes ([[B-34 Discoverable switch turns on for any string|B-34]], fixed in `6dfabe5`):

```json
{ "discoverable": true }
```

```json
{ "businessId": "e000…032", "eventId": "54227ce3…", "discoverable": true }
```

`GET /businesses/:id/events/:eventId/analytics?day=2026-12-14` → 200, counts only:

```json
{
  "day": "2026-12-14",
  "timezone": "Asia/Beirut",
  "days": ["2026-12-14", "2026-12-15"],
  "qrScans": 12, "ringOpens": 30, "deckViews": 0, "videoViews": 0,
  "byHour": [ { "hour": 0, "qrScans": 0, "ringOpens": 0, "deckViews": 0, "videoViews": 0 } ]
}
```

`byHour` always has 24 rows, hours 0–23 in the event's timezone. `deckViews` and `videoViews` count the views attendees' apps report (since `7b1af11`); `ringOpens` and the views leave out the company's owner and team, `qrScans` leaves out only the owner. No field names a person.

`POST /events/:id/exhibitors/:exhibitorId/views` (an attendee in event mode), body `{ "kind": "DECK" | "VIDEO" }` and nothing else → 201:

```json
{ "counted": true }
```

`counted` is `false`, with nothing written, when the caller is the company's owner or on its team. That is the whole answer: no count, no id.

`GET /businesses/:id/events/:eventId/leads` → 200, paged with `limit` (20 by default, at most 50) and `skip`, newest first:

```json
{
  "data": [
    {
      "name": "Sara Azzam",
      "pinName": "SaraAz",
      "fields": { "headline": "Buyer", "company": "Retail Co", "phone": "+971501234567", "links": [{ "type": "WEBSITE", "label": "Site", "value": "https://retail.example" }] },
      "via": "CONNECTED",
      "at": "2026-12-14T10:12:00.000Z"
    }
  ],
  "meta": { "total": 1 }
}
```

`name` is `null` when the card the lead shows the owner has none; `pinName` is always there. `fields` holds only `headline`, `role`, `company`, `location`, `email`, `phone`, `links`, and **a key is absent** when that card doesn't show it: never assume a field. `via` is `CONNECTED | MET` (`MET` once meetings exist).

`GET …/leads.csv` → 200 `text/csv; charset=utf-8`, `Content-Disposition: attachment; filename="leads.csv"`: every lead, a header row `name,pinName,headline,role,company,location,email,phone,links,via,at`, empty cells for what the card doesn't show, CRLF, no BOM; a cell that could read as a spreadsheet formula starts with `'` (a phone `+971…` reads `'+971…`). Hand the bytes to the share sheet as they are.

## State to keep on the client

- `businessId` from step 1 (also `meta.ownedBusinessId` on `GET /businesses/mine`); cache key `business:{id}`, dropped on sign-out.
- The step to reopen comes from `setup.setupStep`, never from local storage.
- The stand team by (business, event): cache key `stand:{businessId}:{eventId}`; refetch on open and use `PUT`'s answer as the new state. No optimistic save.
- The invitations: `business:{id}:eventInvitations`, refetched on focus (the organizer can assign a booth or request a file at any time); accept, decline, a file and the switch each answer with the new state, so patch the cached row from the answer.
- Analytics `booth:{businessId}:{eventId}:analytics:{day}` and leads `booth:{businessId}:{eventId}:leads`, refetched on focus and on pull. The CSV is never cached. All dropped on sign-out.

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
| 404 | `E_EXHIBITOR_02` | booth routes: no invitation for this event, withdrawn by the organizer, the company not `ACTIVE`; a file for a declined invitation; the switch, analytics, leads: the company doesn't exhibit there | refetch the invitations; the row is gone |
| 404 | `E_EVENT_01` | accept or decline: the event is over (or one you can't open) | "This event has ended"; refetch |
| 409 | `E_EXHIBITOR_01` | accept or decline: the invitation is already answered | refetch, no error |
| 403 | `E_EVENT_04` | accept a **paid** booth: not on sale until the checkout exists | "Not on sale yet"; the row stays as it was |
| 404 | `E_EXHIBITOR_05` | file request `PUT`: no such request on this invitation | refetch the invitations |
| 400 | `E_FILE_04` | file request `PUT`: not my file | "Choose a file you uploaded" |
| 404 | `E_RING_ACCESS_01` | views: not at this event, or the stand not on my list ([[BI-26 Events During Backend Integration\|BI-26]]'s one body) | nothing: the view simply isn't counted; never block opening the material |
| 404 | `E_EVENT_01` | views: the event is no longer readable | nothing, as above |
| 400 | — (validation) | a field too long, a bad URL or phone, `null` on a field that can't be cleared; more than 50 `userIds`; `discoverable` not a JSON boolean; `?day=` not a real date; `limit` over 50; a view's `kind` not `DECK` or `VIDEO`, or any other field in its body | the field's own message |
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
- **An invitation is answered once.** Accepting a free booth approves the stand at once; declining cancels it, and a booth already assigned still shows.
- **No "Message the organizer"**: there is no call for it.
- **The booth shows when `booth` is not null**; before that, "Your booth is not assigned yet".
- **Discoverable is off by default**: read it from the row, never assume on. Send `true` or `false` as JSON booleans, never as strings. It only lets Smart Match suggest the stand; it never sends a meeting request.
- **Counts, never names**: nothing on analytics says who scanned, opened or viewed; never show a list of visitors.
- **Report a view once per open**, from the attendee's stand screen only, and never retry it: every call counts (no dedupe), so a retry loop inflates the company's numbers. Don't call it for the company's own people's previews; the server ignores them anyway (`counted: false`).
- **Leads show only what each person's card shows the company's owner**: render the keys present, nothing else; a lead with only a Pin name is normal.
- **Export the CSV as the server sent it**, once, through the share sheet; never build it on the phone.

## Not available yet

- **Invitations and stands come from the organizer's side**, the Dashboard ([[F-49 Exhibitors & Booths]]), not built: today only the seed makes them, so most companies see no invitation
- **Paying for a booth** through the shared checkout (an order, `payment.status` other than `NONE`) → [[F-27 Payments & Orders]]; until then a paid booth's accept is 403 `E_EVENT_04`
- **A view tied to one material**: a view carries the kind only, not which of the stand's `materials` was opened → S-59 S6 (a later `materialId`, optional)
- **"Met" leads**: every lead is `CONNECTED` until meetings exist → [[S-64 Meetings Story|S-64]]
- The organizer's review of a file (accepted or rejected) is not sent; no notification for invitations, booths or file requests
- Removing someone from the **team** (only from a stand), and a notification when put on or taken off a stand → S-59 S2

## Checklist

- [ ] Step 1 creates the business once; a second attempt shows the "already have one" state
- [ ] Each step saves on *Next* with `setupStep`; a failed save keeps the step open
- [ ] Reopening a draft lands on the step after `setup.setupStep`, fields filled
- [ ] *Finish* with a field missing opens the step of `missing[0]`
- [ ] After *Finish*: `GET /businesses/mine` and `GET /rings` refetched, the Ring-forming motion once
- [ ] Colleagues are invited to the card Ring; the team list refetched after
- [ ] The stand team saves the whole list; `editable: false` shows it read-only; `E_BUSINESS_09` and `E_EXHIBITOR_04` mark the people `userIds` names
- [ ] A stand member's pass shows `levelLabel` and no price
- [ ] The booth reads the invitations; accept and decline use the answer as the row; a paid booth's 403 `E_EVENT_04` shows "Not on sale yet"
- [ ] Each file request uploads with `POST /files` then `PUT`; the file's name shows; a lapsed link refetches
- [ ] The switch reads `discoverable` from the row and sends a JSON boolean
- [ ] Analytics show counts by day and hour only; leads render only the keys present; the CSV goes to the share sheet as sent
- [ ] On s55, opening the deck or the video sends one `…/views` call with its `kind`, never retried, and never blocks the material
