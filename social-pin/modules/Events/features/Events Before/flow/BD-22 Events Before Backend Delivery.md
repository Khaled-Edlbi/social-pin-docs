---
id: BD-22
type: backend-delivery
module: events
feature: events-before
status: done
scope: feature
screens: [s48, s49, s50, s51, s52]
depends: ["FR-22 Events Before Frontend Requirements", "S-49 Events Before Story"]
affects: ["BI-22 Events Before Backend Integration"]
related: ["BI-22 Events Before Backend Integration", "BD-21 Event Ring Auto-creation Backend Delivery", "BD-23 Events During Backend Delivery", "BD-27 Payments & Orders Backend Delivery", "D-07 Stripe for all four flows", "D-43 An organizer sees only what the attendee gave at registration", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-45 Each attendee owns their own Event Ring", "D-53 A freed team seat is reassigned or released and refunded", "F-46 Event Setup & Publishing", "F-47 Tickets & Registration", "API Conventions", "Ring Access Model", "GET /events", "GET /events/:id", "GET /events/:id/levels", "GET /events/:id/questions", "POST /events/:id/registrations", "E_EVENT_01", "E_EVENT_02", "E_EVENT_03", "E_EVENT_05"]
pending: ["[[FR-22 Events Before Frontend Requirements]]: S7 pay: POST /events/:id/orders, GET /orders/:id, POST /orders/:id/simulated-payment, E_EVENT_04", "[[FR-22 Events Before Frontend Requirements]]: S4 team booking: team-bookings, invitations accept and decline, the booker's view, reassign and release, the expiry and automatic release (D-53), E_EVENT_07, E_EVENT_08", "[[FR-22 Events Before Frontend Requirements]]: S8 badgeNumber"]
created: 2026-10-18
updated: 2026-12-01
tags: [backend-delivery, backend-delivery/done, module/events, layer/backend]
---

# ✅ Events Before · Backend Delivery

> ⚠ Affected by [[QB-22 Events Before QA Backend]] (2026-12-03): QB-22 Events Before QA Backend written and passing on backend main f8b2e2f (B1-B37, one run, no bug, nothing unmet). Not covered, not built: S4, S7, the badge number. For /backend

**Feature:** [[F-22 Events Before]] · **Status:** Done, with S4, S7 and the badge number pending · **Integration guide:** [[BI-22 Events Before Backend Integration]] · **Requirements:** [[FR-22 Events Before Frontend Requirements]] (approved 2026-12-01) · **Story:** [[S-49 Events Before Story]] (approved 2026-11-30, S1–S8) · **QA:** [[QB-22 Events Before QA Backend]]

What the backend has for this feature, as it is on the backend's `main` @ `01de38d` (2026-12-01, pushed to `origin` with `f8b2e2f` the same day), and what [[FR-22 Events Before Frontend Requirements]] still asks of it. **Two slices shipped:** the reads of the visitor's path (S1, S2, S3, S5) and the free RSVP with the attendee's own Event Ring (S6, S8). Paying, the team booking and the invitations are not built.

## Endpoints, tables and code

**Endpoints** (any signed-in user, `@AuthenticatedController('events')`):

| Method | Path | Story | What it does |
|---|---|---|---|
| GET | `/events` | S1 | `view=discover` (default): published events not ended, soonest first; `view=mine`: my registrations, past last with `isPast`. Filters `q`, `category`, `city`, `from`, `to`, `maxPrice`; an empty value is no filter. Paged, `limit` default 20, at most 50; `{ data, meta: { total } }` |
| GET | `/events/:id` | S2 | the card's fields, `description`, `schedule` by day in the event's timezone, `counts`, `lounges`, `myRegistration`, `onSale`, `allSoldOut`, `amExhibitor`. 404 `E_EVENT_01` |
| GET | `/events/:id/levels` | S3 | `{ levels, sessions }`: the levels cheapest first (pill, places left, `soldOut`, `buyable`, `onSale`, the compare features), and the sessions sold on their own with `includedIn`. Not paged. 404 `E_EVENT_01` |
| GET | `/events/:id/questions` | S5 | the organizer's questions in order, `{ data, meta: { total } }`, not paged. 404 `E_EVENT_01` |
| POST | `/events/:id/registrations` | S6, S8 | a free RSVP: `{ levelId, answers? }`, optional `Idempotency-Key` header → 201 `{ registrationId, eventRingId }`. No order. 400 `E_EVENT_05`, 404 `E_EVENT_01`, 409 `E_EVENT_02` / `E_EVENT_03` |

The three routes FR-22 marks ✅ from other features are unchanged: `GET /rings` ([[BD-11 Rings Backend Delivery]]), `GET /rings/:ringId/members` ([[BD-09 Ring Members Backend Delivery]]), `GET /profiles` ([[BD-07 Profiles & Pin Name Backend Delivery]]).

**Tables / models** (`prisma/schema/event.prisma`; migrations `20261201120000_events_read` and the two of the RSVP slice, additive only):

- `Event`: `category` (`EVENT_CATEGORY`: `CONFERENCE`, `MEETUP`, `EXPO`, `WORKSHOP`, `OTHER`, default `OTHER`), `topics` (text[]). `ringId` stays, marked superseded by D-45: nothing reads or writes it.
- `EventPackage` (the level): `includes` (text[]), `wasPrice` (CHECK: above `price`), `earlyBirdEndsAt`, `isPopular`, `taxIncluded` (default true), `isBuyable` (default true; false for the exhibitor level).
- `MiniEvent` (a session): `price`, `currency` (CHECK: set together, not negative); new `MiniEventSpeaker` (`name`, `title`, `position`).
- New `EventQuestion` (`text`, `kind` `TEXT` / `CHOICE` / `MULTI_CHOICE`, `options`, `required`, `prefillFrom` `COMPANY` / `ROLE` / `HEADLINE` or null, `position`, soft-deleted). There is **no prefill value for interests**, on purpose.
- `EventParticipant` (the registration): `eventRingId` (unique, SET NULL when the attendee deletes the Ring), `idempotencyKey`.
- New `EventRegistrationAnswer` (`participantId`, `questionId`, `values` text[], unique per registration and question).

**Code:** `src/modules/event/` (`event.controller.ts`, `event.service.ts`, `event-levels.ts`, `event.query-builder.service.ts`, `event-registration.service.ts`, `event-ring.service.ts`, the DTOs and entities); `src/modules/ring-access/ring-access.service.ts` (`resolveVisibleConnections`); `src/modules/ring/ring.service.ts` (`createEventRing`); `src/prisma/validators/event.validator.ts`; `src/config/configuration.ts` (`paidTicketsOnSale`); `prisma/seed/event.seed.ts`.

**Error codes** (`src/common/enums/error-code.enum.ts`): `E_EVENT_01` (404, no such event: unknown, a draft, cancelled, archived, deleted, and on a registration also one that has ended), `E_EVENT_02` (409, sold out), `E_EVENT_03` (409, already registered), `E_EVENT_05` (400, the exhibitor level). `E_EVENT_04`, `06`, `07`, `08` are reserved with FR-22's meanings for the slices that return them.

**Seed:** one published event, `techsummit-26` (3 levels, 5 sessions and a lounge, 5 questions), always 12 days ahead, since the Dashboard does not write events yet ([[F-46 Event Setup & Publishing]], [[F-47 Tickets & Registration]]).

### How it works

- **A published event asks no Ring.** Its card, levels and questions are the organizer's publication, open to any signed-in user. "Published" is `PUBLISHED` or `LIVE`; anything else, and an unknown id, is the one 404 `E_EVENT_01`.
- **Contacts going** (S1) starts from the access engine's set of people I may be shown (`RingAccessService.resolveVisibleConnections`: my `ACTIVE` connections whose account is live, with no block either way, the same people `GET /connections` lists) and narrows it to those registered. It never starts from the event's participants. Each face is the card `PersonCardService` lets me see ([[Ring Access Model]]). `null` when none.
- **Money** is a decimal string (`"120.00"`); `fromPrice` is `null` when the cheapest buyable level is free.
- **On sale** (D-44): a paid level is on sale only where `paidTicketsOnSale` is true, which is every build but `NODE_ENV=production` until Stripe is connected (D-07). A free level is always on sale. The event's `onSale` is false only when every buyable level is paid and off sale.
- **The pill:** `EARLY_BIRD` while `earlyBirdEndsAt` is ahead, else `POPULAR` when marked, else `null`.
- **The free RSVP** checks, in one transaction: the event is published and not ended (else `E_EVENT_01`); the level is this event's and buyable (exhibitor level: `E_EVENT_05`) and free (a paid level: 400 with no code, it goes through an order); the places held are counted under a `FOR UPDATE` lock on the level (full: `E_EVENT_02`); the answers name this event's questions, once each, with one value unless `MULTI_CHOICE`, choices among the options, every `required` one answered (else 400, no code). It writes the registration, the answers **exactly as sent** (nothing read from the Pin or interests, D-43), and the Event Ring.
- **The Event Ring** is [[BD-21 Event Ring Auto-creation Backend Delivery|BD-21]]'s `EventRingService.ensureForRegistration`: a temporary `EVENT` Ring owned by the attendee, named "{event} Event Ring", its window the event's dates, no membership written, so the organizer has no path to it (D-45, D-43). The answer's `eventRingId` is never `null` on a free RSVP.
- **Idempotency:** the `Idempotency-Key` the registration was made with is stored; a retry with the same key gets the same 201 and writes nothing; a second attempt without it is 409 `E_EVENT_03`.

### What exists

- S1 to S3 and S5 for any published event; S6 for a free level; S8's `eventRingId` and `myRegistration.level` (`badgeNumber` is always `null`: no rule assigns one yet).
- Tests: the services, the query builder, the levels, the registration and the Event Ring (the backend session reports 1,366 passing and a clean type-check on `main` after the first merge). Lint reports 5 errors in badge and ring-profile files this work did not touch.

### Gaps

What FR-22 asks and is not there, by story part:

- **S2:** `badgeNumber` is always `null`. Speakers exist on sessions; the schedule's pass legend comes from the entitlements.
- **S4 · Booking for my team:** nothing: no team booking, seats, invitations (accept, decline), booker's view, reassign or release ([[D-53 A freed team seat is reassigned or released and refunded|D-53]]); no timer for an invitation's expiry or a freed seat's automatic release. `E_EVENT_07` and `E_EVENT_08` reserved.
- **S7 · Pay:** `POST /events/:id/orders`, `GET /orders/:id`, `POST /orders/:id/simulated-payment`: no orders module. No `simulated` mark on an order. A paid level answers 400 on the RSVP route. `E_EVENT_04` (not on sale) is reserved: today an off-sale level shows `onSale: false` and there is no order route to refuse it. The order and the payment are [[BD-27 Payments & Orders Backend Delivery]]'s; the payment's success will call the same `ensureForRegistration`.
- **S1:** "My events · N" counts registrations; a paid registration whose payment has not succeeded does not exist yet, so nothing to exclude.

### Settled at the review of FR-22 (2026-12-01)

FR-22 was sent back on 2026-11-30 for four points (S4's calls, three stale lines, a code used twice) and approved on 2026-12-01 once they were answered. What the backend settled when it built:

- **Error codes** ship as FR-22 spelled them: `E_EVENT_01`, `02`, `03`, `05` so far, the others reserved with their agreed meaning.
- **`Idempotency-Key`** is taken by the registration (stored on the row, at most 255 characters). [[API Conventions]] does not describe it yet.
- **Route order:** the controller notes that the literal routes still to come (`invitations/mine`, `team-bookings/mine`) are declared above `:id`.
- **The order rows** are built once, in the orders module, to FR-22's shape; [[FR-27 Payments & Orders Frontend Requirements|FR-27]] is still a draft.
- **`errorCode` on the body:** on `main` since `70068f3` (2026-11-11); [[BD-35 Error Contract Backend Delivery]] says so once updated.

**Order of work from here:** the order and the simulated payment ([[BD-27 Payments & Orders Backend Delivery]], its requirements still a draft), then the team booking (S4).

## Log

- 2026-10-18 · split out of [[F-22 Events Before]] when the vault moved to layers
- 2026-12-01 · `tickets/backend/M-05-events/F-22-events-before/FR-22-accepted` · [[FR-22 Events Before Frontend Requirements]] approved by the backend; this note brought to the code on `main` @ `5260b55` and to S-49 as approved (S4 with [[D-53 A freed team seat is reassigned or released and refunded|D-53]]): what exists (tables only), the gaps by story part, and what the review settled. Cleared the two FR-22 flags (2026-11-30, 2026-12-01) and the D-53 flag of 2026-12-01. `todo` → `in-progress`; no code shipped
- 2026-12-01 · `docs/backend/M-05-events/F-22-events-before/BD-22-events-read-api` · two slices on the backend's local `main`, not pushed: `events/F-22/events-read-api` (`688aa12`, `5203661`, `47558c3`, merged `a186503`): `GET /events`, `GET /events/:id`, `GET /events/:id/levels`, `GET /events/:id/questions`, the schema and seed they need, `E_EVENT_01`; and `events/F-22/free-rsvp-registration` (`73bb034`, `8dde99a`, `4a76e4e`, merged `01de38d`): `POST /events/:id/registrations` with the attendee's own Event Ring (BD-21), the answers table, `Idempotency-Key`, `E_EVENT_02`, `03`, `05`. [[BI-22 Events Before Backend Integration]] written for both and set `current`; FR-22's rows ✅ for the five routes. The Event Ring's own cards (BD-21, FR-21, its integration note) are written in their own branch, `docs/backend/M-05-events/F-21-event-ring-auto/BD-21-event-ring`. `in-progress` → `done` with S7, S4, the badge number and the push in `pending` (Partial until they are cleared)
- 2026-12-01 · flagged [[FD-26 Events Before Frontend Delivery]]: the reads (GET /events, /events/:id, /levels, /questions) and the free RSVP (POST /events/:id/registrations, eventRingId) are on the backend's local main @ 01de38d, not pushed; how to call them: BI-22 (current). Pay (S7) and team booking (S4) not built. For /frontend
- 2026-12-01 · flagged [[FR-22 Events Before Frontend Requirements]]: five rows now ✅ (the four reads and the free RSVP; eventRingId on the free RSVP), on the backend's local main @ 01de38d, not pushed. The first line's API Integration segment can point at BI-22. E_EVENT_01, 02, 03, 05 ship as proposed. For /frontend
- 2026-12-01 · `docs/backend/M-05-events/F-23-events-during/BD-23-shipped` · both slices are on `origin`: the backend's `main` was pushed with F-23's merge `f8b2e2f` (GitLab `ea0648f..f8b2e2f`). The push's `pending` entry and the "not pushed" lines cleared; [[BI-22 Events Before Backend Integration]] says so too