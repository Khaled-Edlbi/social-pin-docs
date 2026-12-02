---
id: QF-11
type: qa-frontend
module: shared-rings
feature: delegated-admins
status: draft
scope: feature
screens: [s15, s16, s22, s24, s73]
depends: ["FD-30 Delegated Admins Frontend Delivery"]
affects: []
related: ["S-31 Delegated Admins Story", "FR-16 Delegated Admins Frontend Requirements", "BI-23 Delegated Admins Backend Integration", "QF-10 Companies QA Frontend", "FR-24 Exhibitor Frontend Requirements", "GET /rings/:ringId/admins", "POST /rings/:ringId/admins", "PATCH /rings/:ringId/admins/:userId", "DELETE /rings/:ringId/admins/:userId", "GET /rings/managed", "E_RING_05", "E_FILE_04"]
pending: []
unmet: []
created: 2026-12-02
updated: 2026-12-02
tags: [qa-frontend, qa-frontend/draft, module/shared-rings, layer/qa]
---

# 🧪 Delegated Admins · QA Frontend

**Feature:** [[F-16 Delegated Admins]] · **Verifies:** [[FD-30 Delegated Admins Frontend Delivery]] against [[S-31 Delegated Admins Story]] · **Build:** `social_pin` `main` `f45ecbc` · **Verdict:** Draft (not run)

Expected behaviour of the screens, as artefacts: journeys, states and copy to check a build against, **not test code**. `status: passing` or `failing` after a run. A failing row is either a story part the delivery doesn't fulfil (`unmet`, the story shows ✕) or a bug filed against [[FD-30 Delegated Admins Frontend Delivery|FD-30]] (`pending`).

**On the development server:** admins exist only on a **company Ring**, and nothing creates a business, so no company Ring, until [[F-24 Exhibitor]]'s setup ([[FR-24 Exhibitor Frontend Requirements|FR-24]]). Every row that needs a company Ring is **⏸ F-24** in the *Dev* column: it can run against fakes (`ring_admins_test.dart`, `managed_ring_test.dart`, `managed_ring_screen_test.dart`, `admin_shows_test.dart`, `ring_people_view_test.dart`) but not on the development server. Only the **✅ dev** rows run there today.

**Accounts a run needs** (once F-24 is built): **O** owns a company Ring *R* with members **A** and **B**; **A** made "Can also manage who's in it" (`MEMBER_MANAGER`), **B** "Can edit what the Ring shows" (`CONTENT_MANAGER`); **C** a member of *R* who isn't an admin.

## Scope

s15 the People tab: the owner's ADMINS and the People tab as an admin; s16 *Rings you manage*; s22 the managed Ring (Edit Ring as an admin) by level; s24 *What this Ring shows* as an admin; "Your role on this Ring has changed"; s73 opening a Ring by level (with [[QF-10 Companies QA Frontend|QF-10]] F24). Not in scope: the notification on appointment (S9, not built, [[S-96 Notifications Story|S-96]]).

## Journeys

| # | Story | Steps | Expected | Dev | Checked |
|---|---|---|---|---|---|
| F1 | S1, A1 | Any account opens the People tab of a **personal** Ring they own | No ADMINS section | ✅ dev | ⬜ |
| F2 | S1, A3 | **O** opens *R*'s People tab | ADMINS: the admins A to Z with name (or Pin name, or "Someone") and level in words; **O** isn't a row | ⏸ F-24 | ⬜ |
| F3 | S2 | *R* with no admins | "Only you run this Ring." and **+ Add admin** | ⏸ F-24 | ⬜ |
| F4 | S2, A2 | **O** taps *+ Add admin* | "Make an admin of {Ring}" / "Only members of this Ring can be admins."; current members who aren't admins only (**C**, not **A** or **B**); read fresh each time it opens | ⏸ F-24 | ⬜ |
| F5 | S2 | Type part of a name or Pin name | After a pause, the server's matches; "No member matches that." when none; a slower earlier answer never replaces a newer one | ⏸ F-24 | ⬜ |
| F6 | S2 | Every member is an admin / the roster fails | "Every member is an admin already, or there are no members yet." / "Couldn't load the members." | ⏸ F-24 | ⬜ |
| F7 | S2, A3 | Pick **C** | "What can {name} do in {Ring}?" with "Can edit what the Ring shows" / "Name, colour, icon, dates, and what the Ring shows." and "Can also manage who's in it" / "All of that, plus its members, codes, invitations, requests and joining settings." | ⏸ F-24 | ⬜ |
| F8 | S2, A8 | Choose a level | Saved at once, not optimistic: the row's buttons wait, then "{name} is an admin of {Ring} now." and the row appears | ⏸ F-24 | ⬜ |
| F9 | S2 | **C** left *R* while the picker was open | "Can't add this person" (`E_RING_ADMIN_02`) | ⏸ F-24 | ⬜ |
| F10 | S2 | **C** was made an admin from another device meanwhile | No error; the list is read again (409 `E_RING_ADMIN_04`) | ⏸ F-24 | ⬜ |
| F11 | S3 | **O** taps **B**'s row, picks the other level | Saved at once; the row shows the new level; nobody is told | ⏸ F-24 | ⬜ |
| F12 | S4 | **O** taps *Remove as admin* on **B** | "Remove {name} as admin?" / "{name} stays a member of {Ring}, but can't change it any more."; confirm → the row goes; **B** is still in the roster | ⏸ F-24 | ⬜ |
| F13 | S3, S4 | The admin was removed from another device meanwhile | No error; the list is read again (404 `E_RING_ADMIN_03`) | ⏸ F-24 | ⬜ |
| F14 | S3, S4 | A change fails (offline) | "Couldn't save. Try again."; the row as it was | ⏸ F-24 | ⬜ |
| F15 | S5, A5 | An account that runs no Ring opens My Rings | No RINGS YOU MANAGE section | ✅ dev | ⬜ |
| F16 | S5 | **A** opens My Rings | RINGS YOU MANAGE below my Rings: *R* by name, its colour, "{owner}'s Ring · Can also manage who's in it"; tap → the managed Ring | ⏸ F-24 | ⬜ |
| F17 | S5, D-14 | **A** opens Shared with me | *R* isn't listed as a Ring there; **O** shows only as a person | ⏸ F-24 | ⬜ |
| F18 | S6, A4 | **B** opens the managed *R* | Name, colour and icon, dates; *What this Ring shows*; "{n} people · only its owner and admins who manage people see who they are."; no joining settings, no People | ⏸ F-24 | ⬜ |
| F19 | S6, S7, A4 | **A** opens the managed *R* | All of F18's fields, plus WHO CAN ASK TO JOIN (who can request, approve each one, members can invite) and PEOPLE (roster, add people, waiting, invited, join codes and QR) | ⏸ F-24 | ⬜ |
| F20 | S6, D-46, D-47 | **A** and **B** look for owner-only controls | **Absent** (not disabled): *Who it's for*, the two privacy settings, parent Ring, profile, temporary, default, delete, ADMINS | ⏸ F-24 | ⬜ |
| F21 | S6 | **A** on PEOPLE | No ADMINS, no *Move to another Ring*, no disconnecting, no privacy note | ⏸ F-24 | ⬜ |
| F22 | S6 | Change the name and *Save* | "Saving…", then "Saved."; only what changed is sent; *Save* with nothing changed does nothing | ⏸ F-24 | ⬜ |
| F23 | S6 | *R* past its end date | **A** and **B** still edit it | ⏸ F-24 | ⬜ |
| F24 | S6 | **B** opens *What this Ring shows* (s24) | "Switch what its members see"; each field, email, phone, link and block on or off, each saved on its own; "Switch things on or off here. Only {owner} can change or delete them."; no edit or delete of a link or field | ⏸ F-24 | ⬜ |
| F25 | S6 | **B** attaches a file / removes one | Picked, uploaded as **B**'s own, attached / removed | ⏸ F-24 | ⬜ |
| F26 | S6 | **B** taps *Change photo* | "Use a photo you upload yourself."; a photo **B** uploads is set; a refused file: "That file can't be used. Try another." | ⏸ F-24 | ⬜ |
| F27 | S6, S8 | **O** lowers **A** to "Can edit what the Ring shows" while **A** has the managed Ring open; **A** saves | "Your role on this Ring has changed", **once**; the screen reloads without joining settings and PEOPLE | ⏸ F-24 | ⬜ |
| F28 | S6 | Same, while **A** is on the People tab and acts there | The same message once, then the managed Ring as it is now | ⏸ F-24 | ⬜ |
| F29 | S6 | Same, while **A** is in the join codes screen or the invite sheet | The message shows **only on return to the People tab** (FD-30 deviation, not a failure) | ⏸ F-24 | ⬜ |
| F30 | S8, A6 | **O** removes **B** as admin while **B** has the managed Ring open; **B** acts | A 403 → the message; then "You don't run this Ring any more." and back to My Rings; *R* gone from RINGS YOU MANAGE | ⏸ F-24 | ⬜ |
| F31 | S8, A6 | **A** leaves *R*, or leaves the company | *R* leaves RINGS YOU MANAGE on the next read, no message | ⏸ F-24 | ⬜ |
| F32 | S8, D-49 | **A**'s membership window ends, then **O** renews it | *R* leaves RINGS YOU MANAGE; after the renewal it comes back at the same level | ⏸ F-24 | ⬜ |
| F33 | S5 | On s73 (company detail), **A** / **B** / **C** taps *R* | The managed Ring / **the card (s14)** / the card — **B** getting the card is FD-30's recorded deviation, not a failure | ⏸ F-24 | ⬜ |
| F34 | S5 | **O** on s73 taps *R* | **O**'s own Ring screen with ADMINS on its People tab | ⏸ F-24 | ⬜ |
| F35 | S9 | **C** is made an admin | No notification (not built, S-96); *R* appears in RINGS YOU MANAGE on the next read | ⏸ F-24 | ⬜ |
| F36 | S6 | **A** opens a managed Ring that turns out to be their own | The owner's screen opens instead | ⏸ F-24 | ⬜ |

## Screen states

| Screen | State | Expected rendering |
|---|---|---|
| [[Screen Index#s15\|s15]] ADMINS | owner of a company Ring / anyone else | shown / absent |
| s15 ADMINS | loading / failed / empty / admins | loading / "Couldn't load the admins." / "Only you run this Ring." / rows A to Z |
| s15 picker | members / searching / none match / none left / failed | rows / waits / "No member matches that." / "Every member is an admin already…" / "Couldn't load the members." |
| s15 | a row saving | its buttons wait; nothing moves until the answer |
| [[Screen Index#s16\|s16]] | none / some / read failed | section hidden / RINGS YOU MANAGE / what was shown stays |
| [[Screen Index#s22\|s22]] managed | `CONTENT_MANAGER` / `MEMBER_MANAGER` | F18 / F19 |
| s22 managed | saving / saved / role changed / gone | "Saving…" / "Saved." / "Your role on this Ring has changed" / "You don't run this Ring any more." |
| [[Screen Index#s24\|s24]] as admin | loaded / an item saving / nothing yet | switches / that item waits / "Nothing here yet." |

## Flow diagram

```mermaid
flowchart LR
  s16["s16 My Rings · RINGS YOU MANAGE"] --> man["s22 managed Ring"]
  s73["s73 Company detail"] -->|MEMBER_MANAGER| man
  s73 -->|CONTENT_MANAGER, member| s14["s14 card"]
  man -->|both levels| s24["s24 What this Ring shows"]
  man -->|MEMBER_MANAGER| ppl["s15 People, as admin"]
  own["s15 People, owner of a company Ring"] --> adm["ADMINS"]
  adm -->|+ Add admin| pick["picker: members"] --> lvl["level sheet"] --> adm
  adm -->|row| lvl
  adm -->|Remove as admin| adm
  man -->|403| rc["Your role on this Ring has changed"] --> man
  man -->|404| s16
```

## Error copy

| ErrorCode | Where | Copy shown | Dev |
|---|---|---|---|
| 403 `E_RING_05` | s22 *Save*, s24 changes, s15 as admin | "Your role on this Ring has changed", once; read again | ⏸ F-24 |
| 404 | s22, s24 | "You don't run this Ring any more."; back to My Rings | ⏸ F-24 |
| `E_RING_ADMIN_02` | *Add* | "Can't add this person" | ⏸ F-24 |
| `E_RING_ADMIN_04` | *Add* | none; the list is read again | ⏸ F-24 |
| `E_RING_ADMIN_03` | change, remove | none; the list is read again | ⏸ F-24 |
| other, offline | ADMINS writes | "Couldn't save. Try again." | ⏸ F-24 |
| other | s22 *Save* | "Couldn't save. Try again." | ⏸ F-24 |
| `E_FILE_04`, a refused file | s24 photo, files | "That file can't be used. Try another." | ⏸ F-24 |

## Verdict

- Run on: — · build: `social_pin` `main` `f45ecbc` (not pushed to the remote at the time of writing) · result: — · failing rows: — · story parts unmet: — · bugs: —
- Runnable on the development server today: F1 and F15 only. Everything else needs a company Ring, so it waits on F-24's setup creating a business.
- Known deviations, recorded in [[FD-30 Delegated Admins Frontend Delivery|FD-30]], not counted as failures: F29 (the message on return only), F33 (a `CONTENT_MANAGER` gets the card on s73), F35 (no notification, S-96).

## Log

- 2026-12-02 · `docs/qa/M-03-shared-rings/F-15-companies/QF-10-QF-11-f45ecbc` · written from [[S-31 Delegated Admins Story]] and [[FD-30 Delegated Admins Frontend Delivery]] for `social_pin` `main` `f45ecbc`: 36 journeys with the accounts they need, screen states, flow, error copy; rows needing a company Ring marked ⏸ F-24. `draft` until a run.
