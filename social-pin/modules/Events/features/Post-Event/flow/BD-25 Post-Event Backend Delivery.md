---
id: BD-25
type: backend-delivery
module: events
feature: post-event
status: done
scope: feature
screens: [s62]
depends: ["FR-25 Post-Event Frontend Requirements"]
affects: ["BI-28 Post-Event Backend Integration"]
related: ["S-62 Post-Event Story", "D-45 Each attendee owns their own Event Ring", "D-51 A lead is someone who connected or met", "BD-14 Connections Backend Delivery", "BD-18 Badge & QR Backend Delivery", "BD-24 Exhibitor Backend Delivery", "GET /events/:id/summary", "GET /connections/requests", "POST /connections/requests", "POST /rings/:id/disposition", E_EVENT_01, E_RING_07, E_RING_10]
created: 2026-10-18
updated: 2026-12-03
tags: [backend-delivery, backend-delivery/done, module/events, layer/backend]
---

# ✅ Post-Event · Backend Delivery

**Feature:** [[F-25 Post-Event]] · **Status:** Done · **Integration guide:** [[BI-28 Post-Event Backend Integration]] · **Requirements:** [[FR-25 Post-Event Frontend Requirements]] · **QA:** [[QB-25 Post-Event QA Backend]]

What the backend shipped for this feature and how it works, as on backend `main` `b0a41db`, with the fix of [[B-33 A request is tagged with the event when the other person is not at it|B-33]] on local `main` `60a52c3` (not pushed).

## Endpoints, tables and code

**Endpoints**

| Method | Path | Auth | Who may call it |
|---|---|---|---|
| GET | `/events/:id/summary` | signed in | someone who held a registration for the event, or is on the team of an approved stand there; anyone else 404 `E_EVENT_01` |
| GET | `/connections/requests?direction=incoming&eventId=` | signed in | the target of the requests (the `eventId` filter is new, and incoming only: with `direction=sent` it is a validation 400 since B-33) |
| POST | `/connections/requests` | signed in | anyone; the new optional `eventId` tags the request with the event |
| POST | `/rings/:id/disposition` | signed in | the Ring's owner ([[BI-08 Rings Backend Integration|BI-08]]) |

**Tables / models:** `EventSummary` (written now: one row per event and user, `metrics` JSON, `generatedAt`); `connection_requests.event_id` (new, nullable, FK to `events`, `ON DELETE SET NULL`, indexed with `status`). Migration `20261203160000_connection_request_event`; its check that `event_id` is set only with `source = 'EVENT'` is dropped by `20261203190000_connection_request_event_any_source` (B-33), since a tagged request now keeps how it was addressed in `source`.

**Code:** `src/modules/event/event-summary.controller.ts`, `event-summary.service.ts`, `entities/event-summary.entity.ts`; `src/modules/connection/connection-request.service.ts` and its DTOs; `src/modules/ring-access/ring-access.service.ts` (`areAtEventTogether`, `isEventRegistrant`, `resolveEventExhibitorTeam`); `src/modules/ring/ring.service.ts` (the disposition).

### How it works

- **The trigger is the first open after the event's end.** Before `endsAt` the route answers `PENDING` with the three counts `null`; the first open at or after it works the numbers out and stores them in `EventSummary`, and every later open reads that row (`READY`, `generatedAt`). No job runs at the end: this build has no scheduler. Two first opens at once store one row (`skipDuplicates`); a stored row this build cannot read is worked out again.
- **Who reads it** is decided by the registration, not the Event Ring, so the recap survives the Ring being kept, merged or let go (D-45). One 404 `E_EVENT_01` body for an event that does not exist, is not published, or that the caller neither registered for nor exhibited at.
- **The counts, never names:** `newConnections` (requests tagged with the event, either way, accepted when stored), `meetingsHeld` (meetings at the event I took part in, completed or scheduled and over), `badgeScansOfMe` (scans of my Event Ring's badge), `pendingRequests` (read live on every open by the incoming list's own query builder, so it matches that list's `meta.total`).
- **The booth team** (the company's owner and `ACTIVE` team members of a stand the organizer approved; someone who only joined a company Ring is a customer, not the team) also gets `booth: { scans, meetings, leads }`: the stand's opens, meetings held at the event by anyone on the team, and leads as only the people who connected with or met the team, each once, never the team itself (D-51).
- **Tagging a request with the event:** `POST /connections/requests` with `eventId` tags it (`connection_requests.event_id`) only when, right now, the sender is at the event (their live Event Ring) **and the person asked** is one event mode shows them (at the event, active, no block either way): `areAtEventTogether` joins the person and the shown filter with `AND` (B-33; on `b0a41db` a spread let the filter's own `id` replace the person, so anyone else at the event was enough). Otherwise it is sent untagged and never refused.
- **The sender learns nothing from their own request** (B-33): `source` always stores how the request was addressed (`PIN_NAME`, `SCAN`, `PINCAST`, or the earlier request's for `againFor`), and `event_id` alone marks the tag. The sender's views (the send answer, 201 and 200, and `direction=sent`) show that stored source, never `EVENT`; the person asked sees `EVENT` on a tagged request (`direction=incoming`); accepting a tagged request makes a connection with `source: EVENT`. The Sent list takes no `eventId` filter (400), which would show the same thing. The recap's counts read `event_id`, never `source`, so they did not move.

### What exists

- S1, S5: the recap's numbers for the attendee and the booth team (`GET /events/:id/summary`).
- S2: the event's pending requests, as the count and as the list with the `eventId` filter.
- S3, S4: the disposition, unchanged.
- On `60a52c3`: 1962 unit tests pass and the type check is clean. On a scratch database all 27 migrations replay, and the e2e suite gives 71 of 75, the same 4 failures as on `main` before the fix (OTP guesses, the shared-with-me list, two `/docs` routes), none in this feature. No e2e test calls `POST /connections/requests` or `GET /events/:id/summary`: the tagging is covered by unit tests, and by QA's run. **Not checked yet:** the migrations are not applied to a shared database.

### Gaps

- *Export leads* (CSV) is [[BD-24 Exhibitor Backend Delivery|BD-24]]'s (S5).
- Requests sent before `b0a41db` carry no event, so they count nowhere in a recap. Requests tagged on `b0a41db` before the B-33 fix keep `source = 'EVENT'` (how they were addressed was never stored); none exists on a shared database.
- No job computes the numbers at the event's end; a recap nobody opens is never computed (by design of this build, not a story ask).

## Log

- 2026-10-18 · split out of [[F-25 Post-Event]] when the vault moved to layers
- 2026-12-03 · `tickets/backend/M-05-events/F-25-post-event/FR-25-accepted` · [[FR-25 Post-Event Frontend Requirements]] approved by khaled against backend `main` `f8b2e2f`: `todo` → `in-progress`, the gaps rewritten from the approved list (the summary route, the stored `EventSummary`, the event filter on incoming requests; the Gemma suggestions dropped); its 2026-11-30 flag cleared.
- 2026-12-03 · `event/F-25/post-event-summary` merged to `social_pin` `main` as `b0a41db` (commit `4ddd561`), pushed · S-62 S1, S2, S5 shipped: `GET /events/:id/summary`, the stored `EventSummary` (first open after the end), `eventId` on `POST /connections/requests` and the filter on `GET /connections/requests`; migration `20261203160000_connection_request_event` · `in-progress` → `done`; [[BI-28 Post-Event Backend Integration]] written `current`; FR-25's rows marked ✅; [[BI-16 Connections Backend Integration]] given the two `eventId` rows. Not applied to a database yet; e2e not run. Flagged [[FD-29 Post-Event Frontend Delivery]] (the recap's API is ready), [[FD-13 Connections Frontend Delivery]] (send `eventId` from event mode) and [[QB-15 Connections QA Backend]] (new rows).
- 2026-12-03 · `B-33/connection/event-tag-both-present` merged to `social_pin` local `main` as `7460c91` (commit `470cbf6`) and `60a52c3` (commit `bbb743e`), not pushed · fixes [[B-33 A request is tagged with the event when the other person is not at it|B-33]]: `areAtEventTogether` now checks the person asked; `source` keeps how the request was addressed and the sender never sees `EVENT` (the person asked does, and the connection once accepted); `eventId` on `GET /connections/requests` is incoming only (400 with `sent`); migration `20261203190000_connection_request_event_any_source` drops the `EVENT`-only check. B-33 `in-progress` → `ready`; [[BI-28 Post-Event Backend Integration]], [[BI-16 Connections Backend Integration]], [[Frontend API Guide]] and [[Database & Migrations]] updated. Flagged B-33 (ready for re-test: QB-25 B8, B9, QB-15 B107) and [[FD-13 Connections Frontend Delivery]] (the Sent list's `source`, no `eventId` on Sent).
