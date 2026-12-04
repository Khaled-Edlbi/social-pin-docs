---
id: BI-28
type: backend-integration
module: events
feature: post-event
status: current
scope: feature
screens: [s62, s46, s16]
depends: ["BD-25 Post-Event Backend Delivery"]
affects: ["FR-25 Post-Event Frontend Requirements", "FD-29 Post-Event Frontend Delivery"]
related: ["S-62 Post-Event Story", "BI-08 Rings Backend Integration", "BI-16 Connections Backend Integration", "BI-25 Event Ring Auto-creation Backend Integration", "D-45 Each attendee owns their own Event Ring", "D-51 A lead is someone who connected or met", "GET /events/:id/summary", "GET /connections/requests", "POST /connections/requests", "POST /rings/:id/disposition", "GET /rings", "GET /rings/:id", E_EVENT_01, E_RING_02, E_RING_07, E_RING_10]
pending: []
created: 2026-12-03
updated: 2026-12-04
tags: [backend-integration, backend-integration/current, module/events, layer/backend]
---

# 🔌 Post-Event · Backend Integration

**Feature:** [[F-25 Post-Event]] · **Backend:** [[BD-25 Post-Event Backend Delivery]] · **Read first:** [[Frontend Contract]], [[Frontend API Guide]]

How the app builds the recap s62 after an event: the numbers, the follow-ups and the Event Ring's choice, as on backend `main` `b0a41db`. All routes under `/api/v1`, signed in. Every number is a count worked out by the server; none names a person. Error bodies carry `errorCode` (camelCase).

## Screens → calls

| Screen | The user does | Calls |
|---|---|---|
| [[Screen Index#s62|s62]] The recap | opens it (My Rings "Decide", the Ring page's banner) | `GET /events/:id/summary` |
| s62, while `PENDING` | comes back to it | `GET /events/:id/summary` again, on focus (not polled) |
| s62 → [[Screen Index#s46|s46]] Follow-ups | taps *Review* | `GET /connections/requests?direction=incoming&eventId=:id` → the accept sheet ([[BI-16 Connections Backend Integration]]) |
| s62 "Event ended" | keeps, merges or lets go of the Event Ring | `GET /rings/:eventRingId`, `GET /rings` (merge targets), `POST /rings/:id/disposition` ([[BI-08 Rings Backend Integration]]) |
| s53 Event mode | sends a request to someone at the event | `POST /connections/requests` with `eventId` (so it counts for the recap) |

## Flow

1. **Open the recap.** `GET /events/:id/summary`. Before the event's `endsAt` it answers `status: "PENDING"` with the three counts `null`: show "Your numbers are on their way", and the follow-ups and the Ring choice anyway.
2. **The first open after the end** works the numbers out and stores them; from then on `status: "READY"` with `generatedAt`. There is no job at the event's end: the first open is the trigger, so a `PENDING` recap turns `READY` on the next open after `endsAt`.
3. **Follow-ups.** `pendingRequests` is read live on every open (it drops as I answer them). Hide the panel at 0; *Review* lists them with the `eventId` filter, whose `meta.total` is the same number.
4. **The Ring choice.** Offer it while my Event Ring is `isTemporary`, `disposition: "UNDECIDED"` and past `expiresAt` (`eventRingId` from `GET /events/:id` → `myRegistration`, [[BI-25 Event Ring Auto-creation Backend Integration]]); read the Ring with `GET /rings/:id`, never `GET /views/ring/:ringId`. Nothing new on the backend here: it is BI-08's disposition.
5. **The exhibitor.** `booth` is not `null` only for someone on the team of an approved stand at the event; show Scans, Meetings and Leads. *Export leads* is the owner's, on s65: `GET /businesses/:id/events/:eventId/leads.csv` ([[BI-27 Exhibitor Backend Integration|BI-27]], since backend `main` `3f453a7`). The leads list there leaves out blocks and inactive accounts, so its `total` can be lower than `booth.leads`.

## Shapes that matter

`GET /events/:id/summary`, an attendee, after the event:

```json
{ "status": "READY", "newConnections": 14, "meetingsHeld": 3, "badgeScansOfMe": 27,
  "pendingRequests": 5, "booth": null, "generatedAt": "2026-12-15T09:12:44.000Z" }
```

Before the end, someone on a booth team:

```json
{ "status": "PENDING", "newConnections": null, "meetingsHeld": null, "badgeScansOfMe": null,
  "pendingRequests": 2, "booth": { "scans": null, "meetings": null, "leads": null }, "generatedAt": null }
```

| Field | Counts |
|---|---|
| `newConnections` | requests sent from the event, either way, accepted when the summary was stored |
| `meetingsHeld` | meetings at the event I took part in, completed, or scheduled and over (not declined, not absent) |
| `badgeScansOfMe` | scans of my Event Ring's badge |
| `pendingRequests` | the event's requests still waiting on me, live |
| `booth.scans` | the stand's opens: the same number the booth analytics call `ringOpens`, not their `qrScans` (the company badge's scans), [[BI-27 Exhibitor Backend Integration\|BI-27]]; since backend `main` `7b1af11` the company's owner and team opening their own stand are left out (before, only the owner) |
| `booth.meetings` | meetings held at the event by anyone on the team |
| `booth.leads` | people who connected with or met the team at the event, each once, never the team ([[D-51 A lead is someone who connected or met|D-51]]) |

Sending from event mode: `POST /connections/requests { "qrToken" | "pinName" | "againFor", "note"?, "eventId"? }`. The request is tagged with the event only while both people are at it (my live Event Ring, and the person I asked shown to me in event mode, no block); otherwise it is sent untagged, never refused. Nothing the sender gets back says which way it went ([[B-33 A request is tagged with the event when the other person is not at it|B-33]], backend `main` `60a52c3`): the send answer and the Sent list carry how I addressed them (`PIN_NAME`, `SCAN`, `PINCAST`), never `EVENT`. The person asked sees `source: "EVENT"` on a tagged request in Incoming, and a tagged request, once accepted, makes a connection with `source: "EVENT"` for both.

## State to keep on the client

- Cache keys: `event:{id}:summary`, `rings:list`, `ring:{id}`; never `ringView:{id}` here.
- Refetch the summary on open and on focus while `PENDING`; `GET /rings` after a disposition.
- Pass `eventId` on every request sent from event mode, or it never counts for the recap.

## Errors to handle

| Status | ErrorCode | Meaning | Show |
|---|---|---|---|
| 400 | — (validation) | `:id` or `eventId` not a UUID, or `eventId` on `GET /connections/requests` with `direction=sent` (incoming only) | client bug |
| 404 | `E_EVENT_01` | the event is gone or unpublished, or I neither registered for it nor am on a booth team there (one body for all) | the recap without numbers; the Ring choice still works |
| 400 | `E_RING_07` | merge target not another of my Rings | "That Ring can't take them. Choose another of your Rings." |
| 404 | `E_RING_02` | the Ring is gone or not mine | "This Ring is no longer available"; refresh My Rings |
| 409 | `E_RING_10` | not a temporary Ring whose window has ended (kept already, or not ended yet) | refresh My Rings |
| 401 | — | the access token lapsed (`E_AUTH_04` is the refresh token's) | refresh, else sign in again |

## Rules the UI must respect

- Never work out a count on the phone, and never name who scanned me: the route has no names.
- The recap is read through the registration, not the Event Ring: it still answers after the Ring is kept, merged or let go.
- The business Ring gets no disposition; only the member's own Event Ring.
- A request sent from event mode without `eventId`, or between two people not both at the event, is not one of the event's: it never shows in the follow-ups.
- Never show the sender whether a request they sent from event mode was tagged: there is no field for it, and the Sent list takes no `eventId` filter (400).

## Not available yet

- Requests sent before `b0a41db` carry no event: they count nowhere in the recap.

## Checklist

- [ ] The recap reads `GET /events/:id/summary` and shows `PENDING` without blocking the Ring choice.
- [ ] Event mode sends `eventId` on `POST /connections/requests`.
- [ ] *Review* lists `direction=incoming&eventId=` and hides at `pendingRequests: 0`.
- [ ] The exhibitor tiles read `booth`; nothing shows when it is `null`.
- [ ] `E_EVENT_01` keeps the Ring choice working.
