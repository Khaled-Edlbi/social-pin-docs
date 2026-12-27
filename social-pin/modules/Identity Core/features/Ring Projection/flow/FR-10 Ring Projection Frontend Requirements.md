---
id: FR-10
type: frontend-requirements
module: identity
feature: ring-projection
status: approved
scope: feature
screens: [s14, s20, s23, s24, s25, s28, s29, s30, s36, s37, s44, s68]
approvedBy: "khaled"
approvedAt: 2026-12-21
owner: "Omar Fostok"
depends: ["S-17 Ring Projection Story"]
affects: ["BD-10 Ring Projection Backend Delivery"]
related: ["D-56 The main button uses a contact detail on its Ring", "GET /views/pin/:pinName", "GET /views/qr/:token", "POST /rings/:id/copy", "FR-13 Widgets Frontend Requirements", "FR-14 Connections Frontend Requirements", "BI-07 Ring Projection Backend Integration", "D-02 One main profile every Ring starts from", "D-03 Links entered once, switched on or off per Ring", "D-05 Inherit per field, copy without members", "ND-16 Viewer access to file bytes", "D-16 Files load from signed links that expire in 15 minutes", "FR-04 Files Upload Frontend Requirements", "FR-06 Photo Library Frontend Requirements", "FR-07 Profiles & Pin Name Frontend Requirements", "S-14 Profiles & Pin Name Story", "S-20 Widgets Story", "S-89 Gemma AI Story", "S-87 Error Contract Story", "D-66 The default Ring is called the Core Ring", "BI-08 Rings Backend Integration", "GET /rings/:ringId/projection", "PATCH /rings/:ringId/projection", "GET /views/ring/:ringId", "GET /profiles", "GET /rings", "GET /rings/:id", "POST /rings/:id/default", E_RING_05, E_RING_02, E_FILE_04]
created: 2026-10-18
updated: 2026-12-27
tags: [frontend-requirements, frontend-requirements/approved, module/identity, layer/frontend]
---

# Ring Projection · Frontend Requirements

> ⚠ Affected by [[S-17 Ring Projection Story]] (2026-11-12): S10 matched to app 778d9b4: the per-field control is Your Pin / Own here / Hidden (no Reset to Pin) on s24; photo, bio and nickname are Your Pin / Own here; links and custom fields reorder per Ring (sortOrder with Save); S3's s23 rows point to S10

> ⚠ Affected by [[BD-10 Ring Projection Backend Delivery]] (2026-11-08): S10 per field, per Ring is on backend main cb95a39 (row flipped ✅, shapes in BI-07 Flow 2a): the s24 'Not available yet' on Headline, Role & company, Location, 'Main-profile field switches: not yet', the s23 'Headline, role, company, location per Ring: not yet … coming soon' and the Blocked-by S10 line no longer hold; the frontend's to update (/frontend)

> ⚠ Affected by [[BD-10 Ring Projection Backend Delivery]] (2026-11-05): S5 and S9 are on main a249ab2: the prose that still says 15 LINK_TYPE values, per-Ring copies and the phone-side imitation (s25, Blocked by) is the frontend's to update

**Feature:** [[F-10 Ring Projection]] · **Status:** Approved 2026-12-21 by the backend (khaled): S12 added; the rest approved 2026-11-05 · **Story:** [[S-17 Ring Projection Story]] · **Backend Integration:** [[BI-07 Ring Projection Backend Integration]]

What the client needs from the backend to build the "what this Ring shows" editor across its screens, and whether each need is met today. Shapes, the link-type table and field limits are in [[BI-07 Ring Projection Backend Integration]]. Today each Ring holds **its own copies** of links and custom fields, and main-profile fields have nowhere to live; the app imitates the library on the phone (`save_ring_exposure_use_case.dart`) until S9 and S10 ship.

## Per screen

### [[Screen Index#s14|s14]] Ring data (S1)

- Needs: the owner entity in one call (`displayName`, `nickname`, `bio`, `avatarFileId`, five `show*`, `links[]`, `infoBlocks[]`, `attachments[]`, `widgets[]`, each child with `isVisible` and `sortOrder`); the member count; entry points.
- Renders **only what's on**: "What this Ring shows" (fields on, by name), "Social profiles · N" (links on), "Attachments & links" (chips, [[FR-04 Files Upload Frontend Requirements|FR-04]]); nothing off, greyed or not. An empty section shows only "+ Add" (→ s36). Sections open s24 (fields, files) or s25 (socials).
- States: loading, empty, a section with nothing on, read-only (403).
- Source today: `GET /rings/:ringId/projection`. Member count: not yet ([[S-03 Counts Story|Counts · S6–S10]]). Photo and files: from the projection's signed `avatarUrl` and each attachment's `url` (valid 15 minutes) once the backend ships them ([[D-16 Files load from signed links that expire in 15 minutes]]).

### [[Screen Index#s20|s20]] New Ring · step 3 · [[Screen Index#s24|s24]] Edit · what it shows (S2, S4)

- **Rows, each with a switch**, "N of M on":
  - **Headline**, **Role & company**, **Location** (on by default; S10). No row for the name (always shown). Not available yet.
  - **Phone**, **Email**, **Birthdate**, **Gender**, **Marital status** (`show*`, off by default), each with the value that would be shared ("12 May 1994", "not set"); a field with no value can't be switched on ("Set it on Me first").
  - my custom fields and files (S9; files: [[FR-04 Files Upload Frontend Requirements|FR-04]]).
- "+ Add a field, link or file": Field (the "Add a field" sheet), Social profile (s25's sheet), File (the picker).
- Writes: each switch saved on its own `PATCH`; the switch reflects the response. s20 writes to the Ring created in step 1.
- Off today: a link or custom field via `isVisible`; a file by detaching it. With S9: "not switched on for this Ring".
- Source today: `PATCH …/projection` for `show*`; `PATCH …/links/:linkId`, `…/info-blocks/:blockId` for `isVisible`; previews from `GET /profiles` (`birthdate`, `gender`, `maritalStatus`) and `GET /users/me` (`email`, `phone`). Main-profile field switches and the library: not yet.

### [[Screen Index#s24|s24]] Edit · what it shows, on the Core Ring (S11)

- Needs: whether the Ring being edited is the default Ring, called the **Core Ring** ([[D-66 The default Ring is called the Core Ring]]): `isDefault` on the Ring.
- On the default Ring only, never on another Ring:
  - a notice above the switches: **"Only what you'd show a stranger"** · "This Ring is public. Put your phone, email and photos in a Ring you give to people you know.";
  - the editor's subtitle reads "Seen by everyone who scans you";
  - when **Phone** or **Email** is switched on, a one-line warning under the row: "Everyone who scans you will see this". The switch is still allowed and saved on its own `PATCH …/projection { showPhone | showEmail }`, as in S4. Both stay off by default, as on every Ring.
- When another Ring becomes the default (`POST /rings/:id/default`, s26), the notice and the warning move to it on the next read.
- States: the notice shows (default Ring), hidden (any other Ring), the warning under Phone / Email while on.
- Source today: `GET /rings/:id` (or the row from `GET /rings`) → `isDefault` ✅; `showPhone` / `showEmail` on `GET` / `PATCH /rings/:ringId/projection` ✅ ([[BI-08 Rings Backend Integration]], [[BI-07 Ring Projection Backend Integration]]). Frontend only: no endpoint, field or error code is asked for.

### [[Screen Index#s24|s24]] Edit · Main button · [[Screen Index#s44|s44]] the card (S12)

- **s24, owner:** a row **Main button**, Connect by default; its picker lists **Connect** and the contact details **switched on in this Ring**: links of type `BOOKING`, `WEBSITE`, `CUSTOM_URL`, `EMAIL`, `PHONE`, `WHATSAPP`, `WHATSAPP_BUSINESS` (`links[]` with `isVisible: true`, ✅), and the Ring's phone / email when `showPhone` / `showEmail` is on (✅). A detail that isn't on isn't listed.
- **The field ✅ on backend local `main` `312cff2`** (a 400 is `E_RING_PROFILE_07`; `PHONE` / `EMAIL` need the Ring to show them; [[BI-07 Ring Projection Backend Integration|BI-07]]) ([[D-56 The main button uses a contact detail on its Ring|D-56]]): on the Ring's projection, proposed `primaryAction: { type: "CONNECT" | "LINK" | "PHONE" | "EMAIL", linkId? }`, read on `GET /rings/:ringId/projection`, written with `PATCH /rings/:ringId/projection { primaryAction }`; `linkId` must be a link of this Ring that is switched on and of one of the seven types, otherwise a 400. Default `{ type: "CONNECT" }`.
- **Copy a Ring** (`POST /rings/:id/copy`, [[FR-11 Rings Frontend Requirements|FR-11]]) copies `primaryAction`; the server falls back to Connect when the detail isn't on in the copy.
- **s44, viewer** (the card from a scan, a Pin name, Discover, Shared with me, View as): the resolved button on every viewer response (`GET /views/ring/:ringId`, `GET /views/pin/:pinName`, `GET /views/qr/:token`), proposed `primaryAction: { type, label, value }` where `value` is the URL, `mailto:` address or E.164 number to open; **`CONNECT` when the chosen detail is switched off or deleted**, so the button never shows what the Ring hides. ✅ (`312cff2`), as `{ type, linkType, label, value }`: `linkType` added for the icon.
- s44 layout: someone **not connected** sees **Connect** and the main button side by side; someone **already in the Ring** sees the main button only. The app tells them apart from the connection state the card already has (Connect / Requested / Connected, [[FR-14 Connections Frontend Requirements|FR-14]]).
- Labels on the app: **Book a meeting** (`BOOKING`), **Visit website** (`WEBSITE`, `CUSTOM_URL`), **Email me** (`EMAIL`), **Call me** (`PHONE`), **WhatsApp me** (`WHATSAPP`, `WHATSAPP_BUSINESS`); the tap opens the link, the mail app, the dialer or WhatsApp.
- An Availability widget as the target of "Book a meeting": **later**, not the MVP (decided by Omar Fostok 2026-12-27, [[S-17 Ring Projection Story|S-17]] S12): booking a meeting from a Ring's Availability widget, outside events, comes later ([[FR-13 Widgets Frontend Requirements|FR-13]] S8). "Book a meeting" uses the Ring's booking link; no row asks for the widget target.
- Not decided yet (D-56, *Still open*): what a member sees when the target is Connect (no button, or the next contact detail); the response shape above serves either answer.
- States: Connect (default), a detail chosen, the detail switched off since (the row reads Connect), saving, the 400.

### "Add a field" sheet (from [[Screen Index#s36|s36]] and s24) (S7)

- Quick picks: **Phone** / **Email** (switch `showPhone` / `showEmail` on; nothing typed); **Address** (a field titled "Address"); **Custom** (title ≤ 120, value ≤ 4000). Save adds it to this Ring, switched on. Edit / Delete from its row on s24.
- Source today: `POST …/info-blocks { title, body }`, `PATCH` / `DELETE …/info-blocks/:blockId`, `PATCH …/projection { showPhone | showEmail }`. Until S9 a custom field belongs to this Ring only.

### [[Screen Index#s23|s23]] Edit · how you appear (S3)

- Rows: **Full name** (read-only); **Photo** (Change → s29, Inherit, Copy a Ring → s28, Upload → s30); **Headline**, **Role**, **Company**, **Location** (each: the value shown, "Follows your Pin" / "Own for <Ring>" / "Hidden in <Ring>", Inherit, Write my own, Reset to Pin); **Nickname** (same pattern); **Bio** (Reset, Write my own, Inherit, Copy a Ring). No theme row. "Gemma: rewrite" hidden until [[S-89 Gemma AI Story]].
- Needs: per field, the value this Ring shows and whether it follows the Pin or is its own; set and reset each.
- Source today: `PATCH …/projection` for `nickname` (≤ 60), `bio` (≤ 2000), `avatarFileId`; `null` follows the profile ✅. Headline, role, company, location per Ring: not yet (S10, [[S-14 Profiles & Pin Name Story|Profiles & Pin Name · S9–S11]]); their rows show "coming soon".

### [[Screen Index#s28|s28]] Copy from a Ring (S3)

- Needs: my other Rings with their bio (and photo) for the preview; copy once (a snapshot).
- Source today: `GET /rings` and `GET /rings/:id/projection` for the source, then `PATCH …/projection { bio }` (or `{ avatarFileId }`) on this Ring ✅. **Works today.**

### [[Screen Index#s25|s25]] Edit · social profiles (S5)

- List: my links, "N of M on", each with a switch.
- "**+ Add a social profile**" sheet: paste a link (or a number, a handle); the type is detected from today's 15 `LINK_TYPE` values, anything else a website link; an optional label; Save adds it on. The five D-03 types (booking, Behance, Dribbble, GitHub, YouTube) are saved as labelled custom links until the backend has them. No sign-in.
- Validation: per type on the client (`http(s)` URL, E.164, email, `lat,lng`); a 400 `E_RING_PROFILE_03` shows the server message.
- Today (copies per Ring): edit, switch off (`isVisible`), reorder (`sortOrder`), remove; the screen says a change applies to this Ring only until S9.
- Source today: `POST / PATCH / DELETE …/links[/:linkId]`; `LINK_TYPE` from `/docs`.

### [[Screen Index#s29|s29]] Photo for this Ring · [[Screen Index#s30|s30]] Photo library (S6)

- Needs: set `avatarFileId` from an upload or a library photo; clear it to follow the main photo. The picker is [[FR-06 Photo Library Frontend Requirements|FR-06]]'s.
- Source today: `POST /files` then `PATCH …/projection`. Display: from the signed `avatarUrl` (D-16). Main photo: [[S-14 Profiles & Pin Name Story|Profiles & Pin Name · S9–S11]].

### [[Screen Index#s36|s36]] Add to this Ring · [[Screen Index#s37|s37]] Widgets (S7)

- Field → the "Add a field" sheet; Social profile → s25's sheet; File → the picker; Widget → s37 ([[S-20 Widgets Story]], not available yet).

### [[Screen Index#s68|s68]] Me: the private fields per Ring (S4)

- The same `showBirthdate` / `showGender` / `showMaritalStatus` switches as s24, listed per field across my Rings; asked in [[FR-07 Profiles & Pin Name Frontend Requirements|FR-07]].

## Endpoints required

| Need | Endpoint | Available | Story part / decision |
|---|---|---|---|
| Read the owner's projection | `GET /rings/:ringId/projection` | ✅ | S1 |
| Edit nickname, bio, photo and the five `show*` switches | `PATCH /rings/:ringId/projection` | ✅ | S3, S4 |
| Add / edit / switch off / reorder / remove a link | `POST`, `PATCH`, `DELETE …/links[/:linkId]` | ✅ | S5 |
| Add / edit / switch off / remove a custom field | `POST`, `PATCH`, `DELETE …/info-blocks[/:blockId]` | ✅ | S7 |
| Attach / detach a file | `POST …/attachments`, `DELETE …/attachments/:attachmentId` | ✅ | S4 ([[FR-04 Files Upload Frontend Requirements\|FR-04]]) |
| Copy another Ring's bio or photo | `GET …/projection` (source), `PATCH …/projection` (this Ring) | ✅ | S3 |
| Preview as the audience | `GET /views/ring/:ringId` | ✅ | S8 (listed under [[F-12 View As & Pin Views]]) |
| **The library**: my links and custom fields as items of mine, each switched on or off per Ring; editing one changes it everywhere; today's per-Ring copies merged once (identical type and value → one item) | `GET /rings/:ringId/projection` (every item, this Ring's `isVisible` / `sortOrder`); `POST / PATCH / DELETE …/links[/:linkId]`, `…/info-blocks[/:blockId]` ([[BI-07 Ring Projection Backend Integration\|BI-07]]) | ✅ | [[S-17 Ring Projection Story\|Ring Projection · S9]] (D-03) |
| **Per field, per Ring**: off / follow the Pin / own value for headline, role, company, location; follow / own for photo and bio | `GET` / `PATCH /rings/:ringId/projection` → `headline`, `role`, `company`, `location`, `showHeadline`, `showRole`, `showCompany`, `showLocation`, `headlineMode` … `locationMode`, `bioMode`, `photoMode`; resolved on `GET /views/ring/:ringId` | ✅ | [[S-17 Ring Projection Story\|Ring Projection · S10]] (D-05; needs [[S-14 Profiles & Pin Name Story\|Profiles & Pin Name · S9–S11]]) |
| The five link types D-03 added (booking, Behance, Dribbble, GitHub, YouTube) in `LINK_TYPE` | `POST / PATCH …/links[/:linkId]` with `BOOKING`, `BEHANCE`, `DRIBBBLE`, `GITHUB`, `YOUTUBE` (`http(s)` URLs) | ✅ | S5 (D-03) |
| Display the photo and attachments: a signed `avatarUrl` and a signed `url` per attachment on the owner projection, valid 15 minutes | `GET /rings/:ringId/projection` → `avatarUrl`, `attachments[].url` | ✅ | [[D-16 Files load from signed links that expire in 15 minutes]] (decided) |
| Widgets add / edit / remove | — | ❌ | [[S-20 Widgets Story\|Widgets · S6]], [[S-20 Widgets Story\|Widgets · S7]] |
| Member count on s14 | `GET /rings/:id` → `memberCount` | ✅ | [[S-03 Counts Story\|Counts · S6–S10]] |
| The Ring's main button, set by the owner: Connect, or a contact detail switched on in this Ring | `GET` / `PATCH /rings/:ringId/projection` → `primaryAction: { type, linkId }` | ✅ (backend local `main` `312cff2`) | [[S-17 Ring Projection Story\|Ring Projection · S12]] ([[D-56 The main button uses a contact detail on its Ring\|D-56]]) |
| The resolved main button for a viewer, Connect when the detail is off | `GET /views/ring/:ringId`, `GET /views/pin/:pinName`, `GET /views/qr/:token` → `primaryAction: { type, linkType, label, value }` | ✅ (`312cff2`) | [[S-17 Ring Projection Story\|Ring Projection · S12]] (D-56) |
| Copy a Ring keeps its main button | `POST /rings/:id/copy` copies `primaryAction` | ✅ (`312cff2`) | [[S-17 Ring Projection Story\|Ring Projection · S12]] |
| Know whether the Ring edited is the default (Core) Ring, for the S11 notice and warnings | `GET /rings/:id` / `GET /rings` → `isDefault` | ✅ | [[S-17 Ring Projection Story\|Ring Projection · S11]] ([[D-66 The default Ring is called the Core Ring\|D-66]]) |

## Behaviour expectations

- Refetch / realtime: one editor state per Ring, refetched after every write (the sub-resource writes return the updated row; `GET` returns the whole entity). After any write, invalidate `view:<viewer>:ring:<ringId>` so View as is never stale.
- Core Ring (S11): the notice, the subtitle and the Phone / Email warning follow `isDefault` of the Ring being edited, never the Ring's name; after `POST /rings/:id/default`, invalidate `rings:<userId>` and the Ring rows so the notice moves with the default.
- Caching keys: `projection:<ringId>` (owner entity); `profiles:<userId>` and `account:<userId>` for the value previews.
- Pagination / ordering: none; render children by `sortOrder`. Reorder by sending the new `sortOrder` on each moved row; the server does not renumber. Each Ring keeps its own order.
- Write semantics: send only changed keys; `null` clears a text or file field (falls back to the profile); `show*` as booleans; `isVisible` as a boolean on the child row.
- s14 never renders a row that's off (`isVisible: false`, a `show*` off); the editors do.
- Link validation: mirror the per-type rule on the client and still show the server's 400 message when it disagrees. Type detection from the pasted link is on the client.
- Value preview: show the stored value next to each contact and private switch; when it is empty, "not set", and the switch can't be turned on.
- Photo and files: load only from the signed `avatarUrl` / `url` (D-16); never build a URL from `avatarFileId`; when a link fails to load (expired, 15 minutes), read the projection again for fresh links. Until the links ship: keep the local image for the session, a placeholder after relaunch.
- Until S9: the phone-side imitation copies a value from another Ring when a link is switched on in a Ring that lacks it; the screens say a change applies to this Ring only.
- Create wizard: write to the Ring created in step 1; on Cancel, delete the Ring (`DELETE /rings/:id`) so an abandoned wizard leaves nothing behind (not allowed on the default Ring).

## Error states the UI must handle

| Status | ErrorCode | Show |
|---|---|---|
| 403 | `E_RING_05` | read-only editor (not owner nor `CONTENT_MANAGER`+) |
| 404 | `E_RING_02` | Ring not found: back to My Rings |
| 400 | `E_RING_PROFILE_03` | link `value` does not match `type`: inline, server message |
| 404 | `E_RING_PROFILE_03` | link or block not in this projection: refetch the editor |
| 404 | `E_RING_PROFILE_04` | attachment not in this projection: refetch the editor |
| 400 | `E_FILE_04` | `avatarFileId` / `fileId` is not the caller's file: pick again |
| 409 | `E_PROFILE_01` | the Ring's profile is gone: re-pick the profile on the Ring |
| 400 | `E_RING_PROFILE_07` | the main-button picker refetches the projection and shows the row as Connect (S12) |
| 400 | — (validation; `message` is a string array) | inline on the field (lengths, enum, JSON) |

Until [[S-87 Error Contract Story|Error Contract · S4–S8]] ships, branch on status and endpoint.

## Blocked by

- [[S-17 Ring Projection Story|Ring Projection · S9]]: one library switched on per Ring (s20, s24, s25); the phone-side imitation until then.
- [[S-17 Ring Projection Story|Ring Projection · S10]] and [[S-14 Profiles & Pin Name Story|Profiles & Pin Name · S9–S11]]: headline, role, company, location per Ring (s23, s24), and "Reset to Pin" on the photo (s29).
- [[D-16 Files load from signed links that expire in 15 minutes]] (decided, not built): every photo and attachment preview.
- [[S-17 Ring Projection Story|Ring Projection · S12]]: the main button (`primaryAction` on the projection and on every viewer response).

## Log

- 2026-12-21 · flagged [[BD-10 Ring Projection Backend Delivery]]: S-17 S12 main button: primaryAction on GET/PATCH /rings/:ringId/projection, on the view responses, copied by POST /rings/:id/copy; set ready for review: take as pending
- 2026-12-21 · `tickets/backend/M-01-identity/F-10-ring-projection/FR-10-accepted` · approved by the backend (khaled): S12 matches D-56 (the button never shows a detail the Ring hides; Connect for a member stays open in D-56, the shape serves either answer); S11 is frontend only and holds on `isDefault`, `showPhone`, `showEmail`. The backend names the field and the 400 code in [[BD-10 Ring Projection Backend Delivery]]; the three asks are `pending` there
- 2026-12-21 · `docs/backend/M-01-identity/F-10-ring-projection/BD-10-main-button` · S12 rows ✅ on backend local `main` `312cff2` (not pushed): `primaryAction` on the projection (400 `E_RING_PROFILE_07`), resolved on the three views as `{ type, linkType, label, value }`, copied with the Ring. Shapes in [[BI-07 Ring Projection Backend Integration]]
- 2026-12-27 · `tickets/frontend/M-08-platform/F-36-gemma/FR-36-story-flags` · S12 brought to the approved S-17 (decided by Omar Fostok 2026-12-27): the Availability widget as the target of Book a meeting is later; Book a meeting uses the booking link. No row changed, nothing new asked: the list stays approved. The S-17 flag cleared
