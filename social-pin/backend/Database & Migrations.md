---
id: P-13
type: project
layer: backend
depends: []
affects: []
related: ["B-06 Timestamps the app writes are stored shifted by the server time zone", "BD-02 Auth & Sign-up Backend Delivery", "BD-11 Rings Backend Delivery"]
created: 2026-10-15
updated: 2026-12-30
tags: [project]
---

# Database & Migrations

> ⚠ Affected by [[D-02 One main profile every Ring starts from]] (2026-10-25): ND-02 decided, one main profile (headline, role, company, location, photo, bio) every Ring starts from; a Ring may change all of them but the full name and keeps its own value when the main one changes.

> ⚠ Affected by [[D-03 Links entered once, switched on or off per Ring]] (2026-10-25): ND-03 decided, links are entered once and only switched on or off per Ring; booking, Behance, Dribbble, GitHub and YouTube join the types, detected from the pasted link.

> ⚠ Affected by [[D-04 Ring settings at launch and their defaults]] (2026-10-25): ND-04 decided, six Ring settings at launch with private defaults (join with a code or invite, approve each one, members can't see each other, invite or save attachments); the owner and the Ring's admins change them; members who may see each other see full cards.

> ⚠ Affected by [[D-06 Yearly rename, old name freed, case-insensitive]] (2026-10-25): ND-06 decided, a Pin name can be changed once a year, the old name is free at once, names ignore capitals, suggestions come only from the person's own name.

## Prisma 7 rules

- Config is `prisma.config.ts` at the repo root and must `import 'dotenv/config'` (the Prisma 7 CLI no longer loads `.env`).
- Multi-file schema in `prisma/schema/`, one file per domain mirroring `src/modules/`; `config.prisma` holds only generator and datasource, with **no `url`** in the datasource block.
- Import from `../../generated/prisma/client`, never `@prisma/client`.
- **No `Prisma.validator`** on this generator: use `satisfies` select objects and `GetPayload` types in `src/prisma/validators/`.
- **All `DateTime` columns are `@db.Timestamptz(3)`.** A new one without it is a bug.
- **Every database session runs in UTC.** `@prisma/adapter-pg` sends a `Date` as its UTC wall-clock time with no offset, and Postgres reads an offset-less `timestamptz` in the session's `TimeZone`; on a server whose default is not UTC every write was stored shifted by that offset, and the adapter shifted reads back, so only raw queries, `now()` and constraints saw it ([[B-06 Timestamps the app writes are stored shifted by the server time zone]]). `createPgAdapter` in `src/prisma/pg-adapter.ts` builds the one adapter `PrismaService` and the seed use, with `options: '-c TimeZone=UTC'`; never construct `PrismaPg` anywhere else. A `DATABASE_URL` with its own `options=` parameter replaces that pin (`pg` lets the connection string win), so do not put one there. `test/timestamps.e2e-spec.ts` compares a stored code's expiry with Postgres's `now()`; it only means something on a server whose `SHOW timezone` is not UTC.
- **Rows written before `main @ 26958cd` on a non-UTC server stay shifted.** No data migration: there is no production database, and the shift is each writer's server offset at the time (DST included), so no single correction is right. A development database written that way is rebuilt (`pnpm prisma:deploy` on an empty database, then `pnpm db:seed`) or lived with.
- Services use `TransactionHost#tx`, never `PrismaService`.

## The three migrations

| Order | Migration | Why separate |
|---|---|---|
| 1 | `…_extensions` | `CREATE EXTENSION postgis, btree_gist`; must precede the tables because `pincasts.geo` is a `geography` column |
| 2 | `…_init` | The 75 tables, 72 enums, 135 FKs, 176 indexes |
| 3 | `…_constraints_and_indexes` | Partial unique indexes, CHECK constraints, the `availability_slots` exclusion constraint, the PostGIS trigger and GiST index |

Later migrations each carry one schema change, in timestamp order: `20261015120000_drop_password_hash`, `20261105120000_ring_settings` (enum `RING_JOIN_POLICY`; six columns on `rings`, `purpose`, `join_policy`, `require_approval`, `members_can_see_each_other`, `members_can_invite`, `members_can_save_attachments`, every default the private one, [[D-04 Ring settings at launch and their defaults]], see [[BD-11 Rings Backend Delivery]]), `20261105130000_ring_profile_library` (`LINK_TYPE` + five values; `library_links` and `library_info_blocks`, with `ring_profile_links` / `ring_info_blocks` as each Ring's switch rows; it merges the per-Ring copies once, [[D-03 Links entered once, switched on or off per Ring]], see [[BD-10 Ring Projection Backend Delivery]]), `20261105140700_profile_main_fields_and_rename`, `20261108150000_ring_invitations_and_join` ([[F-17 Ring Invitations & Join]], see [[BD-17 Ring Invitations & Join Backend Delivery]]: enum `RING_MEMBER_ORIGIN` and `ring_members.origin`, default `PLACED` so every existing membership stays placed, [[D-18 Ring names shown when joined knowingly]]; enums `RING_INVITATION_STATUS`, `RING_JOIN_REQUEST_STATUS`; tables `ring_invitations`, `ring_join_codes`, `ring_join_code_uses`, `ring_join_code_failed_attempts`, `ring_join_requests`; additive), `20261109120000_ring_member_shown_ring` (S-33 S10, [[D-34 A member shows one of their own Rings]], see [[BD-17 Ring Invitations & Join Backend Delivery]]: `ring_members.shown_ring_id`, a nullable FK to `rings` with `ON DELETE SET NULL` and an index, the member's card in that Ring, null meaning their default Ring; additive), `20261123120000_findable_by_pin_name` ([[F-19 Discover Hub & Search]], S-42 S5, [[D-41 Discover searches people by part of their Pin name]], see [[BD-19 Discover Hub & Search Backend Delivery]]: `users.findable_by_pin_name`, `BOOLEAN NOT NULL DEFAULT true`, the switch "Let people find me by Pin name", every existing account findable; additive), `20261130120000_companies` ([[F-15 Companies]], S-29 P2, P5, P12, S15, see [[BD-15 Companies Backend Delivery]]: `rings.business_id`, a nullable FK to `businesses` with `ON DELETE SET NULL` and an index, backfilled from each business's card Ring down `parent_ring_id`; `business_members.joined_at`, backfilled from `created_at` for `ACTIVE` rows, and the value `LEFT` on `BUSINESS_MEMBER_STATUS`; the table `business_organizer_requests` with the enum `BUSINESS_ORGANIZER_REQUEST_STATUS` and a partial unique index, one `PENDING` row per business; additive; **not yet run on any database**, apply with `pnpm prisma:deploy`), `20261201120000_events_read` ([[F-22 Events Before]], S-49 S1–S3, S5, see [[BD-22 Events Before Backend Delivery]]: enums `EVENT_CATEGORY`, `EVENT_QUESTION_KIND`, `EVENT_QUESTION_PREFILL`; `events.category` and `events.topics`; on `event_packages` `includes`, `was_price` (CHECK above `price`), `early_bird_ends_at`, `is_popular`, `tax_included`, `is_buyable`; `mini_events.price` and `currency` (CHECK both or neither, not negative); tables `mini_event_speakers` and `event_questions`; additive), `20261201130000_event_ring_per_registration` ([[F-21 Event Ring Auto-creation]], S-47 S1, [[D-45 Each attendee owns their own Event Ring]], see [[BD-21 Event Ring Auto-creation Backend Delivery]]: `event_participants.event_ring_id`, a nullable **unique** FK to `rings` with `ON DELETE SET NULL`, one registration one Ring; `events.ring_id` **kept but superseded**, the one-Ring-per-event model D-45 ruled out, never read or written, marked by a column comment, to be dropped once every environment holds no value; additive), `20261201140000_event_registration` (S-49 S6, see [[BD-22 Events Before Backend Delivery]]: `event_participants.idempotency_key`, nullable; the table `event_registration_answers`, `participant_id` and `question_id` FKs with cascade, `values text[]` with CHECK not empty, unique (`participant_id`, `question_id`), index on `question_id`; additive). The three of 2026-12-01 have run only on scratch databases (all 17 on a fresh PostgreSQL 17.4, with the seed); apply them with `pnpm prisma:deploy`. F-25 Post-Event ([[BD-25 Post-Event Backend Delivery]]): `20261203160000_connection_request_event` (`connection_requests.event_id`, nullable, FK to `events` with `ON DELETE SET NULL`, indexed with `status`; and a CHECK that `event_id` is set only with `source = 'EVENT'`), then `20261203190000_connection_request_event_any_source` ([[B-33 A request is tagged with the event when the other person is not at it|B-33]]: drops that CHECK, hand-written since Prisma does not see CHECKs, so the schema is unchanged; a tagged request now keeps how it was addressed in `source`). Both have run only on scratch databases (all 27 replay on backend local `main` `60a52c3`).

The Dashboard's migrations of December are described in their Backend Delivery notes. The latest is `20261223100000_event_settings_modules` ([[BD-53 Event Settings & Templates Backend Delivery]]): `events.access`, `format`, `visibility`, `entry_control`, `switched_modules` and `module_options`, with six enums; additive. It gives existing events what they already have: every one but an empty draft becomes `PAID_TICKETS`, and Agenda, Speakers and Exhibitors are on where there are some. All 46 replay on an empty database at `main @ ca2d955`; not confirmed on real data.

**Use `pnpm prisma:deploy`, never `prisma migrate dev`.** Prisma can see the GiST index on `geo` but cannot type the column, so `migrate dev` offers a migration that **drops the geospatial index**. `migrate deploy` never diffs.

**Never edit an applied migration.** A schema change gets a new folder:

```bash
pnpm prisma:generate
mkdir -p prisma/migrations/$(date +%Y%m%d%H%M%S)_<description>
pnpm prisma migrate diff --from-migrations prisma/migrations --to-schema prisma/schema \
  --script -o prisma/migrations/<new folder>/migration.sql
```

Read the SQL before committing.

## Constraints the database owns

- One default profile per account, one default Ring per owner, one GLOBAL role grant per user, one live subscription per owner and plan, one `PENDING` invitation and one `PENDING` join request per Ring and person (partial unique indexes).
- A join code is 8 characters of `[A-HJ-NP-Z2-9]` (no 0/O/1/I), its label 1–40 characters, its use limit at least 1 and its use count never above it; an invitation's window ends after it starts (CHECK constraints, `20261108150000_ring_invitations_and_join`).
- An order has exactly one buyer; a post carries a Ring or an event; time windows are ordered; money is non-negative; a connection pair is canonical (`user_a_id < user_b_id`).
- `availability_slots`: `EXCLUDE USING GIST (user_id WITH =, tstzrange(starts_at, ends_at, '[)') WITH &&)`. Two concurrent bookings cannot both commit.
- `pincasts.geo` kept in sync by the `pincasts_sync_geo` trigger, GiST-indexed.

## Schema changes the design will need

| Change | Driven by |
|---|---|
| Base profile work fields (headline, company, location, avatar, bio) | [[ND-02 Base profile work fields]] |
| Ring settings columns (audience, join policy, members visible, …) | [[ND-04 Ring settings]] |
| `pinNameChangedAt` | [[ND-06 Pin name rules]] |
| `WIDGET_TYPE` + AVAILABILITY, PAYMENT, NOW_PLAYING, TESTIMONIAL | [[F-13 Widgets]] |
| Products / catalogue table | [[F-23 Events During]] |

## Seeding

`pnpm db:seed`, explicit and idempotent (`upsert`). Reference data (permissions, roles, interests) everywhere; demo users only when `NODE_ENV !== 'production'`. Demo accounts are listed in [[Developer Setup]].

Related: [[Spec Map]] (entity → model → file) · [[Developer Guide]]
