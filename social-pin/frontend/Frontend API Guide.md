---
id: P-07
type: project
layer: frontend
created: 2026-10-15
updated: 2026-12-30
tags: [project]
---
# Frontend API guide

> ⚠ Affected by [[Frontend Contract]] (2026-11-15): GET /profiles/ring-privacy is missing from this guide. The app (social_pin rings/F-11/honest-rings @ 778d9b4) calls it for Me › Privacy: one call, `{ data: RingPrivacyEntity[], meta: { total } }`, every Ring you own (default first, then newest), each with its private-field switches; a switch is PATCH /rings/:ringId/projection, then the list is read again (as BI-04 S4 documents) (/backend)

What the client needs to know to build against this API. The OpenAPI document
at `/docs` is the contract; this explains the parts that are a *model* rather
than a signature.

Base URL: `/api/v1`. All versioning is in the URI.

---

## The one concept to get right

**You never fetch "a user's profile". You fetch a ring projection.**

Every response about another person is a `RingProfileViewEntity` — the
perspective of whichever of their rings the viewer is in. Three consequences for
the client:

1. **The same pin name returns different bodies to different viewers.** Do not
   cache a projection under the person's id alone; key it by (viewer, person).
2. **A field being `null` does not mean the person left it blank.** It means
   *this ring does not share it*. Render "not shared", not "none".
3. **The response never tells you which ring you are in.** There is no `ringId`.
   Do not build UI that implies one, and do not expect the field to appear later
   — its absence is the privacy model.

A viewer may hold several perspectives of one person (they were added to more
than one of their rings). `GET /views/user/:userId/perspectives` returns them
all, which is what the "switch modes" UI is for. They arrive in a stable order:
the ring the viewer was put in first, then the others in the order they were
added (D-15), whatever the person's default ring is. The first one is what
`GET /views/pin/:pinName` renders and the ring a Shared with me row opens, so
View 1 always matches both. Your own perspectives start with your default
ring. They carry no identifier, so the switcher must index by position.

### 404 is not always "missing"

`GET /views/pin/:pinName` returns the same 404 body for all of:

- no such pin name,
- the pin name exists but is not shared with you,
- you are blocked.

This is deliberate: distinguishable errors would let the endpoint be used to
test who exists and who has whom in a ring. Show one message — *"This profile
isn't available to you"* — and do not try to infer which case it was.

---

## Authentication

**There are no passwords.** Every sign-up and every sign-in is a 6-digit
one-time code sent to an email or a phone.

### Sign-up is three calls, in order

```
POST /auth/sign-up               { email } or { phone }
  → 201 { destination, channel, expiresAt, devCode }   a 6-digit code is issued

POST /auth/verify-code           { destination, code, purpose: "SIGN_UP" }
  → 201 { onboardingToken, purpose, expiresIn }        valid 15 minutes

POST /auth/complete-registration { onboardingToken, pinName, fullName? }
  → 201 { accessToken, refreshToken, tokenType, expiresIn }
```

Step 3 creates the person's profile, their default ring and that ring's
projection, so a successful response means they have a working identity — not
just an account.

The `onboardingToken` is **not** a session. It proves only "this destination was
verified, for this purpose", and the API rejects it on every other route. Keep
it in memory for the length of the form; do not persist it.

Check the handle before submitting: `GET /profiles/pin-name/:pinName/availability`
is public and returns `{ pinName, available }`. It never says who holds a taken
handle.

### Sign-in is two calls

```
POST /auth/login          { identifier }          email or E.164 phone
  → 201 { destination, channel, expiresAt, devCode }

POST /auth/login/verify   { identifier, code }
  → 201 { accessToken, refreshToken, tokenType, expiresIn }
```

`login/verify` errors: `400 E_AUTH_05` wrong or expired code, `429 E_AUTH_06`
after 5 wrong tries (request a new code), `403 E_AUTH_03` if the account is
suspended or never finished sign-up.

To resend a code: `POST /auth/request-code { destination, purpose }` with
`purpose` `"SIGN_UP"` or `"LOGIN"`. A new code replaces the previous one.

### `devCode` — temporary

OTP delivery (email/SMS) is not wired yet, so every response that issues a
code also returns it as `devCode`, **in every environment**. Pre-fill or
auto-submit it for now. It will be removed once codes are sent, so keep the
code-entry screen working without it.

When the email or phone has no account, `login` and `request-code` still
return `201` with the same fields **but no `devCode`**, because no code was
issued.

### Sessions

| Token | Lifetime | Sent as | Used for |
|---|---|---|---|
| `accessToken` | 15 min | `Authorization: Bearer` | every API call |
| `refreshToken` | 7 days | `Authorization: Bearer` | **only** `/auth/refresh` and `/auth/logout` |

**Refresh tokens are single-use.** `POST /auth/refresh` returns a new pair and
invalidates the one you sent, in the same transaction. The client must replace
what it stored; a replay returns `401 E_AUTH_04`.

Two practical consequences:

- **Serialise your refreshes.** If two requests 401 at once and both refresh,
  the second one rotates a token the first already consumed and the session
  dies. Queue the refresh and let the waiters retry with the new token.
- A `401 E_AUTH_04` means "sign in again", not "retry".

Sending an access token to `/auth/refresh` fails, and vice versa — they are
signed with different secrets and carry a `scope` claim.

`POST /auth/logout-everywhere` revokes every session, including the caller's.

---

## Error shape

One body for every failure:

```json
{
  "statusCode": 409,
  "errorCode": "E_RING_01",
  "message": "You already have a ring with this name",
  "error": "Conflict",
  "path": "/api/v1/rings",
  "timestamp": "2026-10-07T09:41:22.104Z"
}
```

Domain errors carry a stable `errorCode` (`E_RING_01`, `E_AUTH_04`, …) on the
body (since backend `70068f3`, on `main` since 2026-11-11, [[S-87 Error Contract Story|Error Contract]]),
and `error` names the status (`NotFound`, `Conflict`, …). **Branch on the code,
display the message**: the message is for humans and may be reworded at any
time; the code will not change meaning. A few codes add a field of their own
(`E_CONNECTION_REQUEST_03` carries `requestId`).

Validation failures carry **no** `errorCode` and set `message` to a **string
array**, one entry per failed constraint. Handle both shapes.

Unknown body keys are rejected with a 400 rather than ignored, so a typo'd field
name fails loudly in development.

Booleans are `true` / `false`: JSON booleans in a body, the strings `"true"` /
`"false"` in a query string (either is accepted in both places). Any other value
(`"yes"`, `"0"`, `1`, `null`) is a 400, never read as `true`.

On a `PATCH`, `null` clears a field only where its note says so (a Ring's
`purpose`, a link's `label`, …); `null` on any other field is a 400. To leave a
field unchanged, leave it out.

---

## List endpoints

Every list returns the same envelope:

```json
{ "data": [ … ], "meta": { "total": 137 } }
```

`meta.total` is the **unpaginated** count — use it for the page count, not
`data.length`.

Query parameters: `?limit=20&skip=40`. **`limit` is capped at 50**; asking for
more is a 400, not a silent clamp.

Ordering is per endpoint and documented on each one. Where an endpoint states it
is unordered, `skip` paging over it is not coherent — do not build a pager for
it.

---

## Endpoint summary

### Auth — `/auth`

| Method | Path | Auth | |
|---|---|---|---|
| POST | `/auth/sign-up` | public | Start sign-up; issues a code |
| POST | `/auth/request-code` | public | Resend a SIGN_UP or LOGIN code |
| POST | `/auth/verify-code` | public | Answer a sign-up code → onboarding token |
| POST | `/auth/complete-registration` | public | Pin name → session |
| POST | `/auth/login` | public | Email or phone → issues a code |
| POST | `/auth/login/verify` | public | Answer the login code → session |
| POST | `/auth/refresh` | **refresh** | Rotates the pair |
| POST | `/auth/logout` | **refresh** | Revokes the presented token and ends your live PinCast |
| POST | `/auth/logout-everywhere` | access | Revokes all sessions and ends your live PinCast |

### Account — `/users`

| Method | Path | |
|---|---|---|
| GET | `/users/me` | The authenticated account |
| PATCH | `/users/me` | Email / phone (changing either clears its verified flag), `findableByPinName` (the Discover switch, see *Search*) and `coreRingOpenToStrangers` ("Strangers can see my Core Ring", on by default, D-62) |
| DELETE | `/users/me` | Soft-deletes and revokes every session; ends the account's connections, closes its pending requests both ways and removes its blocks, silently (D-25), and ends its live PinCast |

There is no `GET /users/:id`. Another person is reachable by Pin name through
the search (*Search* below), which hands out a Pin name and a button, and is
opened only through a ring projection.

### Search — `/search`

| Method | Path | |
|---|---|---|
| GET | `/search/pin-names` | `?q=&limit=20&skip=`: people by part of a Pin name, 3+ letters matched anywhere, a leading `!`/`@` ignored, any case. The exact name first, then people who have you in one of their Rings, then everyone else, A→Z. Each row: `pinName`, `accountName`, `avatarUrl` (signed, 15 min), `relationship` (`CONNECTED` / `REQUESTED` / `ASKED_ME` / `NONE`), `requestId`, `canOpenCard`. 400 `E_SEARCH_01` under 3 letters, 429 `E_SEARCH_02` past 30 searches a minute |

Never in a result: yourself, a blocked pair either way, or someone who turned
"Let people find me by Pin name" off (`findableByPinName` on `/users/me`, true
by default) and does not have you in a Ring. A row carries no user id and
nothing from any Ring: the name and photo are the sign-up ones, the same for
every searcher. Opening a row is `GET /views/pin/:pinName`, allowed only when
`canOpenCard` (true when they have you in a Ring, or their Core Ring is open to
strangers, D-62); Connect and Accept are the Connections routes with the row's
`pinName` or `requestId`. Details: BI-19 Discover Hub & Search Backend
Integration.

### Profiles — `/profiles`

| Method | Path | |
|---|---|---|
| GET | `/profiles/pin-name/:pinName/availability` | **Public.** `{ pinName, available }` |
| GET | `/profiles` | Your own profiles, default first |
| POST | `/profiles` | An additional profile |
| GET | `/profiles/:id` | One of your own |
| PATCH | `/profiles/:id` | |
| POST | `/profiles/:id/default` | Promote; demotes the previous default |
| DELETE | `/profiles/:id` | 409 on the default — promote another first |

These return **your own** profile, including the sensitive fields. Whether an
audience sees them is set per ring, not here.

### Rings — `/rings`

| Method | Path | |
|---|---|---|
| GET | `/rings` | Rings you own ("My Rings"); `meta.ringLimit: { used, max }`, at most 5 of your own (D-57; Event, company and archived Rings don't count). The default Ring is named "Core" (D-66) |
| GET | `/rings/shared-with-me` | The **people** who share with you, one row each: `{ ringId, pinName, displayName, avatarUrl, expiresAt, ringName, memberCount, userId, inMyRings }` (`userId` and `inMyRings` for *Add back*, D-65); pagination only (D-14). `ringName` only on a Ring you joined knowingly (an invitation, a code, an approved request, D-18), `memberCount` there only when its members may see each other; both `null` otherwise. On such a row, `myCardRingId` / `myCardRingName`: which of **your own** Rings its members see (D-34) |
| GET | `/rings/shared-with-me/count` | `{ people }`, equal to the list's `meta.total` |
| POST | `/rings` | PERSONAL or CORPORATE only; takes the six D-04 settings |
| GET | `/rings/managed` | The Rings **you administer** (not your own): `{ id, name, colorHex, style, ownerDisplayName, myLevel }`, A to Z; pagination only |
| GET | `/rings/:id` | The owner or a live admin of the Ring, with `myLevel` (`OWNER`, `MEMBER_MANAGER`, `CONTENT_MANAGER`) and `memberCount`; for an admin the keys `purpose`, `membersCanSeeEachOther`, `membersCanSaveAttachments` are absent; 404 `E_RING_02` for anyone else |
| PATCH | `/rings/:id` | By level: name, colour, style, dates for the owner and any admin; `joinPolicy`, `requireApproval`, `membersCanInvite` for the owner and a `MEMBER_MANAGER`; `purpose`, the two privacy settings, `parentRingId`, `profileId`, `isTemporary` for the owner only. One field above your level: 403 `E_RING_05`, nothing saved |
| GET | `/rings/:ringId/admins` | The owner only: the admins of a company Ring, `{ userId, displayName, pinName, avatarUrl, level, createdAt }` |
| POST | `/rings/:ringId/admins` | The owner only: `{ userId, level }` (`CONTENT_MANAGER` / `MEMBER_MANAGER`), a current member of a `CORPORATE` Ring; 400 `E_RING_ADMIN_01` / `_02`, 409 `E_RING_ADMIN_04` |
| PATCH | `/rings/:ringId/admins/:userId` | The owner only: `{ level }`; 404 `E_RING_ADMIN_03` |
| DELETE | `/rings/:ringId/admins/:userId` | The owner only; the membership stays (204); 404 `E_RING_ADMIN_03` |
| POST | `/rings/:id/default` | Owner only; 409 `E_RING_09` on a temporary ring |
| POST | `/rings/:id/copy` | Owner only; a new ring with the settings, what it shows and its main button, never the members (D-05). A sixth Ring of your own (here or on `POST /rings`) is 409 `E_RING_12` |
| POST | `/rings/:id/disposition` | `KEEP` / `MERGE` / `AUTO_DELETE` for a temporary ring whose window has ended; 409 `E_RING_10` on any other ring, the default included |
| DELETE | `/rings/:id` | 409 on the default |

Filters on `GET /rings`: `name`, `type`, `status`, `isTemporary`. `GET /rings/shared-with-me` takes none (a 400): a filter on a Ring would tell a member which Ring they are in. Shapes and errors: [[BI-08 Rings Backend Integration]]; the admins, *Rings you manage* and the admin read: [[BI-23 Delegated Admins Backend Integration]]. Admin rights need a live membership: a lapsed one suspends them (403 / 404 as for anyone else) until it is renewed.

`EVENT`, `MINI_EVENT` and `MEETING` rings are created by their own flows and are
rejected here with a 400 — they would otherwise exist with no context behind
them.

### Ring members — `/rings/:ringId/members`

**Owner or an admin at `MEMBER_MANAGER` only — all of it** (a `CONTENT_MANAGER`
gets 403 `E_RING_05`). A member cannot read this, not even their own row,
because the row names the ring.

| Method | Path | |
|---|---|---|
| GET | `/rings/:ringId/members` | The roster, newest first; each row with the member's `displayName`, `pinName`, `avatarUrl` as you see them; `?status=`, `?name=` (search on that card), paged |
| POST | `/rings/:ringId/members` | Grant this ring's perspective |
| PATCH | `/rings/:ringId/members/:userId` | Adjust the access window |
| POST | `/rings/:ringId/members/:userId/reassign` | Move to another of your rings |
| DELETE | `/rings/:ringId/members/:userId` | Revoke |

Both `reassign` and expiry take effect **immediately** — access is resolved per
request, so there is nothing to invalidate client-side beyond refetching.

Each row carries `origin`: `PLACED` (added by you or an admin, a connection
accepted into the ring, a reassign) or joined knowingly through an
`INVITATION`, a `JOIN_CODE` or an approved `JOIN_REQUEST`. Read-only; an add or
a reassign always makes it `PLACED`.

### Joining a ring — invitations, join codes, join requests

How a person gets into **someone else's** ring knowingly ([[F-17 Ring Invitations & Join]]).
Literal routes first; the owner's hang off one ring (owner, or an admin at
MEMBER_MANAGER+).

| Method | Path | |
|---|---|---|
| GET | `/rings/invitations/mine` | My pending invitations: the ring's **name**, owner, inviter, window, `valid`, `business`; never the ring's id, colour, type or purpose |
| POST | `/rings/invitations/:id/accept` | Join: a member at once, with the invitation's window → `{ ringId, ringName }` |
| POST | `/rings/invitations/:id/decline` | Decline |
| POST | `/rings/invitations/:id/dismiss` | Dismiss one with `valid: false` (409 `E_RING_INVITATION_06` on a valid one) |
| GET | `/rings/:ringId/invitations` | Invited · N: pending and declined |
| POST | `/rings/:ringId/invitations` | Invite `{ userId }` or `{ pinName }`, optional `startsAt` / `expiresAt`; the owner, an admin, or a member while `membersCanInvite`; works under every `joinPolicy` |
| POST | `/rings/:ringId/invitations/:id/withdraw` | Whoever sent it, the owner or an admin |
| POST | `/rings/join-codes/resolve` | `{ code }` → the review `{ ringName, owner, requireApproval, business }` before anything happens |
| POST | `/rings/join-codes/join` | `{ code }` → `{ outcome: JOINED \| REQUESTED, ringName, ringId, requestId }` |
| GET / POST | `/rings/:ringId/join-codes` | The ring's codes / make one `{ label, endsAt?, useLimit? }` (up to 10 active; 409 under `INVITATION_ONLY`) |
| POST | `/rings/:ringId/join-codes/:codeId/turn-off` | Stop a code and its QR at once |
| GET | `/rings/join-requests/mine` | My pending and declined requests |
| DELETE | `/rings/join-requests/:id` | Cancel a pending one, dismiss a declined one (200, no body) |
| GET | `/rings/:ringId/join-requests` | Waiting on you · N, with the label of the code each person used |
| POST | `/rings/:ringId/join-requests/:id/approve` · `/decline` | Approve (a member at once, origin `JOIN_REQUEST`) or decline |
| GET / PUT | `/rings/:ringId/my-card` | **A member's own side** of a ring joined knowingly: which of your own Rings its members see, `{ shownRingId, shownRingName, picked, seenByMembers }`; `PUT { shownRingId: uuid \| null }` (null = your default; 400 `E_RING_MEMBER_05` if it is not one of your own live Rings) |
| POST | `/rings/:ringId/leave` | Leave a ring you joined knowingly; the owner is not told |
| GET | `/rings/:ringId/colleagues` | The other members, as one of them sees them, only while the ring lets members see each other: `{ data: [{ userId, card }], meta: { total } }`, each `card` the ring that member picked, never its id or name; `?name=`, paged |

A code is 8 characters without look-alikes, shown `K7QM-4RXT`; send it in any
case, dash optional. A **join QR** carries `socialpin://join/<code>`: send the
scanned text as `code` (a badge carries `https://socialpin.me/q/<token>` and goes
to `/views/qr/:token`). Every code that doesn't work (wrong, off, ended, used
up, an invitation-only ring, your own, a block) is one 404,
`E_RING_JOIN_CODE_01`; 10 such tries in 15 minutes is 429 `E_RING_JOIN_CODE_02`.
A pending invitation or request grants nothing. `my-card`, `leave` and `colleagues`
answer the views' one 404, `E_RING_ACCESS_01`, wherever they don't apply (a ring you
were placed in has no card step or leave; colleagues while members can't see each
other), so nothing hints at why. Details:
[[BI-17 Ring Invitations & Join Backend Integration]].

### Companies — `/businesses`

The companies you are part of, from **your** side ([[F-15 Companies]]). The
server decides which: the ones you own, the ones with a Ring you joined
knowingly, and the ones whose team you are on. A Ring its owner placed you in
never lists a company. The business account setup ([[F-24 Exhibitor]], since
`490c16c`) creates a business as a `DRAFT` and makes it `ACTIVE` at *Finish*; one
business per person. How to call it: [[BI-27 Exhibitor Backend Integration]].

| Method | Path | |
|---|---|---|
| GET | `/businesses/mine` | My companies, A to Z, paged (`limit` default 20, max 50): `{ data: [{ id, name, logoFileId, myBadge, peopleCount, joinedAt }], meta: { total, ownsBusiness, ownedBusinessId, ownedBusinessStatus, ownedBusinessName } }`; the three `owned…` fields tell you about your own business even when it is not `ACTIVE` and so in no list (`ownsBusiness` is true only for `ACTIVE`) |
| POST | `/businesses` | Setup step 1: `{ name, website, industry?, activity? }` → 201 `{ businessId, ringId, status: "DRAFT" }`, the company and its card Ring together; 409 `E_BUSINESS_07` if you already own a business |
| PATCH | `/businesses/:id` | The owner saves a setup step, or edits the company later: any of the setup fields and `setupStep` → 200, the owner's detail; 400 `E_FILE_04`, 403 `E_BUSINESS_05` |
| POST | `/businesses/:id/finish` | The owner makes the `DRAFT` `ACTIVE` → 201 `{ businessId, ringId, status: "ACTIVE" }`; 400 `E_BUSINESS_08` with `missing` (required: `name`, `website`, `industry`, `email`, `about`) |
| GET | `/businesses/:id` | One company: the row above plus `domain`, `cardRingId`, `rings[]` (`ringId`, `name`, `myExpiresAt`, `peopleCount`, `myAdminLevel`), `adminRights`, `colleagues`, `licenceState`, and `setup` (the owner's, `null` for anyone else); the owner also reads their own `DRAFT` |
| POST | `/businesses/:id/leave` | Leave the company in one step: its Rings, your admin rights, your pending join requests, your place on its team, your places on its stands at events not over (201, no body; 409 `E_BUSINESS_02` for the owner) |
| GET | `/businesses/:id/events/:eventId/team` | The owner reads the stand team at an event: `{ exhibitorStatus, editable, levelLabel, members[], available[] }`; 404 `E_EXHIBITOR_02` if the company doesn't exhibit there |
| PUT | `/businesses/:id/events/:eventId/team` | The owner sets the whole stand team, `{ userIds }` (≤ 50); each is registered as an exhibitor with their own Event Ring and pass, no ticket → 200, the same body; 409 `E_EXHIBITOR_03` not approved yet, 400 `E_BUSINESS_09` not on the team, 409 `E_EXHIBITOR_04` registered otherwise (both name `userIds`) |
| GET | `/businesses/:id/event-invitations` | The owner reads the organizers' invitations, latest event first, paged (`limit` default 20, max 50): `{ data: [{ eventId, eventName, dates, status, boothPrice, currency, payment, booth, discoverable, fileRequests[] }], meta: { total } }`; `[]` for a `DRAFT` company |
| POST | `/businesses/:id/event-invitations/:eventId/accept` | The owner accepts → 201 the row; a free booth `ACCEPTED` and the stand approved; 403 `E_EVENT_04` for a paid booth (no checkout yet); 409 `E_EXHIBITOR_01` already answered; 404 `E_EXHIBITOR_02` no invitation, `E_EVENT_01` the event over |
| POST | `/businesses/:id/event-invitations/:eventId/decline` | The owner declines → 201 the row `DECLINED`; the same refusals, without `E_EVENT_04` |
| PUT | `/businesses/:id/event-invitations/:eventId/file-requests/:requestId` | The owner answers a file request with `{ fileId }` (from `POST /files`) → 200 `{ id, label, dueAt, file: { name, url } }`; 400 `E_FILE_04`, 404 `E_EXHIBITOR_05` |
| PATCH | `/businesses/:id/events/:eventId` | The owner sets *Discoverable via Gemma* for the stand, `{ discoverable }`, **a JSON boolean only** (a string is 400) → 200 `{ businessId, eventId, discoverable }`; off by default |
| GET | `/businesses/:id/events/:eventId/analytics` | The owner's booth counts for one day (`?day=YYYY-MM-DD`, the event's timezone): `{ day, timezone, days, qrScans, ringOpens, deckViews, videoViews, byHour[24] }`; counts only, never a person |
| GET | `/businesses/:id/events/:eventId/leads` | The owner's leads, paged, newest first: `{ data: [{ name, pinName, fields, via, at }], meta: { total } }`; only who connected (or met) the team at the event, with only what their card shows |
| GET | `/businesses/:id/events/:eventId/leads.csv` | Every lead as a CSV file (`text/csv`, attachment `leads.csv`), the same values, no email unless the card shows it |
| POST | `/events/:id/exhibitors/:exhibitorId/views` | An **attendee** in event mode reports opening the stand's deck or video, `{ kind: "DECK" \| "VIDEO" }` → 201 `{ counted }` (`false` for the company's owner or team, nothing written); 404 `E_RING_ACCESS_01` not at the event or the stand not on my list. Once per open, never retried: every call counts |

Accepting an invitation to a company's card Ring (`POST /rings/invitations/:id/accept`) puts you on its team once the company is `ACTIVE`. How to call the stand team, the booth, *Discoverable*, analytics, leads and the deck and video views: [[BI-27 Exhibitor Backend Integration]].

`peopleCount` and `colleagues` are `null` when you may not see the people: show
nothing, and never call a roster to find out. A Ring's `name` is `null` when you
were placed in it. `licenceState` is `null` for everyone but the owner. Asking to
organize events is the licence request now (see *Dashboard* below); the
`/businesses/:id/organizer-request` routes and `organizerStatus` are gone.
Anything you are not part of is one 404, `E_BUSINESS_01`, whatever the reason.
Joining a company Ring is the Ring join flow above, never a route here. Details:
[[BI-21 Companies Backend Integration]].

### Events — `/events`

The visitor's side of an event before it ([[F-22 Events Before]]): published
events only, read the same by every signed-in user, and the free RSVP, which
also makes your own Event Ring ([[F-21 Event Ring Auto-creation]]). The
organizer's side is *Dashboard* below.

| Method | Path | |
|---|---|---|
| GET | `/events` | `view=discover` (default: published, public, not ended, soonest first) or `view=mine` (my registrations, upcoming then past, `isPast`); filters `q`, `category`, `city`, `from`, `to`, `maxPrice`; paged (`limit` default 20, max 50): `{ data: EventCard[], meta: { total } }`; `contactsGoing` is `null` or `{ count, faces[≤3] }` |
| GET | `/events/:id` | The card plus `access`, `description`, `schedule` (by day, in the event's `timezone`), `counts`, `lounges`, `myRegistration { levelId, level, badgeNumber, eventRingId } \| null`, `onSale`, `allSoldOut`, `amExhibitor`; an `ENDED` event still opens |
| GET | `/events/:id/levels` | `{ access, levels, sessions }`, not paged, both lists empty while the event has no tickets: each level with `price` (`"0.00"` free), `wasPrice`, `pill`, `capacityLeft`, `soldOut`, `buyable` (false for the exhibitor level), `onSale`, `features`; paid sessions with `includedIn` |
| GET | `/events/registration-form` | The two choice lists of the one registration form, `{ industries, goals }`, each `{ id, label }` |
| GET, PATCH | `/events/:id/registrations/mine/form` | My own answers, `{ form, canEdit, editableUntil }`, and correcting them while `canEdit`; 409 `E_EVENT_REGISTRATION_04`, 404 `E_EVENT_REGISTRATION_05` |
| POST | `/events/:id/registrations` | The free RSVP: `{ levelId, form: { fullName, email, company, jobRole, industry, goals } }` (name and email required; `levelId` required while the event has levels, a 400 while it has none), 409 `E_EVENT_REGISTRATION_06` (the event's `access` takes no registration this way), 409 `E_EVENT_REGISTRATION_02` (registration not open), 409 `E_LICENCE_06` (the organizer's attendee limit), optional header `Idempotency-Key` → 201 `{ registrationId, eventRingId }` (a registration and your Event Ring in one transaction, **no order**; `eventRingId` never `null` here). 404 `E_EVENT_01` (no such event, not published, or ended), 409 `E_EVENT_02` (sold out), 409 `E_EVENT_03` (already registered), 400 `E_EVENT_05` (the exhibitor level); a paid level or a bad answer is 400 with no code |

**One key per attempt.** Make an `Idempotency-Key` (a UUID) when the person taps
*Register* and send the same key on every retry: a retry with it gets the same
201 and nothing is written twice; a second registration with another key, or
none, is 409 `E_EVENT_03`. The rule is in `API Conventions`.

**The organizer decides which parts an event has.** `access` says how people
get in: `OPEN` (nothing to register for), `FREE_RSVP`, `PAID_TICKETS`,
`APPROVAL_REQUIRED` (nobody can approve yet, so no new registration) and
`INVITE_ONLY`. A part that is switched off is simply absent from the reads (no
levels, no speakers, no stands), and acting on it, such as ordering a ticket or
downloading the event badge, is 404 `E_EVENT_MODULE_01` with `module`: refetch
the event. An early-bird `price` goes back to the full price when it ends, and
that is what an order charges
([[BI-35 Event Settings & Templates Backend Integration]]).

Money is a decimal string with two places (`"120.00"`). Never send interests:
only the registration form's fields; the event's own questions
(`GET /events/:id/questions`) are gone. Take the Event Ring from
`eventRingId`, never from `GET /rings`. Leave empty filters out (`limit=` and
`skip=` empty are 400, as on every list). A paid level is bought through
`GET /payments/availability`, `POST /orders`, `GET /orders`, `GET /orders/:id`
and `POST /orders/:id/simulated-payment`: a simulated checkout, no money moves,
off in production (403 `E_EVENT_04`). `badgeNumber` is always `null`. The form, the window, the orders and their
errors: [[BI-32 Tickets & Registration Backend Integration]]. The rest:
[[BI-22 Events Before Backend Integration]],
[[BI-25 Event Ring Auto-creation Backend Integration]].

### Dashboard — `/organizer`, the licence, the door

The web console's organizer side ([[M-10 Dashboard Module]]). Each guide has its
screens, shapes and errors:

| Area | Routes | Guide |
|---|---|---|
| The workspaces and the events team | `GET /organizer/workspaces`; `/businesses/:id/events-team` | [[BI-29 Organizer Account & Team Backend Integration]] |
| The company's licence | `GET /licences/plans`; `/businesses/:id/licence…` | [[BI-34 Licences Backend Integration]] |
| Events: create, set up, publish, cancel, close | `/organizer/workspaces/:businessId/events`; `/organizer/events/:eventId…` | [[BI-31 Event Setup & Publishing Backend Integration]] |
| The event's five settings and its modules | `/organizer/events/:eventId/settings`, `/settings/effects`, `/modules`, `/modules/:module`, `/modules/:module/options/:option` | [[BI-35 Event Settings & Templates Backend Integration]] |
| Ticket levels, registration settings, orders, refund | `GET /organizer/payments`; `/organizer/events/:eventId/levels`, `/level-parts`, `/registration-settings`, `/orders`; `POST /events/:eventId/orders/:orderId/refund` | [[BI-32 Tickets & Registration Backend Integration]] |
| The door | `GET /organizer/check-in/today`; `/events/:id/check-in/…`; `POST /events/:id/badge` | [[BI-33 Check-in Backend Integration]] |
| The Admin Console | *Admin panel* below, and `/admin/licences`, `/admin/companies` | [[BI-30 Operator Panel Backend Integration]], [[BI-34 Licences Backend Integration]] |

Read an event's modules before its other screens: a new event is a free RSVP,
with tickets, agenda, speakers and stands off. An organizer route whose module
is off is 404 `E_EVENT_MODULE_01`. At the door, a scan at an event that ticks
names off a list is 409 `E_CHECK_IN_05`.

The attendees' routes (`/organizer/events/:eventId/attendees…`) and staff's
`/admin/events` are on `main` too, with no guide yet: their requirements are
back with the frontend.

### Ring projection — `/rings/:ringId/projection`

The owner's editing surface. Responses include the `isVisible` flags and hidden
rows, which the viewer shape never does.

| Method | Path | |
|---|---|---|
| GET | `/rings/:ringId/projection` | Created on first access |
| PATCH | `/rings/:ringId/projection` | Bio, nickname, avatar, theme, the `show*` opt-ins, and `primaryAction: { type: CONNECT \| LINK \| PHONE \| EMAIL, linkId? }`, the main button, only on a detail switched on in this Ring (400 `E_RING_PROFILE_07`, D-56) |
| POST / PATCH / DELETE | `…/links[/:linkId]` | Social and contact links |
| POST / PATCH / DELETE | `…/info-blocks[/:blockId]` | "Add information to your ring" |
| POST / DELETE | `…/attachments[/:attachmentId]` | Files |

Link `value` is validated against `type`: URL types must be absolute `http(s)`
(a `javascript:` URL is rejected), phone types must be E.164, `LOCATION` must be
`"latitude,longitude"`. Several links of the same type are allowed — label them
to tell them apart.

The `show*` flags all default to **false**. A newly created ring shares no
birthdate, gender, marital status, phone or email until the owner turns it on
for that ring specifically.

### Views — `/views`

| Method | Path | |
|---|---|---|
| GET | `/views/pin/:pinName` | Resolve a person by handle; a stranger gets their Core Ring while its switch is on (D-62), else the one 404 |
| GET | `/views/ring/:ringId` | Render one named ring — the owner's "View as" |
| GET | `/views/user/:userId/perspectives` | Every perspective you hold of one person |
| GET | `/views/qr/:token` | Resolve a scanned badge or static code: the ring's view plus the code's `expiresAt` (`null` for a static code) |
| GET | `/views/pincast/:token` | The card of a person your PinCast reached, by the token from the people or results list: the ring's view plus the token's `expiresAt` |

### PinCast — `/pincasts`

| Method | Path | |
|---|---|---|
| POST | `/pincasts` | Start through one of your live rings: `{ ringId, radiusMeters (25–500), durationMinutes (5, 30, 60, 180), lat, lng }` → 201 `PincastEntity` (`ring`, `radiusMeters`, `durationMinutes`, `startedAt`, `endsAt`, `serverNow`, `positionRefreshSeconds`) |
| GET | `/pincasts/current` | `{ current: PincastEntity \| null, lastEnded: { id, endedAt, resultsUntil } \| null, serverNow }` |
| PATCH | `/pincasts/current` | `{ ringId?, radiusMeters? }`, the end time kept |
| POST | `/pincasts/current/extend` | +15 min (200) |
| POST | `/pincasts/current/stop` | End now → 200 `{ id, endedAt }` |
| POST | `/pincasts/current/position` | `{ lat, lng }` while the app is open, every `positionRefreshSeconds` (204) |
| GET | `/pincasts/current/people` | The people reached so far, newest first, `?filter=ALL\|NEW`, paginated: `displayName`, `avatarUrl`, `isConnection`, `token`, `detectedAt` |
| GET | `/pincasts/:id/results` | One of your PinCasts: `{ pincast, count, data: rows with state NONE \| REQUESTED (I asked, with my requestId) \| REQUESTED_ME (with their requestId) \| CONNECTED, meta }`; `data` is null once 30 days have passed |

One live PinCast per user; it runs on the server until `endsAt`, and the
countdown is `endsAt` against `serverNow`, never the device clock alone. It ends
earlier on *Stop*, a logout (from any one device), a logout everywhere, a
suspension or an account deletion. Reach
is mutual: the people listed are those in range who are also broadcasting and
whom the access engine lets you see (their ring live, no block), and only they
see you. **Nothing says where**: no coordinate, distance or direction is in any
body, not even your own position. A person is a **token**, never a user id or a
Pin name: it opens their card (`GET /views/pincast/:token`) and addresses
Connect, Block and the relationship (`pincastToken`), for 30 days from the
detection. Every refusal on the token routes is the views' one 404
`E_RING_ACCESS_01`, with the same answer time, as for a badge code. Codes:
`E_PINCAST_01` already live (409), `E_PINCAST_02` no live PinCast (404),
`E_PINCAST_03` distance or duration off the steps (400), `E_PINCAST_04` no such
PinCast of yours (404); a ring that is not yours is 404 `E_RING_02`, yours but
ended 409 `E_RING_03`. Details: BI-20 PinCast & Nearby Backend Integration.

### Badge — `/rings/:ringId/qr` (owner only)

| Method | Path | |
|---|---|---|
| POST | `/rings/:ringId/qr` | The ring's badge code `{ token, issuedAt, expiresAt, url, autoAccept }`: a code lives 60 s; the same while more than 15 s are left, then a new one (201) |
| POST | `/rings/:ringId/qr/reset` | Revoke every live code now and issue a new one (201, same body); ends the scan grace |
| PATCH | `/rings/:ringId/qr` | `{ autoAccept }` → `{ autoAccept }`: Connect by this ring's badge joins the ring at once (off by default) |
| GET | `/rings/:ringId/qr/scans` | `{ scanCount }` across every code the ring has had, static codes' scans of it included |
| GET | `/qr/static` | Your static codes (≤ 3): `{ data: [{ id, label, ringId, autoAccept, isActive, scanCount, url, createdAt }], meta }` |
| POST | `/qr/static` | `{ label, ringId, autoAccept? }` → 201 a static code; a fourth is 409 `E_BADGE_02` |
| PATCH | `/qr/static/:id` | `{ label?, ringId?, autoAccept?, isActive? }`; not yours is 404 `E_BADGE_03` |

A badge code is 32 opaque base64url characters; the QR draws `url`,
`https://socialpin.me/q/<token>`; a static code is the same kind of token that
never expires. Any signed-in user may scan (`GET /views/qr/:token`): a valid code
is the owner presenting that ring, and a scan alone adds nobody to it. A scan
starts 10 minutes of grace: Connect, Block and the relationship by that
`qrToken` work for that viewer until 10 minutes after the scan, even once the
badge shows a newer code. With auto-accept on (the ring's, or a static code's
own), Connect by the code answers `status: "ACCEPTED"`: the person is placed in
the ring, never told its name. Outside `/api`, without sign-in: `GET /q/:token`
(one page for every token) and the two app-link files under `/.well-known/`. Every refusal (malformed, unknown, expired, reset, an
ended or deleted ring, a block) is the views' one 404 body, `E_RING_ACCESS_01`,
with the same answer time; more than 20 scans a minute is 429 `E_BADGE_01`. A
code for a ring that is not yours is 404 `E_RING_02`; for your ring that has
ended, 409 `E_RING_03`. Details: BI-15 Badge & QR Backend Integration.

### Connections — `/connections`, `/blocks`

| Method | Path | |
|---|---|---|
| POST | `/connections/requests` | Ask the person on a card, with **exactly one of** `qrToken` (the card was opened by scan), `pincastToken` (the person was reached by your PinCast), `pinName` (opened by Pin name) or `againFor` (one of your own requests), plus `note?` (≤ 200) and, from event mode, `eventId?` (F-25: tagged with the event only while both are at it; the answer never says which). 201 new, 200 yours already pending |
| GET | `/connections/requests` | `?direction=incoming` or `sent`, paginated; `eventId` with `incoming` only (the event's requests waiting on you), a 400 with `sent`. `source` on Sent is how you addressed the person, never `EVENT`; on Incoming a request from an event you are both at reads `EVENT` |
| DELETE | `/connections/requests/:id` | Cancel your pending request (204) |
| POST | `/connections/requests/:id/accept` | **Exactly one of** `rings: [{ ringId, startsAt?, expiresAt? }]`, `ringIds: string[]` or `ringId` (older apps), with top-level `startsAt?` / `expiresAt?` for any ring without its own; 1–20 rings. Every membership and the connection in one transaction, all or none → 201 `{ connection, memberships[], membership }` (`membership` = the first, deprecated) |
| POST | `/connections/requests/:id/decline` | 200, no body |
| GET | `/connections/relationship` | `?pinName=`, `?qrToken=` or `?pincastToken=`, exactly one: the card's button, `{ state, requestId }`; answers whoever that card opens for (by Pin name, `/views/pin`'s rule) |
| GET | `/connections/count` | Your contacts |
| GET | `/connections` | Your contacts, `?q=&noAccess=`, paginated |
| GET | `/connections/:userId` | A contact, or a member of your Rings who is not one |
| DELETE | `/connections/:userId` | Disconnect (204) |
| POST | `/blocks` | Block, with exactly one of `qrToken`, `pincastToken`, `pinName` or `userId`. 201 new, 200 already |
| GET | `/blocks` | The people you blocked |
| DELETE | `/blocks/:id` | Unblock (204); restores nothing |

A card sends back **what it was opened with**: the scanned token, the PinCast
token or the Pin name, never a user id (D-10). By any key, every refusal is the
views' one 404 `E_RING_ACCESS_01`; by `qrToken` the call goes through the badge
resolve's own check, its 300 ms floor and its limit, so a refused token counts
toward the 20 a minute (429 `E_BADGE_01`) and a successful call does not; by
`pincastToken` through the PinCast resolve's check and its 300 ms floor (no
limit: the token is bound to your own PinCasts). Nothing a connection
does is announced to the other person; a deleted account leaves every list on
the next fetch. Details, shapes and errors: BI-16 Connections Backend
Integration.

`GET /views/ring/:ringId` is the same code path for the owner and for a member,
which is what makes "View as" trustworthy rather than an approximation: the
owner sees byte-for-byte what that audience sees. Every view carries
`primaryAction: { type, linkType, label, value }`, the owner's main button
resolved for the viewer: anything the card does not show reads as `CONNECT`
(D-56). Details: BI-07, BI-09.

### Files — `/files`

| Method | Path | |
|---|---|---|
| POST | `/files` | `multipart/form-data`, field `file`. Max 25 MB. Returns the file with its signed `url` |
| GET | `/files` | Your own library, newest first, paginated: `?kind=image\|document&limit=&skip=`. Each item has `url` and `usedBy: [{ ringId, name }]` (the Rings using it as their photo) |
| GET | `/files/:id` | Metadata for a file you uploaded, with its signed `url` |
| GET | `/files/content/:token` | **Public.** The bytes behind a signed link. You never build this URL: load the `url` / `avatarUrl` the API gave you |
| DELETE | `/files/:id` | |

Accepted types: JPEG, PNG, WebP, GIF, PDF, DOCX/XLSX/PPTX, DOC/PPT, TXT, CSV.
Anything else is a 415. `kind=image` is the four image types; `kind=document` the rest.

Uploading does **not** make a file visible to anyone. It becomes readable when a
context the viewer can reach references it — attach it to a ring projection. The
response deliberately omits the storage path.

**Showing a file: signed links ([[D-16 Files load from signed links that expire in 15 minutes]]).**
Every place the API hands out a file carries a ready-to-load link: `url` on your
own files, `avatarUrl` and `attachments[].url` on a Ring's projection (owner) and
on every `/views/*` response (viewer). A link is made only after the request's
access check, so it opens exactly what that person may see. It needs **no
bearer token**, so an image loader and its cache work unchanged, and it is valid
**15 minutes**. When one fails to load, read the entity that carried it again
for a fresh link; never store a link or build one from an id. A forged, expired
or deleted link answers 404 `E_FILE_01`, the same as a missing file. Links are
paths from the API root (`/api/v1/files/content/…`) unless the API runs with
`PUBLIC_BASE_URL`, in which case they are absolute.

### Admin panel — `/admin`

Operator-only, and the only part of the API gated on the platform `USER_ROLE`.
Everything else in this guide is `role: []` — any authenticated user, scoped to
their own data.

| Method | Path | Role | |
|---|---|---|---|
| GET | `/admin/stats` | SUPER_ADMIN, ADMIN | Dashboard tiles: account lifecycle breakdown, live ring/profile/role counts, `organizers`, `publishedEvents`, `openLicenceRequests`, `businessesToVerify`, `pausedEvents`, `generatedAt` |
| GET | `/admin/waiting-on-staff` | SUPER_ADMIN, ADMIN | Paged, longest waiting first: licences to grant, businesses to verify, events staff paused, by `tag` |
| GET | `/admin/users` | SUPER_ADMIN, ADMIN | `search` matches email or phone; `status`, `accountType`, `role`, `createdFrom`/`createdTo`, `includeDeleted` |
| GET | `/admin/users/:id` | SUPER_ADMIN, ADMIN | Account, scoped grants, and `counts` of profiles/rings |
| PATCH | `/admin/users/:id/status` | SUPER_ADMIN, ADMIN | `ACTIVE` or `SUSPENDED` only, plus an optional `reason`; suspending ends the account's sessions and its live PinCast |
| PATCH | `/admin/users/:id/role` | **SUPER_ADMIN** | The platform role on the JWT |
| GET | `/admin/users/:userId/roles` | SUPER_ADMIN, ADMIN | Scoped grants, unpaged |
| POST | `/admin/users/:userId/roles` | SUPER_ADMIN, ADMIN | `{ roleId, scopeId? }` — scope type comes from the role |
| DELETE | `/admin/users/:userId/roles/:assignmentId` | SUPER_ADMIN, ADMIN | |
| GET | `/admin/roles` | SUPER_ADMIN, ADMIN | Roles with permission keys and holder counts |
| GET | `/admin/roles/permissions` | SUPER_ADMIN, ADMIN | The whole catalogue, unpaged |
| GET | `/admin/audit-logs` | SUPER_ADMIN, ADMIN | `actorId`, `action`, `resourceType`+`resourceId`, `from`/`to`; staff changes only |
| GET | `/admin/audit-logs/:id` | **SUPER_ADMIN** | Full `metadata` |

Four things a client should expect:

- **A 403 here is `RolesUnauthorizedException`**, not the usual domain-error
  body: `{ statusCode, message, error, requiredRoles }`. It comes from the guard,
  before any handler runs.
- **SUPER_ADMIN does not inherit ADMIN.** The guard matches role names with no
  hierarchy, so each route lists every role that may call it. A SUPER_ADMIN can
  use the ADMIN routes because they are listed, not because of rank.
- **Some refusals come from the service, not the guard.** `E_ADMIN_01` (never
  your own account), `E_ADMIN_02` (an ADMIN may not act on another
  administrator) and `E_ADMIN_07` (a GLOBAL-scope grant is SUPER_ADMIN-only)
  are 403s with the normal error body. Expect them on a route your role can
  otherwise reach.
- **Suspending ends the session immediately.** The live refresh tokens are
  revoked in the same transaction, so the account cannot mint a new access
  token; the next `/auth/login/verify` is a 403 `E_AUTH_03`.

The panel reads account state only. It cannot read anybody's profile contents,
ring projections or memberships — those stay behind `RingAccessService`, so the
detail screen returns counts rather than rows. There is no delete route for an
audit entry at any role.

**Files are shown from signed links**, not from ids: `avatarUrl` and
`attachments[].url` on the projection and on every view, `url` on your own files
(see *Files* above). Never render from `avatarFileId` or an attachment id.

---

## Enums

All enums are documented in `/docs` with stable `enumName`s, so a generator
produces named types rather than inline unions. Values are
`SCREAMING_SNAKE_CASE` and safe to switch on.

Worth knowing up front:

- `RING_TYPE`: `PERSONAL`, `CORPORATE`, `EVENT`, `MINI_EVENT`, `MEETING`
- `RING_STATUS`: `ACTIVE`, `EXPIRED`, `ARCHIVED`, `DELETED`
- `RING_DISPOSITION`: `UNDECIDED`, `KEEP`, `MERGE`, `AUTO_DELETE`
- `LINK_TYPE`: 20 values, including `FACEBOOK_PAGE` and `WHATSAPP_BUSINESS` as
  distinct from `FACEBOOK` and `WHATSAPP`, and D-03's `BOOKING`, `BEHANCE`,
  `DRIBBBLE`, `GITHUB`, `YOUTUBE` (all `http(s)` URLs); the value rules per type
  are in [[BI-07 Ring Projection Backend Integration]]
- `ACCOUNT_TYPE`: `FREE`, `PRO`
- `USER_STATUS`: `PENDING`, `ACTIVE`, `SUSPENDED`, `DELETED`
- `USER_ROLE`: `SUPER_ADMIN`, `ADMIN`, `ORGANIZER`, `EXHIBITOR`, `USER` — the
  platform role on the JWT, distinct from the scoped `roles` table
- `ROLE_SCOPE`: `GLOBAL`, `EVENT`, `BUSINESS`, `RING`
- `RING_MEMBER_ORIGIN`: `PLACED`, `INVITATION`, `JOIN_CODE`, `JOIN_REQUEST`
- `RING_INVITATION_STATUS`: `PENDING`, `ACCEPTED`, `DECLINED`, `WITHDRAWN`, `EXPIRED`
- `RING_JOIN_REQUEST_STATUS`: `PENDING`, `APPROVED`, `DECLINED`, `CANCELLED`
- `JOIN_CODE_STATE` (computed): `ACTIVE`, `OFF`, `ENDED`, `USED_UP`; `JOIN_CODE_OUTCOME`: `JOINED`, `REQUESTED`
- `BUSINESS_BADGE` (computed): `OWNER`, `ADMIN`, `MEMBER`; `LICENCE_STATE` (computed): `NONE`, `WAITING`, `NOT_GRANTED`, `ACTIVE`, `SUSPENDED`, `ENDED`
- `RING_ADMIN_APPOINTABLE_LEVEL` (on the wire): `CONTENT_MANAGER`, `MEMBER_MANAGER` (which includes the first). The stored `RING_ADMIN_LEVEL` also has `FULL`, which is never sent: it reads as `MEMBER_MANAGER` (D-50)
- `EVENT_CATEGORY`: `CONFERENCE`, `MEETUP`, `EXPO`, `WORKSHOP`, `OTHER`; `EVENT_GOAL`: `MEET_PEOPLE`, `FIND_SUPPLIERS`, `LEARN`, `HIRE`, `INVEST`; `INDUSTRY`: ten values, read them from `GET /events/registration-form`; `MINI_EVENT_TYPE`: `SEMINAR`, `WORKSHOP`, `LOUNGE`, `VIP_SESSION`, `NETWORKING`, `KEYNOTE`, `OTHER`

## Not yet available

Schema exists, endpoints do not: the invitations of an event team booking, the
organizer's own side of exhibitors and booths, meetings and availability
slots, nearby discovery by ring (the radar), real payments (every order is
simulated), reading notifications, and Gemma. See `Spec Map.md` for the current state of
each.

Badge codes are available (see *Badge* above), and so are Connect, Block and
the relationship by a scanned code or a PinCast token (see *Connections*) and
PinCast itself (see *PinCast*). The `socialpin.me/q/<token>` page and the app
links are built (see *Badge*) but work on phones only once the domain routes
`/q/*` and `/.well-known/*` to the API; the PinCast notifications ("PinCast ended", "pins nearby") and the
30-day purge of PinCast results are not yet.

Per-feature client guides (screens → calls, flows, error tables, what is not
available yet) live in the `social-pin-docs` vault under `frontend/`.

## Log

- 2026-12-30 · backend `main` `dd01990` (pushed) ([[BD-20 PinCast & Nearby Backend Delivery]], [[BI-20 PinCast & Nearby Backend Integration]]) · *PinCast*: `REQUESTED` (with `requestId`) on `GET /pincasts/:id/results`, so a client with a fixed list of states must add it; logout, logout everywhere, a suspension and an account deletion end the live PinCast. No route and no error code added.
- 2026-12-30 · backend `main` `ca2d955` (pushed) ([[BI-35 Event Settings & Templates Backend Integration]], [[BI-30 Operator Panel Backend Integration]], [[BI-32 Tickets & Registration Backend Integration]], [[BI-33 Check-in Backend Integration]]) · *Dashboard*: the event's settings and modules; *Events*: `access`, the parts that can be off, `levelId`, the early-bird price; *Admin panel*: `GET /admin/waiting-on-staff`; the codes `E_EVENT_REGISTRATION_06`, `E_EVENT_MODULE_01`, `E_CHECK_IN_05`. Refresh with many sessions no longer answers 500; nothing changes for the client.
- 2026-12-28 · backend `main` `929242b` (pushed), the first round of the Dashboard ([[BI-29 Organizer Account & Team Backend Integration]], [[BI-30 Operator Panel Backend Integration]], [[BI-31 Event Setup & Publishing Backend Integration]], [[BI-32 Tickets & Registration Backend Integration]], [[BI-33 Check-in Backend Integration]], [[BI-34 Licences Backend Integration]]) · new *Dashboard* section; *Events*: the fixed registration form in place of the questions, orders with a simulated checkout; *Companies*: `licenceState` in place of `organizerStatus`, the organizer request removed; *Admin panel*: the new totals.
- 2026-12-03 · backend local `main` `60a52c3` (not pushed), the merge of `B-33/connection/event-tag-both-present` ([[BD-25 Post-Event Backend Delivery]], [[BI-28 Post-Event Backend Integration]], [[BI-16 Connections Backend Integration]]) · *Connections*: `eventId` on `POST /connections/requests` (since `b0a41db`) tags only when both are at the event; `source` on the sender's side never reads `EVENT`; `eventId` on `GET /connections/requests` with `incoming` only, a 400 with `sent`.
- 2026-12-03 · backend `main` `5ba81b1` (pushed), the merge of `BD-24/exhibitor/stand-team` ([[BD-24 Exhibitor Backend Delivery]], [[BI-27 Exhibitor Backend Integration]]) · *Companies*: `GET` / `PUT /businesses/:id/events/:eventId/team`; the card Ring invitation's accept puts the person on the team; leave ends stand places; `levelLabel` on the pass and `GET /events/:id/mode`; `E_BUSINESS_09`, `E_EXHIBITOR_02`, `E_EXHIBITOR_03`, `E_EXHIBITOR_04`
- 2026-12-03 · backend `main` `490c16c` (pushed), the merge of `BD-24/business/business-setup` ([[BD-24 Exhibitor Backend Delivery]], [[BI-27 Exhibitor Backend Integration]]) · *Companies*: `POST /businesses`, `PATCH /businesses/:id`, `POST /businesses/:id/finish`; `setup` and the owner's `DRAFT` on `GET /businesses/:id`; `E_BUSINESS_07`, `E_BUSINESS_08`
- 2026-12-01 · backend local `main` `01de38d` (not pushed; the reads since `a186503`, pushed with `ea0648f`; the free RSVP the merge of `events/F-22/free-rsvp-registration`, [[BD-22 Events Before Backend Delivery]], [[BD-21 Event Ring Auto-creation Backend Delivery]]) · new *Events* section: `GET /events`, `GET /events/:id`, `GET /events/:id/levels`, `GET /events/:id/questions`, `POST /events/:id/registrations` (five routes) with the `Idempotency-Key` header; new codes `E_EVENT_01`, `E_EVENT_02`, `E_EVENT_03`, `E_EVENT_05`; four enums; events leave *Not yet available* except the team booking, orders and the organizer's side. Flagged [[Frontend Contract]] (/frontend).
- 2026-12-01 · backend `main` `ea0648f` (pushed), the merge of `ring/F-16/admin-routes` ([[BD-16 Delegated Admins Backend Delivery]], [[BI-23 Delegated Admins Backend Integration]]) · *Rings*: five more endpoints, `GET /rings/managed` and the four `/rings/:ringId/admins` routes; `GET /rings/:id` answers a live admin too, with `myLevel`; `PATCH /rings/:id` by level; the codes `E_RING_ADMIN_01` (400), `_02` (400), `_03` (404), `_04` (409). *Ring members*: the roster is the owner's and a `MEMBER_MANAGER`'s only. Enums: the two levels on the wire, `FULL` never sent, `myAdminLevel` and `adminRights.level` on `GET /businesses/:id` included. Flagged [[Frontend Contract]] (/frontend).
- 2026-12-01 · backend local `main` `20c596c` (not pushed yet; the merge of `shared-rings/F-15/owned-business-status`, [[BD-15 Companies Backend Delivery]]) · *Companies*: `GET /businesses/mine` gains `meta.ownedBusinessStatus` and `meta.ownedBusinessName`, and fills `meta.ownedBusinessId` for a business that is not `ACTIVE` (S-29 P13). No route added.
- 2026-11-30 · backend `main` `5260b55`, the merge of `shared-rings/F-15/companies-api` ([[BD-15 Companies Backend Delivery]], [[BI-21 Companies Backend Integration]]) · a *Companies* section: four `/businesses` routes; `business` on the invitation and join-request rows now filled for every Ring of a company; the codes `E_BUSINESS_01` (404), `E_BUSINESS_02` (409), `E_BUSINESS_04` (409), `E_BUSINESS_05` (403), `E_BUSINESS_06` (409); two computed enums and `RING_ADMIN_LEVEL`. *Not yet available* names the business setup instead of businesses. Flagged [[Frontend Contract]] (/frontend).
- 2026-11-23 · backend `main` `ecd93c0`, the merge of `BD-20/pincast/pincast-routes` ([[BD-20 PinCast & Nearby Backend Delivery]], [[BI-20 PinCast & Nearby Backend Integration]]) · a *PinCast* section: eight `/pincasts` routes and `GET /views/pincast/:token` (nine more endpoints); `pincastToken` on `POST /connections/requests`, `GET /connections/relationship` and `POST /blocks`; the codes `E_PINCAST_01` (409), `E_PINCAST_02` (404), `E_PINCAST_03` (400), `E_PINCAST_04` (404). *Not yet available* no longer lists PinCast. Flagged [[Frontend Contract]] for the endpoint table, its count and the four codes (/frontend).
- 2026-11-23 · backend `main`, the merge of `BD-19/search/pin-name-search` `c5bc838` ([[BD-19 Discover Hub & Search Backend Delivery]]) · a *Search* section: `GET /search/pin-names` (one more endpoint), `findableByPinName` on `GET` / `PATCH /users/me`, the codes `E_SEARCH_01` (400) and `E_SEARCH_02` (429); "no user search" in *Account* replaced. Flagged [[Frontend Contract]] for the endpoint table, its count and the two codes (/frontend).
- 2026-11-05 · backend `main` `12172c6` ([[BD-11 Rings Backend Delivery]]) · Rings table: `GET /rings/shared-with-me` lists people (new shape, no filters), `GET /rings/shared-with-me/count` listed, `POST /rings/:id/copy` added (one more endpoint), the D-04 settings on create and edit, 409 `E_RING_09` on a temporary default. Flagged [[Frontend Contract]] for the endpoint table, its count and the new code (/frontend).

- 2026-11-05 · flagged [[Frontend Contract]]: new endpoints on backend main @ 80e7fa2: GET /files (the library, with usedBy) and the public GET /files/content/:token behind every signed link; url on files, avatarUrl and attachments[].url on the projection and the view (D-16). The F-04 row and the endpoint count (48) need updating (/frontend)
- 2026-11-08 · backend `main` `e483d49` ([[BD-11 Rings Backend Delivery]]) · *Errors*: booleans are `true` / `false` only, anything else 400 ([[B-11 Projection switches read any string as true]], [[B-13 The string false is read as true on Ring filters and settings]]); `null` on a `PATCH` only where it clears ([[B-12 Null on a link or custom field's required field answers 500]], [[B-14 PATCH a Ring with null on a required field answers 500]]). Rings table: disposition only on a lapsed temporary Ring, 409 `E_RING_10` (new, [[B-15 Disposition runs on a permanent Ring, the default included]]).
- 2026-11-08 · backend `main` `1c460b0` ([[BD-17 Ring Invitations & Join Backend Delivery]]) · new section *Joining a ring*: 17 routes for invitations, join codes (and the join QR `socialpin://join/<code>`) and join requests; `ringName` / `memberCount` on Shared with me now filled for a ring joined knowingly; `origin` on the members rows; four enums. New codes `E_RING_INVITATION_01`–`07`, `E_RING_JOIN_CODE_01`–`06`, `E_RING_JOIN_REQUEST_01`–`02` (not on the body until Error Contract). [[Frontend Contract]] already flagged from BD-17
- 2026-11-09 · backend `main` `d8267d3` ([[BD-12 View As & Pin Views Backend Delivery]], [[D-15 Several Rings per connection, remove or disconnect]]) · *Perspectives*: they come in the order the viewer was put in the person's Rings, View 1 = `GET /views/pin` = the Shared with me row; your own start with your default Ring. No shape changed.
- 2026-11-09 · backend local `main` `ebdca36` (not pushed yet; [[BD-14 Connections Backend Delivery]], [[D-10 Connect sends what the requester already has]], [[D-25 A deleted account's connections, requests and blocks end silently]]) · new section *Connections*: the 13 routes F-14 shipped on `1c460b0`, now with `qrToken` on send, block and relationship (the badge resolve's 404, floor and 429). `DELETE /users/me` ends the account's connections, requests and blocks. *Not yet available* no longer lists connections or Connect by scanned code. No new error code.
- 2026-11-09 · flagged [[Frontend Contract]]: the Frontend API Guide now has a Connections section: 13 routes on backend main (F-14, 1c460b0), with qrToken on POST /connections/requests, POST /blocks and GET /connections/relationship since ebdca36 (local, not pushed yet); DELETE /users/me ends the account's connections, requests and blocks (D-25). The endpoint count and 'not yet available: connections' are out of date (/frontend)
- 2026-11-09 · backend `main` `14c6916` ([[BD-17 Ring Invitations & Join Backend Delivery]], S-33 S10, S11) · *Joining a ring*: `GET` / `PUT /rings/:ringId/my-card`, `POST /rings/:ringId/leave`, `GET /rings/:ringId/colleagues` (four routes); Shared with me rows gain `myCardRingId` / `myCardRingName`. New code `E_RING_MEMBER_05`. Flagged [[Frontend Contract]] (/frontend).
- 2026-12-21 · backend local `main` `b9cdcfa` (not pushed; [[BD-18 Badge & QR Backend Delivery]], [[BD-14 Connections Backend Delivery]]) · *Badge*: codes live 60 s (was 24 h), `autoAccept` on the issue and `PATCH /rings/:ringId/qr`, three static codes (`GET` / `POST` / `PATCH /qr/static`, `E_BADGE_02`, `E_BADGE_03`), 10 minutes of grace after a scan, Connect answering `ACCEPTED` on auto-accept, `GET /q/:token` and the app-link files; *Views*: `expiresAt` null for a static code; *Connections*: accept takes `rings[]` or `ringIds[]` (or `ringId`), all or none, and answers `memberships[]`
- 2026-12-21 · backend local `main` `5e40fab` (not pushed; [[BD-18 Badge & QR Backend Delivery]], [[BD-14 Connections Backend Delivery]]) · B-35: the badge and static-code switches take booleans only (the *Booleans* rule above now holds there too); B-36: relationship and block by Pin name answer whoever `/views/pin` opens the card for. *Error shape* corrected: `errorCode` has been on the body since `70068f3` (2026-11-11); the "not on the wire" paragraph was out of date
- 2026-12-21 · backend local `main` `312cff2` (not pushed; [[BD-11 Rings Backend Delivery]], [[BD-10 Ring Projection Backend Delivery]], [[BD-08 Ring Access Engine Backend Delivery]], [[BD-19 Discover Hub & Search Backend Delivery]], [[BD-12 View As & Pin Views Backend Delivery]]) · *Rings*: the default Ring named "Core", `meta.ringLimit` and 409 `E_RING_12` on create and copy, `userId` and `inMyRings` on Shared with me; *Ring projection*: `primaryAction` (400 `E_RING_PROFILE_07`); *Views*: `primaryAction` on every view, a stranger's Core Ring on `/views/pin`; *Account*: `coreRingOpenToStrangers`; *Search*: `canOpenCard` for a stranger with the switch on
