---
id: FR-22
type: frontend-requirements
module: events
feature: events-before
status: draft
scope: feature
screens: [s48, s49, s50, s51, s52]
owner: "Omar Fostok"
depends: ["S-49 Events Before Story"]
affects: ["BD-22 Events Before Backend Delivery"]
related: ["D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-07 Stripe for all four flows", "D-43 An organizer sees only what the attendee gave at registration", "D-45 Each attendee owns their own Event Ring", "FR-21 Event Ring Auto-creation Frontend Requirements", "FR-27 Payments & Orders Frontend Requirements", "FD-26 Events Before Frontend Delivery", "S-89 Gemma AI Story", "S-23 Connections Story", "F-46 Event Setup & Publishing", "F-47 Tickets & Registration"]
created: 2026-10-18
updated: 2026-11-30
tags: [frontend-requirements, frontend-requirements/draft, module/events, layer/frontend]
---

# Events Before · Frontend Requirements

> ⚠ Affected by [[D-53 A freed team seat is reassigned or released and refunded]] (2026-12-01): a team booking's freed seat (declined, or unanswered after 7 days and no later than 3 days before the event): the booker is told and may invite someone else from their Rings or release the seat (refunded, back on sale); released automatically after 3 days, no later than 1 day before; on a free level it goes back to the event. For /frontend

**Feature:** [[F-22 Events Before]] · **Status:** Draft, 2026-11-30 (sent back by the backend's review that day: see *Sent back by the backend* below) · **Story:** [[S-49 Events Before Story]] (draft, 2026-11-30) · **API Integration:** not yet (no events API: [[BD-22 Events Before Backend Delivery]]) · **Delivery:** [[FD-26 Events Before Frontend Delivery]] (demo only)

What the client needs from the backend to build every part of [[S-49 Events Before Story]], S1 to S8, and whether each need is met today. **Rewritten 2026-11-30** from the story's draft of that day. Written while the story is still a draft, on Omar Fostok's word; the list stays `draft` until the story is approved.

**Four rules that shape every row below:**

1. **Only what the organizer published** ([[F-46 Event Setup & Publishing]], [[F-47 Tickets & Registration]]): the app lists published events and shows the levels, capacity and questions the organizer set; it never edits them.
2. **Money only where there is money** (S6, S7): a free RSVP makes a registration and the Event Ring, **no order**; a paid level makes an order and goes through **one checkout**: the simulated one ("Test payment: no money moves") on development and staging until Stripe is connected ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]), Stripe's after ([[D-07 Stripe for all four flows]]). No method choice, no card or invoice choice, no promo or partner code. In production, paid levels read **not on sale** until Stripe is connected.
3. **The organizer gets only the registration** ([[D-43 An organizer sees only what the attendee gave at registration]]): my name, email, ticket and answers; **my interests are never pre-filled and never sent** ([[S-89 Gemma AI Story|S-89 S4]]).
4. **The registration answers with my Event Ring** ([[FR-21 Event Ring Auto-creation Frontend Requirements|FR-21]], [[D-45 Each attendee owns their own Event Ring|D-45]]): `eventRingId` on its answer, `null` while the Ring is written.

## Per screen

### [[Screen Index#s48|s48]] Events tab (S1)

- `GET /events?view=discover|mine&q=&category=&city=&from=&to=&maxPrice=&limit=&skip=` ❌ → `{ data: EventCard[], meta: { total } }`, `limit` ≤ 50. Discover: published upcoming events, soonest first; mine: the events I'm registered for, past ones last with `isPast`.
- `EventCard`: `id`, `name`, `coverUrl` (signed, D-16), `startsAt`, `endsAt`, `timezone`, `venueName`, `city`, `category`, `fromPrice` (`null` when free), `currency`, `topics`, `myLevel` (`null` unless registered), `contactsGoing: { count, faces[≤3] }` (my connections going, only people I may see, [[S-23 Connections Story|Connections · S8]]; `null` when none).
- *My events · N* from `meta.total` of `view=mine`.
- No match: "No events match. Try another search, or take a filter off."

### [[Screen Index#s49|s49]] Event landing (S2)

- `GET /events/:id` ❌ → the card's fields plus `description`, `schedule` (per day: time, room, title, speakers, `passLevels`), the tiles' counts (booths, sessions), `lounges`, `myRegistration { level, badgeNumber, eventRingId } | null`, `onSale` (`false` in a production build until Stripe), `allSoldOut`, `amExhibitor` (the "You exhibit" panel only when true).
- The bottom action from those: **Get tickets** (from price) / **RSVP** (free) / **Registered · Enter event mode** (`myRegistration`) / **Sold out** (`allSoldOut`) / **not on sale yet** (`onSale: false`).
- Dates and times in the event's `timezone`, never the phone's.

### [[Screen Index#s50|s50]] Choose access: levels and sessions (S3)

- `GET /events/:id/levels` ❌ → each level: `id`, `name`, `includes`, `price`, `wasPrice`, `currency`, `taxIncluded`, `pill` (early bird with its end, popular), `capacityLeft`, `soldOut`, `buyable` (**`false` for the exhibitor level**: it's reached through *Exhibiting?* → *Set up*, s63, never bought here), and the compare matrix; paid sessions with `includedIn`.
- "Continue · {total}" or "Register · Free"; the total shown is the app's, the one charged is the server's (the price frozen on the order).

### [[Screen Index#s50|s50]] Booking for my team (S4)

- *My team*: I pick people from one of my Rings (`GET /rings`, `GET /rings/:ringId/members` ✅), see the summary, and **pay once** for all (S7).
- `POST /events/:id/team-bookings { levelId, sessionIds, memberUserIds }` ❌ → the order (`simulated` flag) and one **invitation per teammate**.
- Each teammate accepts their invitation, **answers the organizer's questions themselves** (S5), and only then is registered with their own Event Ring: `GET /events/invitations/mine` ❌, `POST /events/invitations/:id/accept { answers }` ❌ → `{ registrationId, eventRingId }`.
- I never answer for a teammate; the booker sees each invitation's state (`PENDING`, `ACCEPTED`, `DECLINED`).

### [[Screen Index#s50|s50]] The organizer's questions (S5)

- `GET /events/:id/questions` ❌ → the questions the organizer set ([[F-47 Tickets & Registration|F-47]]): `id`, `text`, `kind` (text, choice, multi-choice), `options`, `required`, and `prefillFrom` (`company`, `role`, `headline` or none).
- Work answers pre-filled from my Pin (`GET /profiles` ✅), marked "From your Pin" or "Not on your Pin yet"; editable for this registration only. **A question about interests is never pre-filled**, and the app never sends my interests.
- The answers go with the registration (S6, S7); nothing is sent before.

### Free RSVP (S6)

- `POST /events/:id/registrations { levelId, answers }` ❌ → `{ registrationId, eventRingId }`: a registration and the Event Ring, **no order**. Then s52.
- One idempotency key per attempt (`Idempotency-Key`), reused on retry: a second tap never registers twice.

### [[Screen Index#s51|s51]] Pay (S7)

- `POST /events/:id/orders { levelId, sessionIds, answers }` ❌ → `{ orderId, total, currency, simulated }`, with the price frozen; same idempotency key rule.
- **Until Stripe** (development and staging): "Test payment: no money moves", **Pay** → `POST /orders/:id/simulated-payment { outcome: SUCCEEDED }`, **Fail** → `{ outcome: FAILED }` ❌; "Paying…" while it runs; on success `{ registrationId, eventRingId }` → s52; on failure the failure state with a retry **on the same order**. In production the app never reaches s51 for a paid level (`onSale: false`). Orders and payments in detail: [[FR-27 Payments & Orders Frontend Requirements|FR-27]].
- **After Stripe**: only the checkout step becomes Stripe's; the order and the answer stay the same.
- Every simulated order carries `simulated: true`, and the app marks it simulated wherever it shows it.
- Leaving while paying keeps the order; coming back resumes it (`GET /orders/:id` ❌).

### [[Screen Index#s52|s52]] Registered (S8)

- From `eventRingId`: [[FR-21 Event Ring Auto-creation Frontend Requirements|FR-21]] (the setting-up state, the Ring, its dates, "Your Event Ring ends after the event.", the two buttons, no referral link).
- My level and badge number from the registration (`GET /events/:id`, `myRegistration`).

## Endpoints required

| Need | Endpoint | Available | Story part / decision |
|---|---|---|---|
| Published events, Discover and mine, filters, contacts going | `GET /events` | ❌ | S1 · [[S-23 Connections Story\|S-23 S8]] |
| Event detail, schedule, my registration, on sale, sold out, am I an exhibitor | `GET /events/:id` | ❌ | S2 |
| Levels, sessions, capacity, sold out, the exhibitor level not buyable | `GET /events/:id/levels` | ❌ | S3 · F-47 |
| The organizer's questions | `GET /events/:id/questions` | ❌ | S5 · F-47 |
| Free RSVP: a registration and the Event Ring, no order | `POST /events/:id/registrations` | ❌ | S6 · D-45 |
| A paid order, price frozen, simulated flag | `POST /events/:id/orders`, `GET /orders/:id` | ❌ | S7 · D-44 · [[FR-27 Payments & Orders Frontend Requirements\|FR-27]] |
| The simulated payment, Pay or Fail (development and staging) | `POST /orders/:id/simulated-payment` | ❌ | S7 · D-44 |
| A team booking, one payment, an invitation per teammate | `POST /events/:id/team-bookings` | ❌ | S4 |
| My event invitations, accept with my own answers | `GET /events/invitations/mine`, `POST /events/invitations/:id/accept` | ❌ | S4, S5 |
| `eventRingId` on every registration's answer | the three calls above | ❌ | S6–S8 · [[FR-21 Event Ring Auto-creation Frontend Requirements\|FR-21]] |
| My Rings and their members, for the team picker | `GET /rings`, `GET /rings/:ringId/members` | ✅ | S4 |
| My Pin, for the work answers and s51 | `GET /profiles` | ✅ | S5, S7 |

## Behaviour expectations

- **Refetch:** s49 when it regains focus (capacity, my registration); s50's levels on entering; after a registration or a succeeded payment, drop `events:mine`, `event:{id}` and `rings:list` before s52.
- **Caching keys:** `events:list:{filters}`, `events:mine`, `event:{id}`, `event:{id}:levels`, `event:{id}:questions`, `order:{id}`.
- **Idempotency:** one key per registration or order attempt, reused on retry; a second tap on *Pay* while paying is ignored.
- **Timezones:** the event's `timezone`; the phone's only as a second line when it differs.
- **Never sent:** my interests; a promo code; a payment method.

## Error states the UI must handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract · S4–S8]]); branch on status and endpoint until it is. The codes are **proposed**.

| Status | ErrorCode | Where | Show |
|---|---|---|---|
| 404 | `E_EVENT_01` no such event, or not published | s49 | "This event is no longer available", back to s48 |
| 409 | `E_EVENT_02` sold out at order time | registration, order | "Sold out while you were deciding", refetch levels, stay on s50 |
| 409 | `E_EVENT_03` already registered | registration, order | "You're already registered", the action becomes *Enter event mode* |
| 403 | `E_EVENT_04` not on sale (production, until Stripe) | order | "Not on sale yet", back to s49 |
| 400 | `E_EVENT_05` the exhibitor level is not bought here | order | never shown: the app doesn't offer it |
| — | simulated payment failed | s51 | the failure state, retry on the same order |
| 401 | `E_AUTH_04` | all | sign in again; the chosen level is kept so I come back to s50 |

## Blocked by

- [[S-49 Events Before Story|S-49]]: still a draft; this list stays `draft` until it is approved.
- [[BD-22 Events Before Backend Delivery|BD-22]]: every events route above.
- [[FR-27 Payments & Orders Frontend Requirements|FR-27]]: the order and its simulated payment, shared with Payments & Orders.
- [[FR-21 Event Ring Auto-creation Frontend Requirements|FR-21]]: `eventRingId` and the Event Ring itself.
- [[F-47 Tickets & Registration|F-47]]: the levels, capacity and questions the organizer sets.
- [[S-87 Error Contract Story|Error Contract · S4–S8]]: the codes above are by status until then.

## Sent back by the backend

2026-11-30 · for `/frontend`: the list holds for S1 to S3 and S5 to S8; back to `draft` for S4 and three lines. Set it `ready` again once these are settled.

1. **S4, the booker's view:** the list says the booker sees each invitation's state (`PENDING`, `ACCEPTED`, `DECLINED`) but asks for no endpoint or field that returns it. Name the call (its own route, or a field on the team booking's or the order's answer) and add its row to *Endpoints required*.
2. **S4, declining:** `DECLINED` is a state, but only `POST /events/invitations/:id/accept` is asked for. Add the decline call, or drop the state. What happens to a paid seat when a teammate declines is not in [[S-49 Events Before Story|S-49 S4]]: raise a needs-decision card if the screen depends on it.
3. **Stale lines:** the first line (*Story … (draft, 2026-11-30)*), the intro ("the list stays `draft` until the story is approved") and the first *Blocked by* entry still say S-49 is a draft; it was approved 2026-11-30.
4. **`E_EVENT_03`** is proposed here as "already registered" and in [[FR-23 Events During Frontend Requirements|FR-23]] as "already at that level": one meaning per code.

Not blocking, the backend settles them in [[BD-22 Events Before Backend Delivery|BD-22]]: the `Idempotency-Key` header is new to [[API Conventions]]; the order rows lean on [[FR-27 Payments & Orders Frontend Requirements|FR-27]], still a draft; a team booking on a free level has no answer without an order.

## Sign-off

- Approved by: — · on: —

## Log

- 2026-11-30 · `tickets/frontend/M-05-events/F-22-events-before/FR-22-rewrite-draft` · rewritten from the [[S-49 Events Before Story]] draft of 2026-11-30, on Omar Fostok's word while the story is still a draft: published events only; levels and sold out, the exhibitor level never bought here; team booking (one payment, an invitation per teammate who answers the questions themselves); the organizer's questions (work answers from the Pin, interests never pre-filled or sent); a free RSVP as a registration and Event Ring with no order; paid levels through the simulated checkout until Stripe (D-44, D-07), no method choice and no codes, not on sale in production; `eventRingId` on the registration's answer (FR-21). The undecided-provider lines and the old task links dropped; its four flags cleared (S-49 twice, S-23, D-07). `draft` for review; flagged [[BD-22 Events Before Backend Delivery]]
- 2026-11-30 · `docs/admin/project/fr-21-fr-22-back-to-ready` · `/admin` undid the owner's approval of 2026-11-30 (`3fd6968a`): it skipped the backend's review, and the rules have the backend set `approved`. Decided by Omar Fostok 2026-11-30: back to `ready` (📨) for the backend to review; `approvedBy` and `approvedAt` cleared, the Sign-off line left empty. The content is unchanged.
- 2026-11-30 · `tickets/backend/M-05-events/F-22-events-before/FR-22-sent-back` · `/backend` reviewed the `ready` list against [[S-49 Events Before Story]] (approved 2026-11-30) and sent it back to `draft`: S4 names no call for the booker's view of the invitations nor for declining one; three lines still say the story is a draft; `E_EVENT_03` clashes with [[FR-23 Events During Frontend Requirements|FR-23]]. The rest holds. What is missing: *Sent back by the backend*.
