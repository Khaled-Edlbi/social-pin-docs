---
id: FD-30
type: frontend-delivery
module: shared-rings
feature: delegated-admins
status: done
scope: feature
deployedTo: []
screens: [s15, s16, s22, s24, s73]
depends: ["BI-23 Delegated Admins Backend Integration"]
affects: []
related: ["S-31 Delegated Admins Story", "FR-16 Delegated Admins Frontend Requirements", "BD-16 Delegated Admins Backend Delivery", "FD-20 Companies Frontend Delivery", "FD-15 Ring Invitations & Join Frontend Delivery", "S-96 Notifications Story", "D-14 Shared with me lists people, never the Ring", "D-18 Ring names shown when joined knowingly", "D-46 Parent Ring, profile and temporary stay the owner's", "D-47 Every admin reads the joining settings, the owner the rest", "D-48 Every admin of a Ring sees its member count", "D-49 A lapsed membership suspends admin rights until it is renewed", "D-50 FULL stays unused until a later part adds levels"]
pending: ["[[S-96 Notifications Story]]: the notification on being made an admin (S-31 S9)", "[[FR-24 Exhibitor Frontend Requirements]]: Patrol cases on the development API once F-24's setup can create a company Ring"]
created: 2026-12-02
updated: 2026-12-02
tags: [frontend-delivery, frontend-delivery/done, module/shared-rings, layer/frontend]
---

# 🟡 Delegated Admins · Frontend Delivery

**Feature:** [[F-16 Delegated Admins]] · **Status:** Done 2026-12-02, Partial (two pending items: the S9 notification, S-96; Patrol cases, F-24) · **Built from:** [[BI-23 Delegated Admins Backend Integration]] · **Against:** [[S-31 Delegated Admins Story]] · **Requirements:** [[FR-16 Delegated Admins Frontend Requirements]] · **QA:** [[QF-11 Delegated Admins QA Frontend]]

What the client has for delegated admins on `social_pin` `main` at `f45ecbc`, built against [[BI-23 Delegated Admins Backend Integration|BI-23]] in `eba681e` (the admin routes, ADMINS on the People tab, *Rings you manage*, the managed Ring screen, *What this Ring shows* as an admin, s73 opening a Ring by level) and `f45ecbc` (the *Add admin* picker reading and searching the roster itself, the Pin name on admin rows, the role-changed message on the People tab, the tests). The two levels read **"Can edit what the Ring shows"** (`CONTENT_MANAGER`) and **"Can also manage who's in it"** (`MEMBER_MANAGER`); a stored `FULL` never reaches the app, and the client reads anything unknown as the first (D-50).

## Screens shipped

| Screen | State | Note |
|---|---|---|
| [[Screen Index#s15\|s15]] People tab · **ADMINS** (the owner of a company Ring) | ✅ | S-31 S1–S4. The admins A to Z, each with their name (else their Pin name, else "Someone") and level; the owner isn't a row; empty: "Only you run this Ring." **+ Add admin** → "Make an admin of {Ring}" / "Only members of this Ring can be admins.": the picker **reads the roster itself each time it opens** and **searches it on the server** ("Search by name or Pin name", sent once the typing pauses; an answer a newer search overtook is dropped); current members who aren't admins only; "No member matches that.", "Every member is an admin already, or there are no members yet.", "Couldn't load the members.". Then "What can {name} do in {Ring}?" with the two levels and their lines ("Name, colour, icon, dates, and what the Ring shows." / "All of that, plus its members, codes, invitations, requests and joining settings."). A row's level changes from the same sheet; **Remove as admin**: "Remove {name} as admin?" / "{name} stays a member of {Ring}, but can't change it any more.". **Each change is saved at once** and shown from the server's answer (not optimistic); the row's buttons wait; "{name} is an admin of {Ring} now."; already done elsewhere (409 `E_RING_ADMIN_04`, 404 `E_RING_ADMIN_03`): the list is read again, no error; `E_RING_ADMIN_02`: "Can't add this person"; else "Couldn't save. Try again." |
| [[Screen Index#s16\|s16]] My Rings · **RINGS YOU MANAGE** | ✅ | S-31 S5. Below my own Rings, only when I run at least one, from `GET /rings/managed` only (never guessed from Shared with me, D-14): each by name (always known, D-18), colour, "{owner}'s Ring · {level}". Read when My Rings opens; a failure keeps what's shown; a Ring whose rights ended or paused leaves on the next read and comes back when they resume (D-49), with no message. A row opens the managed Ring. |
| [[Screen Index#s22\|s22]] **Edit Ring as an admin** (the managed Ring) | ✅ | S-31 S6, S7. Read with `GET /rings/:id` and its `myLevel`; header "{owner}'s Ring · {level}". **Both levels:** name, colour and icon, dates, and *What this Ring shows* (s24). **"Can also manage who's in it"** also: WHO CAN ASK TO JOIN (who can request, approve each one, members can invite others) and **PEOPLE**, the People tab as an admin (roster, add people, waiting, invited, join codes and QR; no ADMINS, no moving to another Ring, no disconnecting, no privacy note). **"Can edit what the Ring shows"** sees the count only: "{n} people · only its owner and admins who manage people see who they are." (D-48). **Absent at any level** (not disabled): *Who it's for*, the two privacy settings, the parent Ring, the profile, temporary, default, delete, ADMINS (D-46, D-47). *Save* sends only what changed and only what my level may change; "Saving…", "Saved.". A 404: "You don't run this Ring any more." and back to My Rings; my own Ring: the owner's screen opens instead. |
| [[Screen Index#s24\|s24]] **What this Ring shows**, as an admin | ✅ | S-31 S6. "Switch what its members see": headline, role, company, location, email, phone, each link and info block **on or off**; files attached (picked, checked, uploaded as mine, attached) or removed; **Change photo** with "Use a photo you upload yourself." (another's is 400 `E_FILE_04`; a file the API refuses: "That file can't be used. Try another."). Never edits or deletes a link or a field: "Switch things on or off here. Only {owner} can change or delete them." Each change is its own call, applied from the server's answer. A 404 leaves the screen. |
| **"Your role on this Ring has changed"** | ✅ | S-31 S6. A 403 on *Save* (s22), on a change on s24, or on a read or write on the People tab as an admin: said **once**, then the Ring and *Rings you manage* are read again and the screen shows what my level allows now (or leaves, when none is left). |
| [[Screen Index#s73\|s73]] Company detail · a company Ring | 🟡 | S-31 S5. A Ring row opens: the owner's own Ring for the owner; **the managed Ring for a `MEMBER_MANAGER`**; **the card (s14) for a `CONTENT_MANAGER`** and for a member (deviation below). |

## Calls made

| Endpoint | Where | Notes (retries, cache keys, optimistic updates) |
|---|---|---|
| `GET /rings/:ringId/admins` | s15 ADMINS | The owner only; every page; read on open and after each change. |
| `POST /rings/:ringId/admins { userId, level }` | s15 *Add admin* | Not optimistic; the row appears from the answer. 409 `E_RING_ADMIN_04`: read again. `E_RING_ADMIN_02`: "Can't add this person". |
| `PATCH /rings/:ringId/admins/:userId { level }` | s15 | Not optimistic. 404 `E_RING_ADMIN_03`: read again. |
| `DELETE /rings/:ringId/admins/:userId` | s15 | After the confirmation; not optimistic; the person stays a member. 404 `E_RING_ADMIN_03`: read again. |
| `GET /rings/:ringId/members?name=` | s15 *Add admin* picker | Read each time the picker opens, searched on the server after a typing pause; only `ACTIVE` members who aren't admins; a stale answer is dropped. |
| `GET /rings/managed` | s16 | Every page; `myLevel`, owner's name, colour; read when My Rings opens and after a role change. |
| `GET /rings/:id`, `PATCH /rings/:id` | s22 | The admin read with `myLevel`; *Save* sends only the changed fields my level allows. 403: role changed; 404: gone. |
| `GET` / `PATCH /rings/:ringId/projection`, its links, info blocks and attachments; `POST /files` | s24 | Switches only, a photo and files I upload; each call applied from the answer. 403: role changed; 404: gone. |
| The People tab's calls (members, waiting, invitations, join codes) | s22 PEOPLE, `MEMBER_MANAGER` | As the owner's ([[FD-15 Ring Invitations & Join Frontend Delivery\|FD-15]] and the Ring Members notes); a 403 says the role changed. |
| `GET /businesses/:id` → `rings[].myAdminLevel` | s73 | Which screen a Ring row opens ([[FD-20 Companies Frontend Delivery\|FD-20]]); **the roster is never called to learn a role** (BI-23). |

## State kept on the client

- Under `lib/src/features/rings/`: `RingsEndPoints` (admins, admin, managed), `RingAdminsRemoteDataSource` and repo, `ring_admin.dart` (`RingAdminLevel`, `RingAdmin`, `ManagedRing`, `RingAdminErrorCode` with `E_RING_ADMIN_01` to `04`), the use cases.
- `RingAdminsController` (s15): the admins, the picker's candidates and search (`candidatesCubit`), the row being saved.
- `ManagedRingsController` (s16): the Rings I run; empty until read, and kept on a failed read.
- `ManagedRingController` (s22): the Ring with my level, the edits, gone / my own Ring, and the role-changed guard so it's said once.
- `AdminShowsController` (s24): the projection, the item being saved, gone.
- Nothing is cached across visits.

## Deviations from the story or the integration note

- **On Company detail (s73), only a `MEMBER_MANAGER` opens the managed Ring; a `CONTENT_MANAGER` gets the Ring's card.** S-31 S5 has every admin's Rings open the Ring's page with *Edit*. A `CONTENT_MANAGER` still reaches Edit Ring from *Rings you manage* on s16.
- **A refusal inside the join codes screen or the invite sheet** (a 403 there) **shows "Your role on this Ring has changed" only on return to the People tab**, not where it happened.
- **No notification on being made an admin** (S-31 S9): notifications aren't built ([[S-96 Notifications Story]]); the Ring simply appears in *Rings you manage*.

## Not done yet

- The notification "{owner} made you an admin of {Ring}" → [[S-31 Delegated Admins Story|S-31 S9]], [[S-96 Notifications Story]].
- Patrol cases on the development API: no company Ring can exist there until F-24's setup creates a company ([[FR-24 Exhibitor Frontend Requirements|FR-24]]).

## Tests

- `test/features/rings/ring_admins_test.dart` (15), `managed_ring_test.dart` (17), `managed_ring_screen_test.dart` (2), `admin_shows_test.dart` (9), `test/features/ring_detail/ring_people_view_test.dart` (16): widget and unit tests against fakes, at `f45ecbc`.
- **No Patrol cases**: no company Ring can exist on the development server until F-24.

## Log

- 2026-12-02 · `main` @ `eba681e`, `f45ecbc` (social_pin) · S-31 S1–S8 · written from the code: ADMINS on the People tab for a company Ring's owner (add, change, remove, each saved at once; the picker reading and searching the roster itself), *Rings you manage* on My Rings, the managed Ring (Edit Ring as an admin) by level, *What this Ring shows* as an admin, "Your role on this Ring has changed" on a 403; deviations (s73 opens the managed Ring only for a `MEMBER_MANAGER`; the role message from the join codes screen or the invite sheet only on return to the People tab; no notification, S-96). Tests listed; no Patrol cases until F-24. Status `todo` for Omar Fostok's review.
- 2026-12-02 · set `done` on Omar Fostok's word, with two `pending` items (Partial): the notification on being made an admin ([[S-96 Notifications Story|S-96]], S-31 S9); Patrol cases once F-24's setup can create a company Ring ([[FR-24 Exhibitor Frontend Requirements|FR-24]]).
