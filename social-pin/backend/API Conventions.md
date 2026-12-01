---
id: P-10
type: project
layer: backend
created: 2026-10-15
updated: 2026-12-01
tags: [project]
---

# API Conventions

## DTOs

One DTO per direction / operation. Every field carries both a `class-validator` rule and `@ApiProperty` / `@ApiPropertyOptional`. `Update<X>Dto extends PartialType(Create<X>Dto)` with `PartialType` from `@nestjs/swagger`. `Search<X>Dto extends paginationDtoMixin({ limit: { default: 20 } })`. `@MyIsOptional()` for "absent is fine", `@MyIsOptional(true)` when `null` clears a field. Never accept a Prisma type as a body.

## Entities

The response **allow-list**. `implements PrismaModel` is the drift guard: add a column and the entity stops compiling until someone decides whether it is public. A narrower audience gets its **own entity**, never a runtime `delete row.x`:

- `ProfileEntity` (owner) vs `RingProfileViewEntity` (viewer)
- `RingProfileOwnerEntity` (editing, has `isVisible`, hidden rows) vs `RingProfileViewEntity` (visible rows only)
- `AccountEntity` (a narrow select, not the full `users` row)

`RingProfileViewEntity` is the one computed-payload entity that is not `implements PrismaModel`.

## Serialization and lists

`@Serialize(Entity)` on the handler; the global interceptor runs `plainToInstance(entity, data, { excludeExtraneousValues: true })`. Controllers never call `new Entity()`. Lists return `{ data, meta: { total } }`; **`meta.total` is the unpaginated count**.

## Pagination and search

Filters live in a `*QueryBuilderService extends AbstractQueryBuilder`, never inline. `build()` takes `OmitPagination<DTO>`. The builder skips `undefined`, not falsy values, so `isTemporary: false` is a real filter. Always-applicable scoping (`deletedAt: null`) goes in `defaultQuery`. `TABLE_MAX_LIMIT = 50` is a hard ceiling. Ordering is each endpoint's explicit decision.

## Transactions

Services inject `TransactionHost<PrismaTxAdapter>` and use `this.txHost.tx`; they never inject `PrismaService`. `@Transactional<PrismaTxAdapter>()` for read-then-write, parent + children, or any multi-write that must be all-or-nothing. Nested calls join the caller's transaction via CLS.

## Idempotency-Key

A create that must never happen twice takes an optional `Idempotency-Key` header (since backend `main` `01de38d`, 2026-12-01; first on `POST /events/:id/registrations`, [[BD-22 Events Before Backend Delivery]]). The client makes one key per attempt (a UUID) and sends the same key on every retry of that attempt. The server trims it, refuses one over 255 characters (400, no code), and **stores it on the row it creates**: a retry with the same key gets the same 2xx answer and writes nothing; another key, or none, against a row that already exists gets the route's conflict code (`E_EVENT_03` on a registration). A row made without a key is never replayed. Two requests racing with the same key: the unique index decides, and the loser answers as the replay would. Keys live with the row, not in a separate table, and do not expire. The orders route ([[BD-27 Payments & Orders Backend Delivery]]) is to follow the same rule.

## Errors

One body from `AllExceptionsFilter`:

```json
{ "statusCode": 404, "message": "Ring not found", "error": "NotFound",
  "path": "/api/v1/rings/abc", "timestamp": "2026-10-07T09:41:22.104Z" }
```

Domain errors carry a stable `ErrorCode` (`E_RING_02`); all codes live in `common/enums/error-code.enum.ts`; a retired code is never reused. Never leak a Prisma error message.

## Bootstrap and config

`configureApp(app)` owns prefix (`api`), URI versioning (`v1`), CORS, the `ValidationPipe`, serializers, static uploads and the filter; `main.ts` adds Swagger, the port and the banner. The banner prints the real base `/api/v1`, because Nest's route log omits the version segment. `process.env` is read only in `src/config` (plus `PrismaService`'s constructor, `prisma.config.ts` and the seed client).

## Testing

Unit specs beside the unit; mock `PrismaService` with `$transaction: jest.fn((cb) => cb(prismaMock))` via `transactionalTestingImports`. e2e specs call the same `configureApp(app)` and need a disposable seeded Postgres.

Related: [[Architecture]] · [[Database & Migrations]]
