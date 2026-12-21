---
id: QB-13
type: qa-backend
module: identity
feature: ring-projection
status: passing
scope: feature
screens: [s14, s20, s23, s24, s25, s28, s29, s30, s36, s37, s68]
depends: ["BD-10 Ring Projection Backend Delivery", "BI-07 Ring Projection Backend Integration"]
affects: ["S-17 Ring Projection Story"]
related: ["S-17 Ring Projection Story", "BD-10 Ring Projection Backend Delivery", "BI-07 Ring Projection Backend Integration", "FR-10 Ring Projection Frontend Requirements", "D-03 Links entered once, switched on or off per Ring", "D-05 Inherit per field, copy without members", "D-02 One main profile every Ring starts from", "BI-04 Profiles & Pin Name Backend Integration", "D-16 Files load from signed links that expire in 15 minutes", "BI-03 Files Upload Backend Integration", "BI-09 View As & Pin Views Backend Integration", "S-87 Error Contract Story", "B-11 Projection switches read any string as true", "B-12 Null on a link or custom field's required field answers 500", "D-56 The main button uses a contact detail on its Ring", "POST /rings/:id/copy", "GET /views/pin/:pinName", "GET /views/qr/:token", "GET /rings/:ringId/projection", "PATCH /rings/:ringId/projection", "POST /rings/:ringId/projection/links", "PATCH /rings/:ringId/projection/links/:linkId", "POST /rings/:ringId/projection/attachments", "DELETE /rings/:ringId/projection/attachments/:attachmentId", "GET /views/ring/:ringId", "GET /files/content/:token", "POST /files", E_RING_05, E_RING_02, E_PROFILE_01, E_FILE_04]
pending: []
unmet: []
created: 2026-11-05
updated: 2026-12-21
tags: [qa-backend, qa-backend/passing, module/identity, layer/qa]
---

# 🧪 Ring Projection · QA Backend

**Feature:** [[F-10 Ring Projection]] · **Verifies:** [[BD-10 Ring Projection Backend Delivery]] against [[S-17 Ring Projection Story]] and [[FR-10 Ring Projection Frontend Requirements]], through the contract in [[BI-07 Ring Projection Backend Integration]] · **Verdict:** Passing on backend local `main @ 312cff2`, 2026-12-21, S12 (B147–B154) added; passing on `main @ cb95a39`, 2026-11-08, S10 included (passing on `e483d49` the same day; failing on `12172c6`, 2026-11-05: [[B-11 Projection switches read any string as true]] and [[B-12 Null on a link or custom field's required field answers 500]], both fixed)

Expected behaviour of the API, as artefacts a person can check a build against: tables and diagrams, **not test code** (the specs live in the backend repo). `status: passing` or `failing` after a run; the verdict tells the PM whether the story can be fulfilled (passing with nothing pending or unmet). A failing row is one of two things: a story part the delivery does not fulfil (not built, or built other than the story says) goes in `unmet` and turns the story's badge ✕; a bug (built as asked, but it breaks) is filed against the Backend Integration and goes in `pending`, and leaves the story alone.

## Scope

**Covered:** the owner's projection on [[S-17 Ring Projection Story|S1–S7]], [[S-17 Ring Projection Story|S9]] and [[S-17 Ring Projection Story|S10]] as [[BI-07 Ring Projection Backend Integration]] describes it on `main`: the read, `PATCH` of the surface (nickname, bio, `displayName`, `avatarFileId`, `themeConfig`, the five `show*`) and its limits; links and custom fields as **library items switched on per Ring** (S9, [[D-03 Links entered once, switched on or off per Ring]]); the five link types added by D-03 and per-type value validation (S5); attachments; the main-profile fields per field and per Ring (S10, [[D-02 One main profile every Ring starts from]], [[D-05 Inherit per field, copy without members]]): headline, role, company and location each off, following the main profile or this Ring's own, bio and photo following or own, the defaults, a main-profile change, the copy of a Ring; the signed `avatarUrl` and `attachments[].url` ([[D-16 Files load from signed links that expire in 15 minutes]]); who may do what (owner, `CONTENT_MANAGER` delegated admin, `MEMBER_MANAGER` admin, member, stranger); and the error codes. Every write is checked from the viewer's side too, through `GET /views/ring/:ringId` as a member of each Ring, so a switch on one Ring is shown not to leak to the other.

**Not covered:** widgets have no routes ([[F-13 Widgets]]). The viewer's own 404 bodies and pin lookups are [[BI-09 View As & Pin Views Backend Integration]]'s.

**The cast** (seed data plus three accounts made through sign-up for the run):

| Who | Is | Used as |
|---|---|---|
| Sara (`SaraAz`) | owner of **A** "E-commerce Clients", **B** "Family", her default "My Ring", and **F**, a Ring made during the run | the owner |
| Omar (`OmarK`) | member of A; owner of his own Ring; `MEMBER_MANAGER` admin of B | the member of A, another account's library, an admin too low to edit |
| GulfExpo | member of B | the member of B: checks that A's switches never reach B |
| QA Delegate | `CONTENT_MANAGER` admin of A | the delegated admin |
| QA Stranger | in no Ring of Sara's | the stranger |
| QA Orphan | owner of a Ring whose profile is gone | the `E_PROFILE_01` case |

No route appoints a Ring admin yet, so the two admin rows were written into the test database before the run; the Ring with no profile (B111) was prepared the same way. Sara's main profile was given a nickname ("Sari"), a gender, a marital status and a main photo through `PATCH /profiles/:id`, so the fallbacks and the sensitive fields have values to show.

**Error bodies.** Bodies are the API's `{ statusCode, message, error, path, timestamp }`; `ErrorCode` is not on the wire until [[S-87 Error Contract Story|Error Contract · S4–S8]], so the code column names what the contract promises, and the message identifies it.

## Expected behaviour

✅ as expected · 🔴 differs · ⬜ not run. "View A" / "view B" is `GET /views/ring/:ringId` as the member of that Ring.

### 1 · Reading the projection (S1)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B1 | Ring A | the owner `GET /rings/:ringId/projection` | 200, the owner entity: `id`, `ringId`, `profileId`, `displayName`, `nickname`, `bio`, `avatarFileId`, `avatarUrl`, `themeConfig`, the five sensitive `show*`, S10's `headline`, `role`, `company`, `location`, `showHeadline`, `showRole`, `showCompany`, `showLocation`, `headlineMode`, `roleMode`, `companyMode`, `locationMode`, `bioMode`, `photoMode`, `links[]`, `infoBlocks[]`, `widgets[]`, `attachments[]`, `createdAt`, `updatedAt`, nothing else | ✅ |
| B2 | Sara's library holds 5 links; A has rows for 3 of them (Telegram off) | the owner reads A | all 5 listed: A's rows first by A's order (WhatsApp Business on, LinkedIn on, Telegram off), then the 2 A never placed, `isVisible: false`, `sortOrder: 0` ("N of M on") | ✅ |
| B3 | — | the owner reads A | each `links[]` entry is exactly `{ id, type, label, value, sortOrder, isVisible }` | ✅ |
| B4 | the seeded LinkedIn, on in A, not on in B | the owner reads A and B | the same `id` in both (the library id); on in A, off in B | ✅ |
| B5 | a Ring just made with `POST /rings` | the owner reads it | 200, projection created on first access: the five `show*` `false`, the library listed all off, no attachments | ✅ |
| B6 | Omar, a member of A | reads A's projection | 403 `E_RING_05` | ✅ |
| B7 | a stranger | reads A's projection | 403 `E_RING_05` | ✅ |
| B8 | Omar, `MEMBER_MANAGER` admin of B | reads B's projection | 403 `E_RING_05` (below `CONTENT_MANAGER`) | ✅ |
| B9 | the `CONTENT_MANAGER` admin of A | reads A's projection | 200 with **only** A's 3 rows; Website and Instagram (the owner's other audiences) are not read | ✅ |
| B10 | — | a Ring id that does not exist | 404 `E_RING_02` | ✅ |
| B11 | — | a Ring id that is not a uuid | 400 | ✅ |
| B12 | — | no bearer token | 401 | ✅ |

### 2 · The surface: nickname, bio, name, photo, theme, the five switches (S3, S4, S6)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B13 | — | the owner `PATCH` A `{ nickname: "  Saz  ", bio }` | 200; nickname trimmed to "Saz"; view A shows both | ✅ |
| B14 | B13 done | the member of B reads B | B's own bio ("Sara") and the profile's nickname: A's edit stays on A | ✅ |
| B15 | the main profile's nickname "Sari" and bio set | `PATCH` A `{ nickname: null, bio: null }` | 200, owner sees `null`; view A shows "Sari" and the main bio: `null` follows the profile | ✅ |
| B16 | — | `PATCH` A `{ displayName: "Sara A." }`, then `{ displayName: null }` | view A shows "Sara A.", then "Sara Azzam" (the full name, never the nickname) | ✅ |
| B17 | a file Sara uploaded | `PATCH` A `{ avatarFileId }` | 200; owner `avatarUrl` and view A's `avatarUrl` both load that file | ✅ |
| B18 | the main profile has its own photo | `PATCH` A `{ avatarFileId: null }` | 200; owner `avatarFileId` and `avatarUrl` `null`; view A's `avatarUrl` loads the **main** photo | ✅ |
| B19 | a file Omar uploaded | Sara `PATCH` A `{ avatarFileId: <Omar's> }` | 400 `E_FILE_04` | ✅ |
| B20 | — | `avatarFileId` that names no file | 400 `E_FILE_04` | ✅ |
| B21 | — | `avatarFileId: "abc"` | 400 | ✅ |
| B22 | a birthdate, gender, marital status, phone and email on the profile and account | `PATCH` A with the five `show*` `true` | view A shows all five values | ✅ |
| B23 | B22 done; B shares phone and birthdate only | the member of B reads B | phone and birthdate; gender, marital status and email `null`: A's switches never reach B | ✅ |
| B24 | — | `PATCH` A with the five `show*` `false` | view A: all five `null` | ✅ |
| B25 | — | `PATCH` A `{ showEmail: "yes" }` | 400: `show*` are booleans | ✅ re-run 2026-11-08 on `main @ e483d49`: 400 "showEmail must be a boolean value" (on `12172c6` it was 200, stored `true`: [[B-11 Projection switches read any string as true]], fixed) |
| B26 | B's email switch off | `PATCH` B `{ showEmail: "false" }` | 200 with `showEmail: false` (BI-07 since 2026-11-08: the strings `"true"` / `"false"` are read as booleans, any other value is a 400); B's email stays hidden | ✅ re-run 2026-11-08 on `main @ e483d49`: 200, `showEmail: false`, the member of B gets `email: null` (on `12172c6` it was `showEmail: true` and the member saw Sara's email: [[B-11 Projection switches read any string as true]], fixed; this row expected a 400 before BI-07 said how strings are read) |
| B27 | — | `{ showPhone: null }` | 400 | ✅ |
| B28 | — | `displayName` 120 / 121, `nickname` 60 / 61, `bio` 2000 / 2001 characters | 200 at the limit, 400 one over, each | ✅ |
| B29 | — | `themeConfig` an object, then a string, then `null` | 200 stored as sent; 400; 200 cleared | ✅ |
| B30 | — | an unknown property (`ringId`) | 400 | ✅ |
| B31 | the member of A | `PATCH` A | 403 `E_RING_05` | ✅ |
| B32 | a stranger | `PATCH` A | 403 `E_RING_05` | ✅ |
| B33 | the `CONTENT_MANAGER` admin of A | `PATCH` A `{ bio }` | 200 | ✅ |
| B34 | — | `PATCH` an unknown Ring | 404 `E_RING_02` | ✅ |

### 3 · Links: one library, a switch per Ring (S5, S9)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B35 | — | the owner `POST …/links` on A `{ type: GITHUB, value, label: "Code" }` | 201; on in A; the owner's read of B lists the same id, `isVisible: false`, `sortOrder: 0` | ✅ |
| B36 | B35 done | the members read A and B | view A has GitHub; view B does not | ✅ |
| B37 | B35's link, never on in B | `PATCH` B `…/links/:linkId { isVisible: true, sortOrder: 3 }` | 200; on in B with `sortOrder` 3; view B has it; A keeps its own order (0) | ✅ |
| B38 | on in A and B | `PATCH` A `{ value, label }` | 200; B's owner list and **both** views show the new value and label: edited everywhere | ✅ |
| B39 | on in A and B | `PATCH` A `{ isVisible: false }` | 200; owner list of A has it off; view A without it; view B still has it | ✅ |
| B40 | Telegram off in A; Website, Instagram, GitHub not on in A | view A | none of them, and none of their values anywhere in the body | ✅ |
| B41 | — | view A | a link is `{ id, type, label, value, sortOrder }`: no `isVisible`, and `id` is A's row id, not the library id | ✅ |
| B42 | a link id taken from view A | the owner `PATCH …/links/<that id>` | 404 `E_RING_PROFILE_03` | ✅ |
| B43 | the seeded LinkedIn | the owner `POST` it again on B (same type and value, another label) | 201; no new library item; the existing id switched on in B; its label unchanged | ✅ |
| B44 | — | `POST` a second LinkedIn with another value and label "Work LinkedIn" | 201; two LINKEDIN items | ✅ |
| B45 | Website, never placed in B | `PATCH` B `{ sortOrder: 5 }` only | 200; placed in B **off** with `sortOrder` 5; not in view B | ✅ |
| B46 | a link of Omar's library | Sara `PATCH` it through A | 404 `E_RING_PROFILE_03` | ✅ |
| B47 | the same | Sara `DELETE` it through A | 404 `E_RING_PROFILE_03` | ✅ |
| B48 | — | an id that names no link | 404 `E_RING_PROFILE_03` | ✅ |
| B49 | — | a link id that is not a uuid | 400 | ✅ |
| B50 | a link on in A and B | the owner `DELETE` it through A | 200; gone from the owner's lists of A and B and from view B | ✅ |
| B51 | B50 done | `DELETE` it again | 404 `E_RING_PROFILE_03` | ✅ |
| B52 | the `CONTENT_MANAGER` admin of A | `PATCH` one of A's links `{ isVisible }` | 200: switching and ordering are theirs | ✅ |
| B53 | the same | `PATCH` its `value` | 403 `E_RING_05` "Only the Ring's owner can change this for every Ring" | ✅ |
| B54 | the same | `DELETE` it | 403 `E_RING_05` | ✅ |
| B55 | the same | `PATCH` a library link A has no row for (Instagram) | 404 `E_RING_PROFILE_03` | ✅ |
| B56 | the same | `POST` a link on A | 201; it lands in **Sara's** library (her read of B lists it, off) | ✅ |
| B57 | the member of A | `POST` a link on A | 403 `E_RING_05` | ✅ |
| B58 | the member of A | `PATCH` a link of A | 403 `E_RING_05` | ✅ |
| B59 | a stranger | `DELETE` a link of A | 403 `E_RING_05` | ✅ |
| B60 | — | `POST` a link on an unknown Ring | 404 `E_RING_02` | ✅ |
| B61 | — | `label` 61 characters | 400 | ✅ |
| B62 | — | `value` over 500 characters | 400 | ✅ |
| B63 | — | `type` not a `LINK_TYPE` | 400 | ✅ |
| B64 | a link | `PATCH { value: null }` | 400 | ✅ re-run 2026-11-08 on `main @ e483d49`: 400 "value must be a string" (on `12172c6` a 500: [[B-12 Null on a link or custom field's required field answers 500]], fixed) |
| B65 | a link | `PATCH { type: null }` | 400 | ✅ re-run 2026-11-08 on `main @ e483d49`: 400 "type must be one of the following values …" (on `12172c6` a 500, B-12) |
| B66 | a link with a label | `PATCH { label: null }` | 200, label cleared | ✅ |
| B67 | a link | `PATCH { isVisible: null }` | 400 | ✅ re-run 2026-11-08 on `main @ e483d49`: 400 "isVisible must be a boolean value" (on `12172c6` a 500, B-12) |

### 4 · Link types and their values (S5)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B68 | — | `POST` `BOOKING` (calendly.com), `BEHANCE`, `DRIBBBLE`, `GITHUB`, `YOUTUBE` (youtu.be), each an `https` URL | 201 each, stored with its own type | ✅ |
| B69 | — | the same five with `calendly.com/saraaz` (no scheme) | 400 `E_RING_PROFILE_03` each, with a human message ("BOOKING links must be an absolute URL") | ✅ |
| B70 | — | `YOUTUBE` `javascript:alert(1)`, `BEHANCE` `data:text/html,…`, `DRIBBBLE` `ftp://…` | 400 `E_RING_PROFILE_03` each ("… must use http or https") | ✅ |
| B71 | — | `PHONE`, `WHATSAPP`, `WHATSAPP_BUSINESS` with E.164; then `0501234567`, `abc`, `+0123` | 201 ×3; 400 `E_RING_PROFILE_03` ×3 | ✅ |
| B72 | — | `EMAIL` an address; then `not-an-email` | 201; 400 `E_RING_PROFILE_03` | ✅ |
| B73 | — | `LOCATION` `25.2048,55.2708`; then `Dubai` | 201; 400 `E_RING_PROFILE_03` | ✅ |
| B74 | — | the ten other URL types with an `https` URL; then with `javascript:` | 201 each; 400 each | ✅ |
| B75 | a `YOUTUBE` link | `PATCH { type: PHONE }` only; then `{ type: GITHUB }` only | 400 `E_RING_PROFILE_03` (the stored URL is checked against the new type); 200 | ✅ |
| B76 | a URL-type link | `PATCH { value: "not a url" }` only | 400 `E_RING_PROFILE_03` | ✅ |
| B77 | — | the published contract (`/docs-json`) | `LINK_TYPE` has 20 values, the five included | ✅ |

### 5 · Custom fields (info blocks), the same rule (S7, S9)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B78 | — | the owner `POST …/info-blocks` on A `{ title, body }` | 201; on in A; listed off in B (`sortOrder` 0); an entry is `{ id, title, body, sortOrder, isVisible }` | ✅ |
| B79 | B78's field | switch it on in B, then `PATCH` A `{ title, body }` | both views show the new title and body | ✅ |
| B80 | B79 done | `POST` the identical title and body on F | 201; no new library item; the same id on in F | ✅ |
| B81 | on in A and B | `PATCH` A `{ isVisible: false }` | view A without it (and without its body text); view B with it | ✅ |
| B82 | — | view B | a field is `{ id, title, body, sortOrder }`, `id` B's row id, not the library id | ✅ |
| B83 | the `CONTENT_MANAGER` admin of A | `PATCH` the field `{ isVisible, sortOrder }` | 200 | ✅ |
| B84 | the same | `PATCH { title }` | 403 `E_RING_05` | ✅ |
| B85 | the same | `DELETE` it | 403 `E_RING_05` | ✅ |
| B86 | the member of A | `POST` a field | 403 `E_RING_05` | ✅ |
| B87 | — | `title` 120 / 121, `body` 4000 / 4001, no `title` | 201, 400, 201, 400, 400 | ✅ |
| B88 | — | an id that names no field | 404 `E_RING_PROFILE_03` "Info block not found" | ✅ |
| B89 | a field of Omar's library | Sara `PATCH` it through A | 404 `E_RING_PROFILE_03` | ✅ |
| B90 | a field | `PATCH { title: null }` | 400 | ✅ re-run 2026-11-08 on `main @ e483d49`: 400 "title must be a string" (on `12172c6` a 500, B-12) |
| B91 | a field with a body | `PATCH { body: null }` | 200, body cleared | ✅ |
| B92 | on in A, B and F | the owner `DELETE` it through A | 200; gone from B, F and view B | ✅ |
| B93 | B92 done | `DELETE` it again | 404 `E_RING_PROFILE_03` | ✅ |

### 6 · Attachments (S6, S7)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B94 | a file Sara uploaded | `POST …/attachments` on A `{ fileId, label: "Portfolio" }` | 201; the entry has `id`, `label`, `sortOrder`, `isVisible`, `fileId`, `filename`, `mimeType`, `sizeBytes`, `url` | ✅ |
| B95 | B94's `url` | `GET` it with no bearer token | 200 `image/png`, the uploaded bytes | ✅ |
| B96 | B94 done | view A | the attachment as `{ id, label, filename, mimeType, sizeBytes, url }`: no `fileId`, no `isVisible`; its `url` loads | ✅ |
| B97 | a file Omar uploaded | Sara attaches it to A | 400 `E_FILE_04` | ✅ |
| B98 | — | a `fileId` that names no file | 400 `E_FILE_04` | ✅ |
| B99 | — | `fileId: "abc"` | 400 | ✅ |
| B100 | — | `label` 61 characters | 400 | ✅ |
| B101 | — | attach a second file `{ isVisible: false }` | 201; the owner gets it **with** a `url`; view A does not list it at all | ✅ |
| B102 | the member of A | attaches a file | 403 `E_RING_05` | ✅ |
| B103 | an attachment on B | `DELETE` it through A | 404 `E_RING_PROFILE_04` | ✅ |
| B104 | B94's attachment; the same file also attached on B | `DELETE` it through A | 200; gone from view A; the file still in Sara's library (`GET /files/:id` 200); B's attachment untouched | ✅ |
| B105 | B104 done | `DELETE` it again | 404 `E_RING_PROFILE_04` | ✅ |
| B106 | the member of B | `DELETE` an attachment of B | 403 `E_RING_05` | ✅ |

### 7 · Signed links (D-16)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B107 | an attachment `url` | the token altered by one character; a made-up token | 404 each | ✅ |
| B108 | any `url` | read it | `/api/v1/files/content/<token>` ([[BI-03 Files Upload Backend Integration]]: relative without `PUBLIC_BASE_URL`); the file id is not in it | ✅ |
| B109 | the Ring's own photo | two reads | two different links, both load: every read hands out a fresh one | ✅ |
| B110 | an `avatarUrl` handed out at B17 | `GET` it more than 15 minutes later (the file still exists) | 404 | ✅ 404 after 910 s |

### 8 · Errors that need their own setup

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B111 | a Ring with no projection, no profile of its own, and an owner whose default profile is deleted | the owner reads it | 409 `E_PROFILE_01` "This ring has no profile to present" | ✅ |
| B112 | Ring F, soft-deleted with `DELETE /rings/:id` | the owner reads its projection | 404 `E_RING_02` | ✅ |

### 9 · The main-profile fields, per field and per Ring (S10)

Sara's main profile: headline "Operations lead, GCC logistics", role "Head of Operations", company "Azzam Trading", location "Dubai, UAE". `<field>` is each of headline, role, company and location; `show<Field>` its switch; `<field>Mode` the read-only state. Rows B115–B134 are the same five steps for each of the four fields, on Ring A, read as the owner and through view A.

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B113 | a Ring just made with `POST /rings` | the owner reads it | the four fields `null`, the four `show<Field>` `true`, every `<field>Mode` `FOLLOW`; `bioMode` and `photoMode` `FOLLOW` | ✅ |
| B114 | Ring B, seeded with no S10 value written | the owner reads B; the member of B reads it | the four modes `FOLLOW`; view B shows the four main values | ✅ |
| B115 | headline, the default | the owner reads A; view A | `headline: null`, `headlineMode: FOLLOW`; view A "Operations lead, GCC logistics" | ✅ |
| B116 | — | `PATCH` A `{ headline: "  QA own headline  " }` | 200; trimmed; `headlineMode: OWN`; view A "QA own headline"; view B keeps the main headline | ✅ |
| B117 | B116 done | `PATCH` A `{ showHeadline: false }` | 200; `headlineMode: OFF`, the own value kept on the owner's entity; view A `headline: null` | ✅ |
| B118 | B117 done | `PATCH` A `{ showHeadline: true }` | 200; back as it was, `OWN`; view A "QA own headline" | ✅ |
| B119 | B118 done | `PATCH` A `{ headline: null }` ("Reset to Pin") | 200; `headline: null`, `FOLLOW`; view A the main headline | ✅ |
| B120 | role, the default | read A; view A | `roleMode: FOLLOW`; view A "Head of Operations" | ✅ |
| B121 | — | `PATCH` A `{ role: "  QA own role  " }` | 200; `OWN`; view A "QA own role"; view B the main role | ✅ |
| B122 | — | `{ showRole: false }` | `OFF`, own value kept; view A `role: null` | ✅ |
| B123 | — | `{ showRole: true }` | `OWN` again; view A "QA own role" | ✅ |
| B124 | — | `{ role: null }` | `FOLLOW`; view A the main role | ✅ |
| B125 | company, the default | read A; view A | `companyMode: FOLLOW`; view A "Azzam Trading" | ✅ |
| B126 | — | `PATCH` A `{ company: "  QA own company  " }` | 200; `OWN`; view A "QA own company"; view B the main company | ✅ |
| B127 | — | `{ showCompany: false }` | `OFF`, own value kept; view A `company: null` | ✅ |
| B128 | — | `{ showCompany: true }` | `OWN` again; view A "QA own company" | ✅ |
| B129 | — | `{ company: null }` | `FOLLOW`; view A the main company | ✅ |
| B130 | location, the default | read A; view A | `locationMode: FOLLOW`; view A "Dubai, UAE" | ✅ |
| B131 | — | `PATCH` A `{ location: "  QA own location  " }` | 200; `OWN`; view A "QA own location"; view B the main location | ✅ |
| B132 | — | `{ showLocation: false }` | `OFF`, own value kept; view A `location: null` | ✅ |
| B133 | — | `{ showLocation: true }` | `OWN` again; view A "QA own location" | ✅ |
| B134 | — | `{ location: null }` | `FOLLOW`; view A the main location | ✅ |
| B135 | A's headline own ("Clients headline"), the rest of A and all of B following | `PATCH /profiles/:id` with a new headline, role, company and location | view B shows the four new values; view A keeps "Clients headline" and shows the new role, company and location | ✅ |
| B136 | B's location following | `PATCH` B `{ showLocation: false }`, then `true` | `OFF`, view B `location: null` while view A still shows the main one; then `FOLLOW`, view B the main location | ✅ |
| B137 | Omar's main profile has no location | Omar reads his Ring; Sara, his member, reads it | `locationMode: FOLLOW`; Sara sees `location: null` and his main headline | ✅ |
| B138 | — | `{ headline: "   " }`, `{ role: "" }`, `{ location: " " }` | 400 each (validation): to show nothing, switch the field off | ✅ |
| B139 | — | headline 120 / 121, role 80 / 81, company 120 / 121, location 120 / 121 characters | 200 at the limit, 400 one over, each | ✅ |
| B140 | — | `{ headlineMode: "OWN" }`; `{ bioMode: "FOLLOW" }` | 400 each (unknown property: the modes are read-only) | ✅ |
| B141 | — | `{ showHeadline: "yes" }`; `{ showRole: null }`; `{ showCompany: "false" }` | 400; 400; 200 with `companyMode: OFF` | ✅ |
| B142 | — | `{ bio: "Own bio for A" }`, then `{ bio: null }`; an own `avatarFileId`, then `null` | `bioMode` `OWN` then `FOLLOW`; `photoMode` `OWN` then `FOLLOW` (never `OFF`) | ✅ |
| B143 | the `CONTENT_MANAGER` admin of A | `PATCH` A `{ company: "Delegate Co" }` | 200, `companyMode: OWN` | ✅ |
| B144 | A: headline own, location off, role and company following | `POST /rings/:id/copy { name }` | 201; the copy reads headline `OWN` with the same value, location `OFF`, role and company `FOLLOW` | ✅ |
| B145 | B144's A | the owner's `GET /views/ring/:ringId` ("View as") and the member's | the same resolved headline, role, company and location (location `null`, off) | ✅ |
| B146 | — | view A | carries `headline`, `role`, `company`, `location` resolved; no `show<Field>`, no `<field>Mode`, no `avatarFileId` | ✅ |

### 10 · The main button (S12; run 2026-12-21 on `312cff2`)

Added 2026-12-21 from [[BD-10 Ring Projection Backend Delivery]] for S-17 S12 ([[D-56 The main button uses a contact detail on its Ring|D-56]]). The owner stores `primaryAction { type, linkId }`; every view resolves it to `{ type, linkType, label, value }`.

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B147 | a Ring never given a button | the owner's `GET /rings/:ringId/projection` | `primaryAction: { type: "CONNECT", linkId: null }` | ✅ |
| B148 | a WEBSITE link switched on in this Ring | `PATCH { primaryAction: { type: "LINK", linkId } }` | 200 with that value | ✅ |
| B149 | — | LINK to a link switched off in this Ring; to an INSTAGRAM link; LINK without `linkId`; CONNECT with a `linkId`; PHONE with `showPhone` off; PHONE on an account with no phone | 400 `E_RING_PROFILE_07` each, the stored button unchanged | ✅ |
| B150 | an account with a phone; `showEmail` on | `{ showPhone: true, primaryAction: { type: "PHONE" } }` in one call; `{ primaryAction: { type: "EMAIL" } }` | 200 each | ✅ |
| B151 | a member of the Ring | `GET /views/ring/:ringId` | `primaryAction { type, linkType, label, value }`: LINK → `{LINK, WEBSITE, "Site", "https://…"}`, EMAIL → `mailto:…`, PHONE → E.164 (`+971…`) | ✅ |
| B152 | the button on a link | switch the link off; on again; delete the library link | off: viewers `{ type: "CONNECT", linkType: null, label: null, value: null }`, the owner still reads the stored LINK; on: restored; deleted: viewers CONNECT, and the owner's projection reads `{ type: "CONNECT", linkId: null }` | ✅ |
| B153 | LINK, then PHONE, on Ring A | `POST /rings/:id/copy` | the copy keeps the button (the same library link; PHONE with `showPhone` on) | ✅ |
| B154 | the `CONTENT_MANAGER` admin of a Ring | `PATCH { primaryAction: { type: "EMAIL" } }` | 200 | ✅ |

## State diagram

One library item (a link or a custom field) as one Ring sees it. The owner lists it in every state but *Deleted*; a viewer of that Ring gets it only while it is **On**.

```mermaid
stateDiagram-v2
  [*] --> NotPlaced: added to the library through another Ring
  [*] --> On: POST on this Ring (isVisible defaults to true)
  NotPlaced --> On: PATCH isVisible true, or POST of the same value here
  NotPlaced --> Off: PATCH sortOrder only
  On --> Off: PATCH isVisible false (this Ring only)
  Off --> On: PATCH isVisible true
  On --> On: PATCH type / value / label (every Ring) or sortOrder (this Ring)
  NotPlaced --> Deleted: DELETE through any Ring of the owner
  On --> Deleted: DELETE
  Off --> Deleted: DELETE
  Deleted --> [*]
  note right of NotPlaced
    owner: isVisible false, sortOrder 0
    viewer: absent, never read
    delegated admin: absent (404 E_RING_PROFILE_03)
  end note
```

One main-profile field (headline, role, company or location) on one Ring (S10). Bio and photo have only *Follow* and *Own* (`null` / a value).

```mermaid
stateDiagram-v2
  [*] --> Follow: a new Ring, or one that existed before S10
  Follow --> Own: PATCH { field: "a value" }
  Own --> Own: PATCH { field: "another value" }
  Own --> Follow: PATCH { field: null } (Reset to Pin)
  Follow --> OffFollowing: PATCH { showField: false }
  Own --> OffOwn: PATCH { showField: false } (own value kept)
  OffFollowing --> Follow: PATCH { showField: true }
  OffOwn --> Own: PATCH { showField: true }
  note right of Follow
    mode FOLLOW · viewer: the main profile's current value (null if none)
  end note
  note right of Own
    mode OWN · viewer: this Ring's value; a main-profile change does not reach it
  end note
  note right of OffOwn
    mode OFF (both off states) · viewer: null
  end note
```

## Error matrix

| Situation | Status | ErrorCode | Same body as |
|---|---|---|---|
| not the owner, not a `CONTENT_MANAGER`+ admin (member, stranger, `MEMBER_MANAGER`), any projection route | 403 | `E_RING_05` | — |
| a delegated admin changes or deletes a library item (`type`, `value`, `label`, `title`, `body`, `DELETE`) | 403 | `E_RING_05` | a different message: "Only the Ring's owner can change this for every Ring" |
| the Ring does not exist or is deleted | 404 | `E_RING_02` | — |
| a link value that does not match its type, on add or on a type / value change | 400 | `E_RING_PROFILE_03` | the message names the type and the rule |
| a link or field not in the owner's library, another account's, a viewer's row id, or (delegated admin) not on this Ring | 404 | `E_RING_PROFILE_03` | "Link not found" / "Info block not found", one body whichever reason |
| an attachment not on this Ring | 404 | `E_RING_PROFILE_04` | — |
| `avatarFileId` or `fileId` not a file the caller uploaded, or no such file | 400 | `E_FILE_04` | one body for both |
| the Ring has no profile to present | 409 | `E_PROFILE_01` | — |
| a field over its limit, a wrong type, an unknown property, a non-uuid id | 400 | — | the validation body |
| a blank `headline`, `role`, `company` or `location` (empty or whitespace only), one over its limit, or a `<field>Mode` / `bioMode` / `photoMode` sent | 400 | — | the validation body |
| a main button the Ring cannot show: a link off here or of a type not allowed, LINK without `linkId`, CONNECT with one, PHONE or EMAIL switched off or missing (B149) | 400 | `E_RING_PROFILE_07` | — |
| `E_RING_PROFILE_01`, `E_RING_PROFILE_02` | — | — | in the enum, returned by no route |
| a `show*` or `isVisible` switch that is not `true` / `false` (`"yes"`, `"0"`, `"1"`, `null`); the strings `"true"` / `"false"` are read as booleans | 400 | — | the validation body (fixed on `e483d49`, [[B-11 Projection switches read any string as true]]) |
| `null` for a link's `type`, `value`, `isVisible` or a field's `title` | 400 | — | the validation body (fixed on `e483d49`, [[B-12 Null on a link or custom field's required field answers 500]]) |

## Privacy and access checks

- A member reads only what their Ring has on: off rows and library items the Ring never placed are not in the body, values included (B40, B81, B101).
- A switch, a `show*` flag, a nickname or a bio set on one Ring never shows on another (B14, B23, B36, B39, B81).
- A viewer never gets a library id or a `fileId`: links, fields and attachments carry the Ring's row ids (B41, B82, B96), so two Rings of one person share no id with their viewers.
- A delegated `CONTENT_MANAGER` sees and switches only the items of their Ring, cannot change or delete what other Rings show, and adds into the owner's library (B9, B52–B56, B83–B85).
- Another account's link, field or file is unreachable through your Ring (B19, B46, B47, B89, B97).
- A main-profile field switched off on a Ring is `null` to that Ring's viewers and only there; its own value stays with the owner, and a viewer never learns whether a field follows, is the Ring's own or is off: the view carries resolved values only, no switch, mode or file id (B117, B122, B127, B132, B136, B146).
- A switch sent as a string never shares by accident: `"false"` keeps the field hidden and any other string is refused (B25, B26; on `12172c6` it shared the email, [[B-11 Projection switches read any string as true]], fixed on `e483d49`).

## Verdict

- Run on: 2026-12-21 · build: backend local `main @ 312cff2` (not pushed; typecheck clean, unit tests 2169 of 2169), `localhost:3121`, Node 22.22.2, throwaway database `social_pin_qa_20261221` (migrated, seeded, dropped) · result: **passing**, B147–B154 8 of 8 ✅ · story parts unmet: none · bugs: none. B1–B146 not re-run: they stand from 2026-11-08. The delegated admin of B154 was set in the database.
- Seen outside the rows: what the owner reads once the button's library link is deleted (`{ type: "CONNECT", linkId: null }`, B152) is not written in [[BI-07 Ring Projection Backend Integration]]: flagged.
- Run on: 2026-11-08 · build: backend `main @ cb95a39` · localhost:3110, a fresh throwaway database `social_pin_qa_f10` (migrated and seeded from that commit, migration `20261108120000_ring_profile_main_fields` included, dropped afterwards), Node 22.22.2 · result: **passing**, 146 of 146 rows ✅: the 34 S10 rows (B113–B146) new, and every earlier row re-run on this build but B110, the 15-minute expiry, which passed on `12172c6` and whose link code has not changed since. Nothing earlier moved: the owner entity gained S10's fields (B1) and the view lost `avatarFileId` (B146), as [[BI-07 Ring Projection Backend Integration]] says · story parts unmet: none · bugs: none
- Run on: 2026-11-08 · build: backend `main @ e483d49` · localhost:3110, a fresh throwaway database `social_pin_qa_f10` (migrated and seeded from that commit, dropped afterwards), Node 22.22.2 · result: **passing**, 112 of 112 rows ✅: every row re-run on this build but B110, the 15-minute expiry, which passed on `12172c6` and whose link code did not change. Nothing else moved, though the view path changed in between (a Ring with no projection now renders as the empty one) · story parts unmet: none (S10 is not delivered yet, open on [[BD-10 Ring Projection Backend Delivery]]) · bugs: none open ([[B-11 Projection switches read any string as true]] and [[B-12 Null on a link or custom field's required field answers 500]] closed, fixed)
- Run on: 2026-11-05 · build: backend `main @ 12172c6` · localhost:3110, throwaway database `social_pin_qa_f10` (migrated and seeded from that commit), Node 22.22.2 · result: **failing**, 106 of 112 rows ✅, 6 🔴 (B25, B26, B64, B65, B67, B90), none ⬜ · story parts unmet: none (S10 is not delivered yet, open on [[BD-10 Ring Projection Backend Delivery]]) · bugs: [[B-11 Projection switches read any string as true]], [[B-12 Null on a link or custom field's required field answers 500]]

## Log

- 2026-11-05 · written and run on backend `main @ 12172c6` (localhost:3110, throwaway database `social_pin_qa_f10`, dropped afterwards): 112 rows; failing; filed [[B-11 Projection switches read any string as true]] (B25, B26) and [[B-12 Null on a link or custom field's required field answers 500]] (B64, B65, B67, B90) against [[BI-07 Ring Projection Backend Integration]]. S10 not delivered yet, no rows.
- 2026-11-08 · re-run on backend `main @ e483d49` (fresh throwaway database, dropped afterwards): all rows but B110 again; B25, B26, B64, B65, B67, B90 now ✅; B26's expectation follows [[BI-07 Ring Projection Backend Integration]] as it now reads (`"false"` is false). Passing; [[B-11 Projection switches read any string as true]] and [[B-12 Null on a link or custom field's required field answers 500]] closed (resolution fixed) on their own branches and removed from `pending`; the BD-10 flag cleared.
- 2026-11-08 · re-run on backend `main @ cb95a39` for [[S-17 Ring Projection Story|S10]] (fresh throwaway database, dropped afterwards): 34 rows added (B113–B146: each mode of each field on the owner's entity and on a view, a main-profile change, off on a following field, the defaults of a new and a seeded Ring, the limits, read-only modes, bio and photo modes, the copy, View as, the view's shape); every earlier row but B110 re-run; B1 lists S10's fields. 146 of 146 passing, no bug. The BD-10 flag cleared.
- 2026-12-21 · `docs/qa/M-01-identity/F-10-ring-projection/QB-13-passing-312cff2` · B147–B154 added for [[S-17 Ring Projection Story|S12]] and run on backend local `main @ 312cff2`: 8 of 8 passing; stays `passing`. The BD-10 flag cleared; [[BI-07 Ring Projection Backend Integration]] flagged (the owner's button after the link is deleted).
- 2026-11-05 · flagged [[BI-07 Ring Projection Backend Integration]]: failing on main 12172c6: a string for show* / isVisible is stored as true, so "false" turns sharing on (B-11); null on a link's type, value, isVisible or a field's title answers 500, not 400 (B-12); for /backend
- 2026-12-21 · flagged [[BI-07 Ring Projection Backend Integration]]: /backend: QB-13 on backend local main 312cff2 (2026-12-21), passing: once the main button's library link is deleted, the owner's projection reads primaryAction { type: CONNECT, linkId: null } (the database keeps type LINK, link id null); this note does not say what the owner sees then
