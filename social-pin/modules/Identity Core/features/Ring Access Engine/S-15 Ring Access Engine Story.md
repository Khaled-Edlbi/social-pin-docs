---
id: S-15
type: story
module: identity
feature: ring-access
status: approved
scope: feature
screens: [s15, s16, s17, s26, s27, s38, s44, s47, s62, s68]
approvedBy: "Omar Fostok"
approvedAt: 2026-12-21
owner: "Omar Fostok"
related: ["D-04 Ring settings at launch and their defaults", "D-14 Shared with me lists people, never the Ring", "D-15 Several Rings per connection, remove or disconnect", "D-18 Ring names shown when joined knowingly", "S-18 Rings Story", "S-16 Ring Members Story", "S-23 Connections Story", "D-62 Signed-in people may open a stranger's Core Ring", "D-66 The default Ring is called the Core Ring", "D-22 The public page only says the Pin exists", "S-42 Discover Hub & Search Story", "S-17 Ring Projection Story", "BD-19 Discover Hub & Search Backend Delivery", "GET /views/pin/:pinName"]
created: 2026-10-18
updated: 2026-12-21
tags: [story, story/approved, module/identity, layer/business]
---

# Ring Access Engine · User Story

> ⚠ Affected by [[BD-11 Rings Backend Delivery]] (2026-11-05): backend main 12172c6: S1 Shared with me lists people (no Ring name today, the first-placed Ring rendered) and S8 the settings exist (membersCanSeeEachOther enforced, the rest stored until their flows ship); both 'Not available yet' lines are stale except the membership origin (F-09) (/pm)

> ⚠ Affected by [[S-31 Delegated Admins Story]] (2026-11-05): S-31 was rewritten (2026-11-05) to match the app's one Edit Ring screen, with rules A1–A7 decided inside the story (no decision cards): company Rings only; an admin must be a member of the Ring; two levels (edit what it shows / also manage who's in it), owner-only appointing; member-managers change the joining settings, who it's for, delete and default stay owner-only; Rings you manage on My Rings and Company detail; rights end on removal, leaving the Ring or the company, silently. The old Delegated Admins · S6 (T-006, the admin routes) is now its 'What the backend has to build'; the levels are S3/A3. Repoint the links that name Delegated Admins · S6.

> ⚠ Affected by [[S-29 Companies Story]] (2026-11-05): S-29 P9 (decided in the story, 2026-11-05): every member of a company can read the company's card Ring (its top Ring), even when only in a lower Ring of it; reading gives no membership, no roster, no other Ring. The engine answers it like every other view.

> ⚠ Affected by [[D-23 A count of mutual connections, events where both were visible]] (2026-11-04): ND-23 decided: the engine answers the mutual-connection count (no names) and, later, the events both people were visible at.

> ⚠ Affected by [[S-23 Connections Story]] (2026-11-04): S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.

**Feature:** [[F-08 Ring Access Engine]] · **Status:** Approved 2026-12-21 by Omar Fostok (first approved 2026-10-25 by khaled; reworked 2026-10-29 by the design review: S1 and S8 changed, screens listed; S9 added and approved 2026-12-21) · **Frontend Requirements:** [[FR-08 Ring Access Engine Frontend Requirements]] · **Backend Integration:** [[BI-05 Ring Access Engine Backend Integration]]

The engine has no screen of its own; it is the answer to the product's one question, *what is this viewer allowed to see about this person, in this context, at this moment?* These stories are the promises the app makes because of it: access is live, expiry is real, a block is mutual, and a viewer never learns which Ring they are in. They are written from the two sides, the Ring owner and the viewer, so every screen that renders another person can be tested against them.

## Persona

Two people: a Ring owner who moves, revokes and lets access expire, and a viewer (a member of one of the owner's Rings, or a stranger) who opens the owner's Pin, scans their badge or lists Shared with me. Neither ever sees the engine; both must be able to trust it.

## Stories

### S1 · A member sees exactly one perspective (journey, [[Screen Index#s17|s17]] → [[Screen Index#s44|s44]])

**As a** viewer **I want** to open a person and get the Ring I am in **so that** I see what they chose for me and nothing else.

Acceptance criteria:
- [ ] Shared with me ([[Screen Index#s17|s17]]) lists only access that is live right now, **one row per person**, never a Ring's colour or type ([[D-14 Shared with me lists people, never the Ring]]):
  - **a Ring the owner placed me in** (my connection request accepted into it, or added by the owner or an admin): the row is **the person**, their photo and name from the card they share with me ("Sam Kassem"); no Ring name;
  - **a Ring I joined knowingly** (an invitation I accepted, a code, a verified work email): the row may carry **the Ring's name** and who shared it ("Acme Team · Shared by Acme Studio") ([[D-18 Ring names shown when joined knowingly]]);
  - one person who shares with me through several Rings is **one row** (D-15, below).
- [ ] Tapping a row opens that person's card for me (`GET /views/ring/:ringId`), never the owner's Ring data (s14; the prototype's link to s14 is a placeholder).
- [ ] **A member count** ("· N people") appears only on a named-Ring row, and only when that Ring's "members can see each other" is on (S8); a person row never has one.
- [ ] The engine decides, per membership, whether the Ring's **name** may be shown to that member: yes when the membership was created by an invitation they accepted, a code or a verified work email; never when the owner placed them (connection accept, owner or admin add, reassign) ([[D-18 Ring names shown when joined knowingly]]). No other service makes that call.
- [ ] Not available yet: the list returns the Ring's name to every member today, and a membership does not record how it was created. **Until it does, every row is shown as the person, with no Ring name and no count**: hiding a name D-18 would allow breaks nothing; showing one D-14 forbids breaks the promise.
- [ ] When the owner has me in several of their Rings, I get the version from the Ring I was put in first ([[D-15 Several Rings per connection, remove or disconnect]]). Not available yet: the engine renders the owner's default first, then the oldest.
- [ ] The rendered view carries no `ringId`, no owner user id and no membership row; the UI never labels it "you are in her Clients Ring".
- [ ] A `null` field reads "Not shared", never "none".

### S2 · Access ends at the instant of expiry (journey, no prototype screen)

**As a** Ring owner **I want** a temporary Ring to stop resolving when its window closes **so that** an event audience does not keep my event-time profile for ever.

Acceptance criteria:
- [ ] At `expiresAt` the Ring disappears from the member's Shared with me on the next fetch and `GET /views/ring/:ringId` returns 404 `E_RING_ACCESS_02`.
- [ ] The same happens when the membership's own `expiresAt` passes, even if the Ring is permanent.
- [ ] The client computes "expires in" from `expiresAt` for the owner but trusts the server's answer for the viewer; a Ring that looks live on the device may already 404.

### S3 · Moving someone is live (journey, [[Screen Index#s47|s47]])

**As a** Ring owner **I want** a reassign to change what the person sees on their very next request **so that** "what they see just changed" is true, not a promise.

Acceptance criteria:
- [ ] After `POST …/members/:userId/reassign` the owner's "View as" of the target Ring is what the member now sees; no cache on the member's side survives a screen focus.
- [ ] The move animates between Rings on the owner's side ([[Wireframe Brief#Connection motion & states|§5.2]]); copy reinforces that what they see just changed.

### S4 · A block cuts both ways (journey, no prototype screen)

**As a** user **I want** a block to hide us from each other whatever Rings we share **so that** I do not have to clean every Ring by hand.

Acceptance criteria:
- [ ] A blocked pair gets the not-shared 404 on every `/views` route and an empty `/perspectives` list, in both directions.
- [ ] Adding a blocked user to a Ring is refused (409 `E_RING_MEMBER_04`) with "Cannot add this user", never "blocked".
- [ ] Nothing can create a block yet; the rule is enforced but unreachable until [[S-23 Connections Story|Connections · S25]].

### S5 · An expired Ring stays editable by its owner ([[Screen Index#s62|s62]])

**As a** Ring owner **I want** to open my expired Event Ring and decide keep / merge / delete **so that** expiry does not lock me out of my own data.

Acceptance criteria:
- [ ] My Rings still lists the expired Ring with an "expired" chip computed from `expiresAt`; its editing routes (`PATCH /rings/:id`, projection, members) still answer.
- [ ] "View as" on it is a 404 `E_RING_ACCESS_02` even for the owner; s62 must not use the view route to preview an expired Ring.

### S6 · A delegated admin below the level is refused (journey, [[Screen Index#s26|s26]])

**As a** delegated admin **I want** the app to hide what I cannot do **so that** I am not shown buttons that return 403.

Acceptance criteria:
- [ ] A 403 `E_RING_05` on `/rings/:id`, `/members` or `/projection` hides the editing UI quietly; it is not an error toast.
- [ ] Levels: `MEMBER_MANAGER` for the roster, `CONTENT_MANAGER` for Ring edits and the projection, `FULL` above both. No endpoint grants them yet ([[S-31 Delegated Admins Story|Delegated Admins · S6]]), so only owners pass today.

### S7 · One 404 for three causes ([[Screen Index#s44|s44]])

**As a** product **I want** "no such Pin", "not shared with you" and "blocked" to be indistinguishable **so that** the app cannot be used to probe who exists or who blocked whom.

Acceptance criteria:
- [ ] One message, "This profile isn't available to you", for every `E_RING_ACCESS_01`; no retry hint that differs by cause; no timing-based inference.
- [ ] The same message to a viewer for `E_RING_ACCESS_02`; "This Ring has expired" only to the owner on their own View as.

### S8 · The Ring's settings are access rules (journey, [[Screen Index#s26|s26]], [[Screen Index#s27|s27]], [[Screen Index#s15|s15]])

**As a** Ring owner **I want** the settings I choose to be enforced wherever a member could act **so that** a switch on the settings screen is a promise, not decoration ([[D-04 Ring settings at launch and their defaults]]).

Acceptance criteria:
- [ ] "Members can see each other" (off by default): only when on can a member read the other members, with full cards; while off, every member-facing route behaves as if the roster did not exist, **the member count included** (no "N people" on Shared with me, S1).
- [ ] "Members can invite others" and "members can save attachments" (both off by default) are checked in the engine before an invite or a download, with the same quiet refusal as S6.
- [ ] "Who can request to join" has **D-04's three choices**: **anyone who scans**, **only with a code** (the default, with invitation), **only invited**. The design's "Contacts of members" is not a choice (it would need the engine to know who members know; a new decision if wanted). With "approve each one", it decides whether a request or a code creates a live membership at once or waits for the owner ([[S-33 Ring Invitations & Join Story]]).
- [ ] The three settings D-04 put off (members can message me, see when I'm at an event, required work email domain) are **not shown in v1**; each arrives with its feature (messaging, [[F-23 Events During]], [[F-15 Companies]]). A switch that saves nothing is never shown.
- [ ] The owner sees the truth about the roster on s15: "Members never see who else is in this Ring — only you do." while the setting is off, "Members of this Ring can see each other." while it is on ([[S-16 Ring Members Story]]).
- [ ] The owner and the Ring's admins may change the settings; the change applies on the next request.
- [ ] **Where they're built:** [[S-18 Rings Story|Rings · S9]] builds and saves the settings on a Ring (s19, s26, s27); this part is how the engine enforces them.
- [ ] Not available yet: none of the settings exist; the engine enforces the owner-only roster today. Until then every Ring behaves as all-off.

### S9 · A stranger sees the Core Ring ([[Screen Index#s38|s38]] → [[Screen Index#s44|s44]], [[Screen Index#s68|s68]])

**As a** signed-in person who found someone I'm not connected with **I want** to open their Core Ring **so that** I see who they are before I ask to connect; **and as** the person found, **I want** to choose whether strangers may do that ([[D-62 Signed-in people may open a stranger's Core Ring]]).

Acceptance criteria:
- [ ] A **signed-in** viewer who is **not blocked** (either side) may read the owner's **Core Ring**, the default Ring ([[D-66 The default Ring is called the Core Ring|D-66]]), without being a member of it, when the owner's switch is on. It opens from search and Discover ([[S-42 Discover Hub & Search Story|Discover · S2]]) with `GET /views/pin/:pinName`.
- [ ] The viewer sees it **read-only**, exactly as the Core Ring shows it, with **Connect** and the owner's main button ([[S-17 Ring Projection Story|Ring Projection · S12]]); nothing says it is the "Core" or default Ring.
- [ ] **Only the Core Ring:** no other Ring of the owner ever opens for a stranger. A viewer who is a member of one of the owner's Rings keeps seeing that Ring (S1), never the Core Ring instead.
- [ ] A switch **"Strangers can see my Core Ring"**, **on by default**, with the line "Signed-in people you're not connected with can open your Core Ring from search. Turned off, they see only your name and photo." Turned off, a stranger sees the name and photo only, as today; the change applies on the next request.
- [ ] **One 404 for every refusal** (S7): blocked, unknown and switched off all answer `E_RING_ACCESS_01`, so nothing tells them apart.
- [ ] The engine decides it, like every other read (golden rule 8): the rule sits in `RingAccessService`, next to the membership check, and the default Ring must be live.
- [ ] The public web page is unchanged: someone without the app sees only the name and Pin name ([[D-22 The public page only says the Pin exists|D-22]]).
- [ ] Not available yet: today a stranger's read is the not-shared 404 ([[BD-08 Ring Access Engine Backend Delivery|BD-08]]), and search rows carry `canOpenCard: false` for strangers ([[BD-19 Discover Hub & Search Backend Delivery|BD-19]]).
- [ ] Not decided yet (D-62, *Still open*): where the switch lives (Me › Privacy, s68, or the Core Ring's settings) and whether it merges with "Let people find me by Pin name" (`findableByPinName`).

## States and motion the design asks for

- State: live, lapsed (owner-computed), expired (owner-computed), not available (viewer, one message), read-only (403).
- Motion: live re-assignment animates the move between Rings; nothing else. The engine itself has no screen.

## Rules the backend already enforces

- `RingAccessService` resolves on every request against `now`; nothing is cached. Both windows (Ring and membership) are checked; expiry is exclusive (`gt`), so a Ring is dead at its `expiresAt` instant.
- `resolveDefaultAccess` returns the owner's own Rings to the owner, otherwise, after the mutual-block check, the owner's live Rings the viewer is a live member of (default first, then oldest); the first is rendered or the not-shared 404 is thrown from one helper.
- `assertRingReadable`: Ring must be live (404 `E_RING_ACCESS_02`), the owner passes, a block or no live membership gives the not-shared 404 (`E_RING_ACCESS_01`).
- `assertCanAdminister` finds the Ring **without** the live filter; owner passes, otherwise a `RingAdmin` row at or above the level, else 403 `E_RING_05`.
- `RingService`, `RingMemberService` and `RingProfileService` never query `rings` or `ring_members` to decide access themselves; every future domain must add its checks here (golden rule 8).

## Open questions

- Decided: [[D-04 Ring settings at launch and their defaults]] (S8), [[D-14 Shared with me lists people, never the Ring]], [[D-15 Several Rings per connection, remove or disconnect]] and [[D-18 Ring names shown when joined knowingly]] (S1). Until the settings are built, no screen may imply members see one another. They are built in [[S-18 Rings Story|Rings · S9]] (design review 2026-10-29).
- Whether an admin may change every setting or only some (D-04, *Still open*).
- **What one person may learn about another's connections and events** (s47: "4 mutual connections · Omar, Lina, Rami +1", "2 events in common"): a needs-decision card raised from [[S-23 Connections Story]] (design review 2026-10-29); the engine enforces the answer. Until it's decided, s47 shows neither.
- Decided 2026-12-21: [[D-62 Signed-in people may open a stranger's Core Ring]] (S9). Still open (D-62): where the switch lives, and whether it merges with `findableByPinName`.

## Log

- 2026-12-21 · S9 *A stranger sees the Core Ring* added ([[D-62 Signed-in people may open a stranger's Core Ring|D-62]], app-ready plan item 11): signed-in, unblocked strangers read the Core Ring when the owner's switch is on (on by default), one 404 for every refusal. New scope approved by Omar Fostok 2026-12-21, so the story stays approved
- 2026-12-21 · flagged [[FR-08 Ring Access Engine Frontend Requirements]]: S9 A stranger sees the Core Ring written and approved: the 'Strangers can see my Core Ring' switch, on by default (where it sits still open, D-62)
