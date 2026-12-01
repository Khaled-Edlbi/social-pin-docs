---
id: BD-22
type: backend-delivery
module: events
feature: events-before
status: todo
scope: feature
screens: [s48, s49, s50, s51, s52]
created: 2026-10-18
updated: 2026-10-29
tags: [backend-delivery, backend-delivery/todo, module/events, layer/backend]
---

# ⬜ Events Before · Backend Delivery

> ⚠ Affected by [[FR-22 Events Before Frontend Requirements]] (2026-12-01): your four points answered, `ready` again: GET /events/team-bookings/:id and /mine (each seat's state PENDING / ACCEPTED / DECLINED / EXPIRED, expiresAt, releaseBy); POST /events/invitations/:id/decline; POST …/seats/:seatId/reassign and /release (D-53); a free-level team booking answers order null; E_EVENT_03 stays "already registered", FR-23's upgrade moves to E_EVENT_06; new E_EVENT_07, E_EVENT_08. For /backend

> ⚠ Affected by [[D-53 A freed team seat is reassigned or released and refunded]] (2026-12-01): a team booking takes its seats from the level's capacity when paid; a teammate's invitation expires 7 days after it was sent and never later than 3 days before the event; a declined or expired seat is freed and the booker told; reassigned (a new invitation) or released (that seat's price refunded to the booker, simulated until Stripe, the seat back on sale); released automatically 3 days after it was freed and never later than 1 day before the event; a free level's seat just goes back. For /backend

> ⚠ Affected by [[FR-22 Events Before Frontend Requirements]] (2026-11-30): rewritten as a draft (the story S-49 is still a draft): GET /events, /events/:id, /levels, /questions; a free RSVP as a registration and Event Ring with no order; a paid order with the price frozen and a simulated flag, Pay or Fail through POST /orders/:id/simulated-payment until Stripe (D-44), not on sale in production; team bookings with an invitation per teammate who answers the questions; eventRingId on every registration's answer (FR-21); proposed E_EVENT_01 to 05. For /backend, once it is ready

**Feature:** [[F-22 Events Before]] · **Status:** To do · **Integration guide:** [[Events Before Backend Integration]] · **Requirements:** [[FR-22 Events Before Frontend Requirements]] · **QA:** [[Events Before QA Backend]]

What the backend shipped for this feature and how it works. The sum of this feature's task-level Backend Delivery notes (see the *Tasks* table below).

## Endpoints, tables and code

**Endpoints:** none yet.

**Tables / models:** `Event`, `EventParticipant`, `EventPackage`, `PackageEntitlement`, `MiniEvent`, `MiniEventAccess`, `Location`

### What exists

- Full event schema, package → mini-event entitlement as data.

### Gaps

- Event list + detail + schedule.
- Packages and visitor levels; sold-out state.
- Registration transaction: participant + order + Event Ring (see [[F-21 Event Ring Auto-creation]], [[F-27 Payments & Orders]]).

## Log

- 2026-10-18 · split out of [[F-22 Events Before]] when the vault moved to layers
