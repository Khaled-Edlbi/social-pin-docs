---
id: BD-22
type: backend-delivery
module: events
feature: events-before
status: in-progress
scope: feature
screens: [s48, s49, s50, s51, s52]
depends: ["FR-22 Events Before Frontend Requirements", "S-49 Events Before Story"]
affects: []
related: ["BD-21 Event Ring Auto-creation Backend Delivery", "BD-23 Events During Backend Delivery", "BD-27 Payments & Orders Backend Delivery", "D-07 Stripe for all four flows", "D-43 An organizer sees only what the attendee gave at registration", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-45 Each attendee owns their own Event Ring", "D-53 A freed team seat is reassigned or released and refunded", "F-46 Event Setup & Publishing", "F-47 Tickets & Registration", "API Conventions", "Ring Access Model"]
created: 2026-10-18
updated: 2026-12-01
tags: [backend-delivery, backend-delivery/in-progress, module/events, layer/backend]
---

# 🟡 Events Before · Backend Delivery

**Feature:** [[F-22 Events Before]] · **Status:** In progress · **Integration guide:** [[Events Before Backend Integration]] · **Requirements:** [[FR-22 Events Before Frontend Requirements]] (approved 2026-12-01) · **Story:** [[S-49 Events Before Story]] (approved 2026-11-30, S1–S8) · **QA:** [[Events Before QA Backend]]

What the backend has for this feature today, as it is on `main` @ `5260b55`, and what [[FR-22 Events Before Frontend Requirements]] asks of it. **Nothing of this feature has shipped:** there is no events module and no orders module in the API, only tables. No code work has started; the note is `in-progress` because its requirements are approved.

## Endpoints, tables and code

**Endpoints:** none yet. The three routes FR-22 marks ✅ belong to other features: `GET /rings` ([[BD-11 Rings Backend Delivery]]), `GET /rings/:ringId/members` ([[BD-09 Ring Members Backend Delivery]]), `GET /profiles` ([[BD-07 Profiles & Pin Name Backend Delivery]]).

**Tables / models** (no service reads or writes them yet): `Event`, `EventParticipant`, `EventPackage` (the ticket level), `PackageEntitlement`, `MiniEvent` (sessions and lounges), `MiniEventAccess` (`prisma/schema/event.prisma`); `Order`, `OrderItem`, `Payment` (`commerce.prisma`); `Location` (`file.prisma`).

**Code:** none (`src/modules/` has no events and no orders module).

### What exists

- **The event:** name, description, slug, cover file, location (name, city, country), `startsAt`, `endsAt`, its own `timezone`, and a status with `PUBLISHED` among `DRAFT`, `LIVE`, `ENDED`, `CANCELLED`, `ARCHIVED`.
- **The level** (`EventPackage`): name, description, `price` and `currency` (decimal), `capacity` (null is unlimited), a status with `SOLD_OUT`; what it opens is data (`PackageEntitlement`).
- **The registration** (`EventParticipant`): one row per person and event (unique), a role (visitor, exhibitor …), a status, the level.
- **The order:** a buyer, the event, a status (`PENDING_PAYMENT`, `PAID`, `FAILED`, `PARTIALLY_REFUNDED`, `REFUNDED` …), a `total` frozen at checkout, items that copy the name and unit price; a payment with a free-text `provider` and a unique `providerReference` (a repeated confirmation updates the same row).

### Gaps

What FR-22 asks and is not there, by story part:

- **S1 · Events tab:** `GET /events` (discover and mine, search, category, city, dates, price, `contactsGoing`). No route. **No category and no topics on `Event`.** *Contacts going* is counted through the Ring access engine, only from people I may see ([[Ring Access Model]]), never from an event's member list.
- **S2 · Event landing:** `GET /events/:id` (schedule, counts, lounges, `myRegistration`, `onSale`, `allSoldOut`, `amExhibitor`). No route. **No badge number on a registration.** A session has a window and a location; **no speakers, and no field for which passes include it** beyond the entitlements. `onSale` needs the build to know whether Stripe is connected ([[D-44 Paid tickets use a simulated checkout until Stripe is connected|D-44]]): nothing says so yet.
- **S3 · Levels and sessions:** `GET /events/:id/levels`. No route. **No earlier price, no pill (early bird and its end, popular), no "tax included", no `buyable` flag** for the exhibitor level; **no price on a session**, so no paid session.
- **S4 · Booking for my team:** the team booking, its seats, the invitations (accept, decline), the booker's view, reassign and release ([[D-53 A freed team seat is reassigned or released and refunded|D-53]]). **No table for any of it**, no refund of one seat, and nothing that times an invitation's expiry or a freed seat's automatic release.
- **S5 · The organizer's questions:** `GET /events/:id/questions`. **No questions table and no answers table** ([[F-47 Tickets & Registration]] sets them). Interests are never read into an answer ([[D-43 An organizer sees only what the attendee gave at registration|D-43]]).
- **S6 · Free RSVP:** `POST /events/:id/registrations`: a registration and the Event Ring, no order. No route. `Event.ringId` still describes one Ring per event; the attendee's own Ring is [[BD-21 Event Ring Auto-creation Backend Delivery]]'s ([[D-45 Each attendee owns their own Event Ring|D-45]]).
- **S7 · Pay:** `POST /events/:id/orders`, `GET /orders/:id`, `POST /orders/:id/simulated-payment`. No route. **No `simulated` mark on an order**, and no place for an idempotency key. The order and the payment themselves are [[BD-27 Payments & Orders Backend Delivery]]'s.
- **S8 · Registered:** `eventRingId` on every registration's answer, `null` while the Ring is written. Nothing returns it ([[BD-21 Event Ring Auto-creation Backend Delivery]]).

### Settled at the review of FR-22 (2026-12-01)

FR-22 was sent back on 2026-11-30 for four points (S4's calls, three stale lines, a code used twice) and approved on 2026-12-01 once they were answered. These are the backend's to settle when it builds; none changes what the client is asked to show:

- **Error codes.** `E_EVENT_01`–`08` are proposed, with one meaning each across FR-22, FR-23 and FR-24; none is in the code. They ship as the code spells them, and the rows are corrected then.
- **`Idempotency-Key`.** FR-22 asks for the header on a registration and on an order; no route takes one today and [[API Conventions]] does not describe it. It becomes a convention when the first route ships.
- **Route order.** `GET /events/invitations/mine`, `GET /events/team-bookings/mine` and `GET /events/team-bookings/:id` sit beside `GET /events/:id`; the fixed paths are matched first.
- **A free team booking.** `order` is `null` and the seats are taken at once (D-53); the invitations go out the same way.
- **The order rows.** `GET /orders/:id` and the simulated payment are asked here and in [[FR-27 Payments & Orders Frontend Requirements|FR-27]], which is still a draft. They are built once, in the orders module, to FR-22's shape; FR-27's review may add to it.
- **`errorCode` on the body.** FR-22 says it is not on the wire yet. On `main` the filter writes `errorCode` (camelCase) on every domain error since `70068f3` (2026-11-11); the vault says so once [[BD-35 Error Contract Backend Delivery]] is updated.

**Order of work:** the events module's reads first (S1 to S3, S5), then the registration with the Event Ring ([[BD-21 Event Ring Auto-creation Backend Delivery]], its requirements approved), then the order and the simulated payment ([[BD-27 Payments & Orders Backend Delivery]], its requirements still a draft), then the team booking (S4). The organizer's data (published events, levels, capacity, questions) comes from [[F-46 Event Setup & Publishing]] and [[F-47 Tickets & Registration]]; until the Dashboard writes it, it is seeded.

## Log

- 2026-10-18 · split out of [[F-22 Events Before]] when the vault moved to layers
- 2026-12-01 · `tickets/backend/M-05-events/F-22-events-before/FR-22-accepted` · [[FR-22 Events Before Frontend Requirements]] approved by the backend; this note brought to the code on `main` @ `5260b55` and to S-49 as approved (S4 with [[D-53 A freed team seat is reassigned or released and refunded|D-53]]): what exists (tables only), the gaps by story part, and what the review settled. Cleared the two FR-22 flags (2026-11-30, 2026-12-01) and the D-53 flag of 2026-12-01. `todo` → `in-progress`; no code shipped
