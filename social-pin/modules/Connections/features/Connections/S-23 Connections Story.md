---
id: S-23
type: story
module: connections
feature: connections
status: approved
scope: feature
screens: [s11, s15, s17, s19, s38, s42, s43, s44, s45, s46, s47, s62, s68, s69]
approvedBy: "Omar Fostok"
approvedAt: 2026-12-21
owner: "Omar Fostok"
depends: ["D-10 Connect sends what the requester already has"]
affects: ["S-16 Ring Members Story", "S-18 Rings Story", "S-19 View As & Pin Views Story", "S-37 Badge & QR Story", "S-03 Counts Story", "S-96 Notifications Story", "S-42 Discover Hub & Search Story"]
related: ["D-04 Ring settings at launch and their defaults", "D-13 The requester sees a declined request", "D-14 Shared with me lists people, never the Ring", "D-15 Several Rings per connection, remove or disconnect", "D-17 Requests expire after 30 days, optional note, ask again at once", "D-18 Ring names shown when joined knowingly", "ND-10 How Connect addresses the scanned person", "ND-23 Mutual connections and events in common", "D-10 Connect sends what the requester already has", "D-23 A count of mutual connections, events where both were visible", "D-24 One pending request per pair", "D-25 A deleted account's connections, requests and blocks end silently", "D-26 A disconnect is not announced", "D-27 Sent keeps declined and expired requests for 30 days", "D-28 Scan someone in is not in the MVP", "D-29 Connection detail opens a member who is not a connection", "D-41 Discover searches people by part of their Pin name", "S-42 Discover Hub & Search Story", "Ring Access Model", "D-60 Auto-accept is a per-Ring switch, off by default", "D-63 Accept puts a person in several Rings at once", "D-64 A deleted request shows as declined", "D-65 Add back places them straight into your Ring", "S-37 Badge & QR Story", "F-39 Notifications", "POST /connections/requests/:id/accept", "POST /connections/requests/:id/decline", "GET /rings/shared-with-me"]
pending: []
created: 2026-10-18
updated: 2026-12-21
tags: [story, story/approved, module/connections, layer/business]
---

# Connections · User Story

> ⚠ Affected by [[FD-14 Ring Members Frontend Delivery]] (2026-11-09): social_pin 0005f00: s47's checklist (S9) and s15's move picker leave out ended Rings only; a Ring that has not started yet is still listed, pending on FD-14. Scan someone in is not shown on s15 and Disconnect lives in ⋯ beside Block, as S11 and S12 say (/pm)

> ⚠ Affected by [[BD-14 Connections Backend Delivery]] (2026-11-09): S2 and S13 by scanned code ({ qrToken } on Connect, Block and the relationship, source SCAN) and S16's account deletion (D-25: connections end, requests close both ways, blocks removed, silently) are built on backend main ebdca36 (local, not pushed yet); BD-14 has nothing pending

> ⚠ Affected by [[BD-18 Badge & QR Backend Delivery]] (2026-11-08): GET /views/qr/:token exists on backend main 1c460b0 ('What exists today' and S1 By scan); Connect by { qrToken } is still not accepted by POST /connections/requests

**Feature:** [[F-14 Connections]] · **Status:** Approved 2026-11-04 by Omar Fostok; S18–S20 added and approved 2026-12-21 by Omar Fostok · **Frontend Requirements:** [[FR-14 Connections Frontend Requirements]] · **Backend Integration:** not yet · **Verified by:** [[QB-15 Connections QA Backend]], [[Connections QA Frontend]]

> **Rewritten 2026-11-04.** The earlier draft had two sets of parts covering the same ground (S1–S7, and S8–S26 merged from T-021…T-025) and two empty ones (Block, Introduce). This version is one set, ordered as the journey happens, checked against the design (Wireframe Brief §4.5, §5, §6.4, §11, the prototype), the backend as it is today (BD-14: no routes yet), the decisions D-13, D-14, D-15, D-17, D-18, and every screen of the app that a connection touches. *Where the design disagrees* lists what the designer has to redraw.

Two people met. One of them wants to keep seeing the other after the moment passes. In Social Pin that is an **access request**, not a follow: the requester asks to be let in, the receiver decides **which of their Rings** the requester lands in, and from then on the requester sees exactly what that Ring shares, and never which Ring it is ([[D-14 Shared with me lists people, never the Ring]]). A request is *pending*, *accepted*, *declined*, *cancelled* or *expired* (30 days), and the requester sees which ([[D-13 The requester sees a declined request]], [[D-17 Requests expire after 30 days, optional note, ask again at once]]). A person can sit in several of the receiver's Rings; a connection outlives access unless the receiver disconnects ([[D-15 Several Rings per connection, remove or disconnect]]). There is no feed, no follower count on show, no "following back".

**What exists today.** The backend has the tables (`Connection`, `ConnectionRequest`, `UserBlock`, `ContactNote`, `RingQrToken`) and **no route** for connections, requests, blocks or QR resolution ([[BD-14 Connections Backend Delivery]]: "Endpoints: none yet"). What Connections can already use: the Ring members routes (add, change the window, move, remove), the views (`/views/pin/:pinName`, `/views/ring/:ringId`, `/views/user/:userId/perspectives`) and `GET /rings`. In the app, every connection screen is sample data except the person card on Shared with me, which is real.

## Persona

Two people on one journey.

- **The requester**, a personal user who has just scanned someone's badge (s43 → s44), looked up a `!pinname` on Discover (s38), or seen someone in PinCast results (s42). They want to be let in.
- **The receiver**, who owns the Rings. They see the request (Home s11, Notifications s69, Requests s45), choose a Ring for the person (s46), and later manage them from Connection detail (s47), the contacts list, a Ring's People tab (s15) and the New Ring wizard (s19).

The same person is both, with different people, on the same day.

## Stories

### S1 · Find the person ([[Screen Index#s43|s43]], [[Screen Index#s44|s44]], [[Screen Index#s38|s38]], [[Screen Index#s42|s42]])

**As a** requester **I want** to open the card of the person I just met **so that** I can see what they share and ask to connect.

Acceptance criteria:
- [ ] **By scan:** the camera reads a Social Pin code and resolves it through `GET /views/qr/:token` ([[S-37 Badge & QR Story|Badge & QR · S13–S18]]). Not available yet: no QR route exists; the app's reader (s43) is a timer that opens a sample card.
- [ ] **By Pin name:** Discover searches by part of a Pin name ([[S-42 Discover Hub & Search Story|Discover · S2]], [[D-41 Discover searches people by part of their Pin name|D-41]]). A result opens the card (`GET /views/pin/:pinName`, exists) only when they have me in one of their Rings. Anyone else shows only their account name, photo and Pin name with *Connect*, and the row opens nothing (S2). Not available yet: the search route.
- [ ] **From PinCast results** (s42): a row opens the same card. Not available yet (no PinCast API).
- [ ] The card (s44) shows what their Ring shares with me (`RingProfileViewEntity`) and never the Ring's name, colour or type; the note "You see what their Ring shares, never which Ring you are in."
- [ ] Every failure reads the same, "This profile isn't available to you": no such Pin, not shared, blocked either way, Ring gone or not live, token rotated or revoked (one 404, `E_RING_ACCESS_01` / `E_RING_ACCESS_02`). Nothing says "blocked".
- [ ] A code that isn't a Social Pin code reads "Not a Social Pin code" on the phone, without a call (S-37 S15).
- [ ] **My own code** opens View as, marked as a preview, and offers no *Connect* (S-37 S16). Discover's search never lists me (S-42 S2).
- [ ] *Save for later* keeps the card in a recent list on the phone and sends nothing (S-37 S4).

### S2 · Ask to connect ([[Screen Index#s44|s44]])

**As a** requester **I want** one tap to ask, with a line saying how we met **so that** they remember me and let me in.

Acceptance criteria:
- [ ] *Connect* sends `POST /connections/requests` addressed to the person on the card. It sends what I already have: `{ qrToken }` after a scan, `{ pinName }` after a lookup ([[D-10 Connect sends what the requester already has]]); no user id reaches me. Not available yet: the route.
- [ ] An optional **note** of up to **200 characters** ("We met at TechSummit"), with a live counter; longer is refused before sending ([[D-17 Requests expire after 30 days, optional note, ask again at once]]).
- [ ] After sending, the button reads **Requested** and stays so when I come back to the card; tapping it offers *Cancel request* (S4).
- [ ] Sending while one of mine is already pending to this person returns that same request (no duplicate).
- [ ] Someone **already connected** with me: the card shows *Connected* instead of *Connect* and sends nothing.
- [ ] **They already asked me** (a pending request from them): the card shows *Accept* instead of *Connect*, which opens S5 for their request (as PinCast does, [[S-45 PinCast & Nearby Story]]). If both send at the same moment, the server keeps one pending request per pair: the second is refused with the first one's id, and the app opens S5 for it ([[D-24 One pending request per pair]]).
- [ ] A blocked pair, either way: the request fails with the same 404 as the card (S1); the button returns to *Connect*.
- [ ] After a **decline** or an **expiry**, the button reads *Not accepted* or *Request expired* with *Connect* again, which sends a **new** request at once; no waiting period. The two states read **"Not accepted"** (a decline) and **"Request expired"** (30 days unanswered), here and on Sent (S4), never "Declined" (decided by Omar Fostok, 2026-11-09).
- [ ] Offline: *Connect* says the request couldn't be sent and stays *Connect*; nothing is queued.
- [ ] **From a Discover result** ([[Screen Index#s38|s38]], [[S-42 Discover Hub & Search Story|Discover · S2]]):
  - *Connect* on the row sends the same request, `{ pinName }` (D-10). "Request sent." confirms it, and the row reads **Requested**.
  - A row for someone who already asked me reads **"Asked to connect"** with **Accept**, which opens S5 for their request. Once accepted, the row opens their card.
  - The request's *where from* is Pin name (S3).

### S3 · See who wants to connect ([[Screen Index#s45|s45]], [[Screen Index#s11|s11]], [[Screen Index#s69|s69]])

**As a** receiver **I want** my incoming requests in one place, with who, how we met and their note **so that** nothing waits on me unnoticed.

Acceptance criteria:
- [ ] `GET /connections/requests?direction=incoming` lists **pending** requests, newest first, paged (`limit` ≤ 50, `meta.total`). Not available yet.
- [ ] Each row: the person's `displayName`, `pinName`, photo (`avatarUrl`, initials when there is none, [[D-16 Files load from signed links that expire in 15 minutes]]), when it was sent, **where from** when known (scan, Pin name, PinCast, an event), and the **note**.
- [ ] The *Incoming* tab reads "Incoming · N" from `meta.total`.
- [ ] *Accept* opens S5. *Decline* (✕) is S6. Tapping the row opens what they share with me, if anything (S10).
- [ ] A request unanswered for **30 days expires** and leaves the list.
- [ ] Empty: "No requests yet. Share your badge to get found."
- [ ] The list refetches when the screen opens and after every accept, decline or cancel; a row already answered, cancelled or expired elsewhere leaves without an error.
- [ ] **Where I hear about one:** a count on the People tile (Discover s38) and in Home's Gemma card (s11); a "wants to connect" row in Notifications (s69) with *Choose a Ring* → S5. Until push exists, counts refetch on focus at most once a minute ([[S-96 Notifications Story]]). Not available yet.

### S4 · My sent requests and what happened to them ([[Screen Index#s45|s45]])

**As a** requester **I want** to see my requests and take one back **so that** I know where I stand.

Acceptance criteria:
- [ ] `GET /connections/requests?direction=sent` lists my requests with their **status**: *Pending*, *Not accepted* or *Request expired* ([[D-13 The requester sees a declined request]]). Accepted and cancelled ones leave the list. Not available yet.
- [ ] *Not accepted* and *Request expired* each offer *Connect* again (a new request, S2).
- [ ] *Cancel* on a pending one (`DELETE /connections/requests/:id`) removes it at once, from my list and from their inbox.
- [ ] Cancelling one that was answered or expired a moment ago refreshes the list instead of failing.
- [ ] *Not accepted* and *Request expired* rows stay for **30 days** after they ended, then leave; no reminder before a request expires ([[D-27 Sent keeps declined and expired requests for 30 days]]).
- [ ] The tab reads "Sent · N". Empty: "You haven't asked anyone yet."
- [ ] A **block** never shows here as a decline: the request reads as *Pending* until it expires, or disappears; it never says "blocked" (S13).

### S5 · Accept into a Ring ([[Screen Index#s46|s46]])

**As a** receiver **I want** to accept and choose the Ring they go into **so that** they see the version of me I meant.

Acceptance criteria:
- [ ] A sheet titled "Add Maya to a Ring", "She will only see what that Ring shares", with the request's **note**.
- [ ] It lists my **live** Rings from `GET /rings` (exists): name, colour, member count; Rings that have **ended** are not offered; **temporary** (Event) Rings are offered only when the request came from that event. Rings where I'm a delegated admin at `MEMBER_MANAGER` level are offered too, under their owner's name.
- [ ] One Ring is picked to start: **my default Ring**; more can be ticked (S18) (Gemma's suggestion, "Gemma suggests TechSummit '26", is not available yet, [[S-89 Gemma AI Story|Gemma AI · S7]]).
- [ ] *+ New Ring for this person* opens the New Ring wizard and comes back to the sheet with the new Ring picked.
- [ ] An optional access window, **Starts** and **Expires**, for this membership; none means until removed ([[S-16 Ring Members Story|Ring Members · S3]]). The Ring's own Expires still applies: "The Ring's own end date also applies: whichever comes first ends their access."
- [ ] *Accept & add to Ring* sends the request id, the `ringId` and the window; **in one transaction** the server creates the connection, adds them as a member of that Ring and records `grantedRingId`. All three or none. Not available yet.
- [ ] No optimistic accept: the sheet shows *Adding…* until the server answers, then opens Connection detail (S9).
- [ ] Motion: the person's card **slides into the chosen Ring** on the sheet; reduced motion fades.
- [ ] *Not now* closes the sheet; the request stays pending.
- [ ] Errors, quiet and specific:
  - the Ring was deleted or isn't mine any more: 404 `E_RING_02`, the list refetches;
  - a block exists either way: 409 `E_RING_MEMBER_04`, "Can't add this person.", never why;
  - not allowed on that Ring (403): "You can't do that here.";
  - they're already in that Ring: 409 `E_RING_MEMBER_01`, treated as done;
  - the request was cancelled, expired or already answered: "This request is no longer open", the sheet closes and the row leaves the inbox.

### S6 · Decline ([[Screen Index#s45|s45]], [[Screen Index#s46|s46]])

**As a** receiver **I want** to decline **so that** the request goes away without a connection.

Acceptance criteria:
- [ ] *Decline* (✕ on the row, or on the sheet) closes the request as **declined**: no connection, no membership. Not available yet.
- [ ] No confirmation; an *Undo* for a few seconds instead.
- [ ] The requester **sees** the decline (S4) and may ask again straight away; to stop that, the receiver blocks them (S13), which never reads as a decline.

### S7 · What the requester gets ([[Screen Index#s17|s17]])

**As a** requester who was accepted **I want** to find their card again **so that** the connection is useful.

Acceptance criteria:
- [ ] The request leaves my Sent list; the card's button reads *Connected*.
- [ ] They appear on **Shared with me** (s17) as a **person** ("Maya Fadel", `!mayafadel`, their photo or initials), never with the Ring's name, colour or type ([[D-14 Shared with me lists people, never the Ring]]). Exists: `GET /rings/shared-with-me` returns one row per person since backend `main` @ `12172c6`, and the app shows it.
- [ ] Their card shows **the version from the Ring they put me in first** when I'm in several ([[D-15 Several Rings per connection, remove or disconnect]]). From Shared with me this exists: the row carries that Ring's `ringId`, which opens their card (`GET /views/ring/:ringId`) and is never shown. Not available yet elsewhere: `GET /views/pin/:pinName` and `GET /views/user/:userId/perspectives` still put the owner's default Ring first.
- [ ] `grantedRingId` reaches me in no response.
- [ ] A notification "Maya accepted your request" opens her card. Not available yet ([[S-96 Notifications Story]]).

### S8 · My contacts ([[Screen Index#s38|s38]], [[Screen Index#s68|s68]])

**As a** user **I want** everyone I'm connected with in one searchable list **so that** I find someone without scanning them twice.

Acceptance criteria:
- [ ] Reached from the **People** tile on Discover (s38) and from **Connections** on Me (s68). Both open Contacts. The Requests inbox (S3) is one tap from its header, "Requests · N" ("Requests · 3"), shown when someone is waiting.
- [ ] `GET /connections?q=&limit=&skip=` lists my connections by display name, paged (`limit` ≤ 50, `meta.total`). Not available yet.
- [ ] Each row: `userId`, `displayName`, `pinName`, photo, when we connected, and **No access** when they're in none of my Rings (after *Remove from Rings*, S11).
- [ ] Search (`q`) matches name or Pin name **within my own connections only**; it never finds strangers. No results: "No one by that name."
- [ ] People I **disconnected**, or who **blocked** me, aren't listed.
- [ ] Empty: "No connections yet. Scan someone to start."
- [ ] A row opens Connection detail (S9).

### S9 · Connection detail ([[Screen Index#s47|s47]])

**As a** receiver **I want** one screen per person **so that** I see where they sit, what they see, and change it.

Acceptance criteria:
- [ ] Header: the person (name, Pin name, initials), "Connected 4 Nov" and how we met when known.
- [ ] **IN RING · VISIBLE TO YOU ONLY**: my **live** Rings only as a **checklist**; a Ring that has ended or not started yet is not listed (decided by Omar Fostok, 2026-11-09) ([[S-16 Ring Members Story|Ring Members · S5]]). Ticked = they're in it, each with its window ("Until removed ›", "Until 12 Nov ›", "Lapsed 12 Nov ›"). Tick adds (`POST /rings/:ringId/members`), untick removes (`DELETE …/members/:userId`), a window opens `PATCH …/members/:userId` (all exist). A move is add, then remove, so they're never in none by accident. Not available yet: one call that says which of my Rings a person is in (today it would be one roster call per Ring).
- [ ] The copy after a change: "What they see just changed." Motion: the chip moves; reduced motion fades.
- [ ] **WHAT THEY CAN SEE**: the fields of the **first** Ring they're in (D-15), the same rule the server uses, not the union of all their Rings. In no Ring: "Nothing: they're a connection without access."
- [ ] **What they share with me**: their card through `GET /views/user/:userId/perspectives` (exists); several perspectives are "View 1 / View 2", never Ring names ([[S-19 View As & Pin Views Story|View As · S5]]). Empty: "Nothing shared with you right now."
- [ ] **Mutual connections** as a count only, "4 mutual connections", never names, never counting a blocked pair, hidden at zero; **events in common** only where we were both visible, hidden until the Events features ship ([[D-23 A count of mutual connections, events where both were visible]]).
- [ ] A member of my Rings who isn't a connection (joined by invitation or code) opens here too, as a member, with no *Disconnect* ([[D-29 Connection detail opens a member who is not a connection]]).
- [ ] *Request meeting* is hidden in the MVP (Meetings is v1). *Introduce* is in the MVP (S17, [[D-38 Introduce is in the MVP|D-38]]); until its endpoint exists it is shown and says "Coming soon" when tapped.
- [ ] The ⋯ menu: *Disconnect* (S11) and *Block* (S13).
- [ ] The screen refetches after every change; a 409 `E_RING_MEMBER_04` on a tick (they blocked me since) reads "Can't add this person."; a 403 reads "You can't do that here."

### S10 · Someone I'm connected with, from the other side ([[Screen Index#s17|s17]], [[Screen Index#s47|s47]])

**As a** user connected both ways (I'm in their Rings and they're in mine) **I want** one person, not two **so that** I'm not confused by two rows.

Acceptance criteria:
- [ ] One connection per pair: Connection detail shows both my Rings for them (S9) and what they share with me.
- [ ] On Shared with me they're one person row however many of their Rings I'm in.

### S11 · Remove from Rings, or Disconnect ([[Screen Index#s47|s47]])

**As a** receiver **I want** to take away access without losing the connection, or to end it **so that** I control both separately.

Acceptance criteria:
- [ ] Unticking a Ring that isn't their last asks nothing: they leave that Ring at once, and "What they see just changed." shows. This is the rule for every place a Ring is unticked; [[S-16 Ring Members Story|Ring Members · S5]] follows it (confirmed by Omar Fostok, 2026-11-11).
- [ ] Unticking the **last** Ring asks: **Remove from Rings** (they stay a connection with no access, listed as *No access*; I can tick a Ring again without a new request) or **Disconnect** (the connection ends, they leave my contacts, getting back in takes a new request) ([[D-15 Several Rings per connection, remove or disconnect]]).
- [ ] *Disconnect* **lives in the ⋯ menu** of Connection detail, beside *Block*, for every connection (one Ring or several); it removes them from all of my Rings first, then ends the connection. A member who isn't a connection has none (D-29) (decided by Omar Fostok, 2026-11-09).
- [ ] **Revoke access** is a button on the page (decided by Omar Fostok, 2026-11-11, from the Nov 2026 design): it asks first ("They're taken out of every Ring of yours they're in and stop seeing what those Rings share. They aren't told."), takes them out of every Ring of mine, then asks the last-Ring question above (*Remove from Rings* keeps the connection, *Disconnect* ends it). So *Disconnect* is reached from the page through Revoke access, and on its own only from ⋯. Then "Access revoked. What they see just changed."
- [ ] Not available yet: the disconnect route. The other person is not told ([[D-26 A disconnect is not announced]]).
- [ ] Either way, nothing reaches the other person beyond losing access: no notification "you were removed".

### S12 · Connections everywhere a person is picked ([[Screen Index#s19|s19]], [[Screen Index#s15|s15]])

**As a** Ring owner **I want** my connections where I add people to a Ring **so that** I don't have to scan people I already know.

Acceptance criteria:
- [ ] **New Ring, step 2** (s19): search my connections (S8's list), picked ones as chips; filters **All** and **No Ring yet** (connections in none of my Rings); each pick is a `POST /rings/:ringId/members` after the Ring is created; skippable ([[S-18 Rings Story|Rings · S4]]). Today the step says connections come later.
- [ ] **A Ring's People tab** (s15): members by name, Pin name and photo, in one request for the whole roster (the members route gives `userId` only today, [[S-16 Ring Members Story|Ring Members · S1]]); a row opens Connection detail (S9). *Move from a Ring* is the reassign route (exists). *Scan someone in* is **not shown** on the People tab: not in the MVP ([[D-28 Scan someone in is not in the MVP]]); hidden rather than disabled (decided by Omar Fostok, 2026-11-09).
- [ ] The People tab's **Waiting on you** shows join requests to that Ring only (invitations and codes, [[S-16 Ring Members Story|Ring Members · S9]]), **not** connection requests: a connection request has no Ring until I choose one (S5).

### S13 · Block and unblock ([[Screen Index#s44|s44]], [[Screen Index#s47|s47]], [[Screen Index#s68|s68]])

**As a** user **I want** to block someone so they lose every view of me at once, and to undo it later **so that** I'm safe without a fuss.

Acceptance criteria:
- [ ] *Block* is in the ⋯ menu on their card (s44) and on Connection detail (s47), with a confirmation: "Block Maya? She stops seeing every Ring of yours and can't ask to connect. She isn't told."
- [ ] `POST /blocks/:userId`: their memberships in my Rings and mine in theirs end, the connection closes, pending requests between us close. Not available yet; `UserBlock` is already honoured by the access engine.
- [ ] From then on each of us reads the other as "This profile isn't available to you" (S1); a request between us fails the same way (S2); nothing says "blocked".
- [ ] **Blocked people** on Me (s68): the list with *Unblock* (`DELETE /blocks/:userId`). Unblocking **restores nothing**; a new request is needed. Empty: "You haven't blocked anyone."

### S14 · Counts ([[Screen Index#s68|s68]], [[Screen Index#s38|s38]])

**As a** user **I want** honest numbers **so that** I trust them.

Acceptance criteria:
- [ ] Me shows **N connections**: accepted, each person once; *Remove from Rings* still counts, *Disconnect* doesn't; pending, declined and expired requests don't ([[S-03 Counts Story|Counts · S11]]). **Hidden, not "0" and not a sample**, until the backend has connections. The app already shows no connections count on Me (the sample "218" is gone).
- [ ] Home shows no connection count ([[S-03 Counts Story|Counts · S4]]).
- [ ] The pending incoming count (S3) on the People tile.

### S15 · After an event ([[Screen Index#s62|s62]]) · v1

**As a** receiver closing an event **I want** to place the people I met before the Event Ring ends **so that** none of them is lost.

Acceptance criteria:
- [ ] *Review N* walks through the pending requests created during the event's window, one S5 sheet each; *Not now* skips. Out of the MVP with the Events features; listed so the routes are built to allow it.
- [ ] Whatever happens to the Event Ring, the people stay in my contacts; only their access changes.

### S16 · When the account or the Pin name changes

**As a** user **I want** connections to follow the person, not a name **so that** nothing points at the wrong person.

Acceptance criteria:
- [ ] Connections and requests are kept by **user id**, never by Pin name; a new Pin name shows everywhere on the next fetch.
- [ ] A Pin name given up is free at once ([[D-06 Yearly rename, old name freed, case-insensitive]]): a saved `!pinname` may lead to someone else; a stale recent search shows the neutral 404 (S1).
- [ ] **Deleting an account** ends its connections, closes its requests both ways and its blocks; the other person loses the row without being told ([[D-25 A deleted account's connections, requests and blocks end silently]]).
- [ ] Signing out keeps everything on the server; only the phone's caches clear.

### S17 · Introduce ([[Screen Index#s47|s47]]) · MVP

In the MVP since 2026-11-11, by Omar Fostok ([[D-38 Introduce is in the MVP|D-38]]).

**As a** user connected with two people **I want** to introduce one to the other **so that** they can connect through me without scanning each other.

Acceptance criteria:
- [ ] *Introduce* on Connection detail (S9) picks a second person from my contacts (S8's list, my own connections only).
- [ ] **Screen:**
  - The app shows *Introduce* on s47 today. Tapping it says "Coming soon", and nothing is sent.
  - It keeps that state until the endpoint below exists.
- [ ] **Backend:**
  - Not available yet: an Introduce endpoint. It takes the two people's ids, which come from my connections only, never a stranger.
  - It refuses a pair with a block, either way, quietly, as S13.
  - It reveals nothing either person doesn't already share with the other. No Ring name and no `ringId` ever goes out.
- [ ] **What each person receives** (a connection request made on someone's behalf, or a suggestion to connect) is not written yet ([[#Open questions]]). The endpoint's shape waits on it.

### S18 · Accept into several Rings ([[Screen Index#s46|s46]])

**As a** receiver **I want** to put the person in more than one of my Rings when I accept **so that** I don't have to add them to the second Ring afterwards ([[D-63 Accept puts a person in several Rings at once]], amending [[D-15 Several Rings per connection, remove or disconnect|D-15]]).

Acceptance criteria:
- [ ] On the accept sheet (S5), the Rings are **ticks**, not a single choice: my default Ring is ticked to start, and I may tick more. **At least one** Ring is required; with none ticked the button is disabled.
- [ ] The button says how many: **"Accept & add to Ring"** for one, **"Accept into 2 Rings"** for more.
- [ ] Each ticked Ring may have its own optional **Starts** and **Expires** (S5's window, per Ring).
- [ ] Accepting sends the request id and the list of Rings with their windows; **in one transaction** the server creates the connection and every membership: **all or none**. One Ring that fails (deleted, not mine, a block) fails the whole accept with S5's errors, and nothing is created.
- [ ] Which Ring counts as the one they were put in first (`grantedRingId`, the card the requester sees, S7): the first Ring of the list, unless the backend moves it to a list (D-63's change to BD-14). `grantedRingId` still reaches the requester in no response.
- [ ] Adding or removing Rings later on Connection detail (S9, S11) is unchanged.
- [ ] Not available yet: `POST /connections/requests/:id/accept` takes one `ringId` today ([[BD-14 Connections Backend Delivery|BD-14]]).

### S19 · Delete a request ([[Screen Index#s45|s45]], [[Screen Index#s46|s46]])

**As a** receiver **I want** to delete a request I don't want **so that** it leaves my list at once, with nothing to undo ([[D-64 A deleted request shows as declined]]).

Acceptance criteria:
- [ ] A **bin** on each incoming row (s45) and on the accept sheet (s46). It asks first: **"Delete this request?"** · "It leaves your list. {name} will see it wasn't accepted." · **Delete**.
- [ ] Delete leaves my list **at once, with no undo** (unlike Decline's *Undo*, S6, which stays as it is).
- [ ] **For the sender it is the same as a decline:** their card and Sent read **"Not accepted"** (S2, S4, [[D-13 The requester sees a declined request|D-13]]), Sent keeps it for 30 days ([[D-27 Sent keeps declined and expired requests for 30 days|D-27]]), and they may ask again at once ([[D-17 Requests expire after 30 days, optional note, ask again at once|D-17]]). To stop that, I block them (S13).
- [ ] It is the decline call (`POST /connections/requests/:id/decline`) made without the phone's undo hold; no new status. The backend confirms it needs nothing more (D-64).

### S20 · Add them back ([[Screen Index#s17|s17]])

**As a** person someone shared a Ring with **I want** to share one of my Rings back in one tap **so that** they see me too, without a request either of us must answer ([[D-65 Add back places them straight into your Ring]]).

Acceptance criteria:
- [ ] On **Shared with me** (s17), a section **"Added you · add them back?"** lists the people who share a Ring with me but are in **none of my Rings**, each as a person (name, Pin name, photo), never with their Ring's name ([[D-14 Shared with me lists people, never the Ring|D-14]]).
- [ ] **Add back** opens a picker of my live Rings; picking one places the person **straight into it**, with no accept step, as an owner add does today (`POST /rings/:ringId/members { userId }`, [[S-16 Ring Members Story]]). They are **not told the Ring's name** ([[D-18 Ring names shown when joined knowingly|D-18]]): it is a placed membership.
- [ ] After Add back the person leaves the section and shows in the list as **connected**, with no button. People already in one of my Rings always show that way.
- [ ] Add back gives them access to my card only; it changes nothing about what they share with me.
- [ ] Not available yet: `GET /rings/shared-with-me` carries no person id and no "already in one of my Rings" flag ([[BD-14 Connections Backend Delivery|BD-14]], [[BD-11 Rings Backend Delivery|BD-11]]); `POST /rings/:ringId/members` exists ([[BD-09 Ring Members Backend Delivery|BD-09]]; no change expected, the backend confirms).
- [ ] Not decided yet (D-65, *Still open*): whether the person is told someone shared back ([[F-39 Notifications]]).

## States and motion the design asks for

- **s44:** resolved card; *Connect* → *Sending…* → *Requested*; *Not accepted* / *Request expired* + *Connect* again; *Connected*; *Accept* (they asked me); not available (neutral 404); my own card (preview, no *Connect*).
- **s45:** Incoming · N / Sent · N; a row with where from and the note; Sent rows with *Pending*, *Not accepted*, *Request expired*; empty per tab; a row leaving after an answer; *Undo* after a decline.
- **s46:** the Ring list with one picked; the note; the window; *Adding…*; the card sliding into the Ring; the four errors of S5.
- **s47:** loading; the checklist with windows; the last-Ring choice; "What they see just changed"; what they share with me; *No access*.
- **Contacts:** list, search with no results, empty, *No access* marker.
- **Me:** the connections count hidden until real; Blocked people.
- Photos come as `avatarUrl`, a signed link that lives 15 minutes, never as `avatarFileId` ([[D-16 Files load from signed links that expire in 15 minutes]]); initials when there is no photo.
- Reduced motion: every slide becomes a fade.

## Where the design disagrees (for the designer)

| Screen | What's drawn | What the decisions need |
|---|---|---|
| s44, s42 | *Connect* opens s46, the **receiver's** accept sheet | *Connect* sends a request on the spot and turns into *Requested* (S2) |
| s44 | No note field | A note, up to 200 characters, with a counter (D-17) |
| s44 | Only the resolved card | *Requested*, *Not accepted*, *Request expired*, *Connected*, *Accept*, not available, my own card |
| s45 | *Sent · 5* goes nowhere; no note; no *Undo* | A Sent list with *Pending* / *Not accepted* / *Request expired*, *Cancel*, *Connect* again (D-13, D-17); the note on incoming rows |
| s46 | A full screen | The brief asks for a bottom sheet; either is fine, but one is needed. Plus the note, the window, *Decline* |
| s47 | Only *Revoke access* | The checklist, windows, *Remove from Rings* / *Disconnect* (D-15), *Disconnect* and *Block* in ⋯; *Revoke access* kept on the page, leading to the D-15 choice (S11, 2026-11-11) |
| s47 | "2 events in common", "4 mutual connections · Omar, Lina…" | A count, no names; events hidden until Events ship (D-23) |
| s17 | Ring names ("Acme Team") | People, never the Ring (D-14) |
| s15 | "Waiting on you" shows scans of my badge in a Ring | Join requests to that Ring only (S12) |
| s62 | *Review 4* as a group | One s46 sheet per person (S15) |
| s68 | "218 connections", no Contacts, no Blocked | Count hidden until real; Contacts and Blocked people entries |
| — | Contacts list, Blocked people: not drawn | Both needed for the MVP (S8, S13) |

## What the backend has to build

Not available yet, in the order the journey needs them:

1. **Addressing** by `{ qrToken }` or `{ pinName }` ([[D-10 Connect sends what the requester already has]]) and the QR resolve `GET /views/qr/:token` ([[S-37 Badge & QR Story]]).
2. **Requests:** `POST /connections/requests { to, note? }`; `GET /connections/requests?direction=incoming|sent` with the person, `status`, `note`, `createdAt`, where from; `DELETE /connections/requests/:id`; the 30-day expiry; no duplicate while pending.
3. **Accept and decline:** `POST /connections/requests/:id/accept { ringId, startsAt?, expiresAt? }` (one transaction: connection, membership, `grantedRingId`) and `…/decline`.
4. **Contacts:** `GET /connections?q=` with the person and *no access*; one call for which of my Rings a person is in.
5. **Disconnect:** a route; and whether the other person is told.
6. **Blocks:** `POST/DELETE /blocks/:userId`, `GET /blocks`; ending memberships both ways and pending requests.
7. **Names on the roster:** `displayName`, `pinName`, `avatarUrl` per `RingMemberEntity`, or one join call.
8. **First-Ring order:** `/views/pin` and the perspectives return the oldest membership first (D-15), not the default Ring (Shared with me already does, through the row's `ringId`).
9. **Counts:** connections on Me; pending incoming.
10. **Notifications:** request received, accepted (push carries no profile fields or Ring names).
11. **Request error codes** (none defined yet): not found, already connected, already pending, no longer open.
12. **Introduce** (S17, D-38, in the MVP): an endpoint that introduces one of my connections to another, once what it sends is written.

Shipped since the rewrite: **Shared with me as people** (D-14), backend `main` @ `12172c6`.

## Rules the backend already enforces

- A block is mutual and overrides membership both ways ([[Ring Access Model]]); `POST /rings/:ringId/members` refuses a blocked pair with 409 `E_RING_MEMBER_04`.
- "Not shared", "blocked" and "no such Pin" are one 404 (`E_RING_ACCESS_01`); a Ring not live is `E_RING_ACCESS_02` with the same message.
- `RingProfileViewEntity` carries no `userId`, `ringId` or owner id.
- Members are managed only by the owner or a delegated admin at `MEMBER_MANAGER` level (403 `E_RING_05`).
- Re-adding someone removed or lapsed reactivates their membership; reassign moves them in one transaction (both Rings must have the same owner, 400 `E_RING_07`); remove marks the row `REMOVED`, never deletes it.
- The owner can't add themselves (400 `E_RING_MEMBER_03`); an active member again is 409 `E_RING_MEMBER_01`.
- Access is checked on every request against both windows, the Ring's and the membership's.

## Open questions

- Decided 2026-11-04 by Omar Fostok: [[D-10 Connect sends what the requester already has]] (S2), [[D-23 A count of mutual connections, events where both were visible]] (S9), [[D-24 One pending request per pair]] (S2), [[D-25 A deleted account's connections, requests and blocks end silently]] (S16), [[D-26 A disconnect is not announced]] (S11), [[D-27 Sent keeps declined and expired requests for 30 days]] (S4), [[D-28 Scan someone in is not in the MVP]] (S12), [[D-29 Connection detail opens a member who is not a connection]] (S9, S12).
- **Introduce** (s47, S17): in the MVP ([[D-38 Introduce is in the MVP|D-38]], decided 2026-11-11 by Omar Fostok). Still open: what it sends, a connection request on someone's behalf or a suggestion to both, and what each person sees. The endpoint waits on the answer.
- **Auto-accept on the badge** (s34): answered 2026-12-21 by [[D-60 Auto-accept is a per-Ring switch, off by default]]: a per-Ring switch, off by default; Connect by a scanned code with it on is accepted into that Ring as a placed membership ([[S-37 Badge & QR Story|Badge & QR · S17]]).
- Decided 2026-12-21 by Omar Fostok: [[D-63 Accept puts a person in several Rings at once]] (S18), [[D-64 A deleted request shows as declined]] (S19), [[D-65 Add back places them straight into your Ring]] (S20). Still open (D-65): whether the person is told someone shared back.
- The suggested Ring on s46: [[S-89 Gemma AI Story|Gemma AI · S7]]; the default Ring until then.

## Log

- 2026-11-08 · `tickets/pm/M-02-connections/F-14-connections/S-23-backend-12172c6` · updated for backend `main` @ `12172c6`: Shared with me returns people (S7), its first-Ring card from the row's `ringId` while `/views/pin` and the perspectives still put the default Ring first; photos as `avatarUrl` (D-16); the sample "218" already gone from the app; the story stays approved (records what shipped)
- 2026-11-04 · flagged [[BD-09 Ring Members Backend Delivery]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[BI-05 Ring Access Engine Backend Integration]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[BI-06 Ring Members Backend Integration]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[BI-09 View As & Pin Views Backend Integration]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[D-13 The requester sees a declined request]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[D-14 Shared with me lists people, never the Ring]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[D-15 Several Rings per connection, remove or disconnect]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[D-17 Requests expire after 30 days, optional note, ask again at once]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[F-03 Counts]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[F-14 Connections]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[FR-03 Counts Frontend Requirements]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[FR-08 Ring Access Engine Frontend Requirements]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[FR-09 Ring Members Frontend Requirements]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[FR-11 Rings Frontend Requirements]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[FR-12 View As & Pin Views Frontend Requirements]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[FR-14 Connections Frontend Requirements]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[FR-16 Delegated Admins Frontend Requirements]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[FR-17 Ring Invitations & Join Frontend Requirements]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[FR-18 Badge & QR Frontend Requirements]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[FR-19 Discover Hub & Search Frontend Requirements]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[FR-20 PinCast & Nearby Frontend Requirements]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[FR-22 Events Before Frontend Requirements]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[FR-25 Post-Event Frontend Requirements]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[ND-10 How Connect addresses the scanned person]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[ND-13 Whether the requester sees a declined request]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[ND-14 Connection-granted Ring on Shared with me]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[ND-15 One Ring or several per connection]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[ND-17 Request expiry, note and asking again]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[ND-23 Mutual connections and events in common]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[S-15 Ring Access Engine Story]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[S-16 Ring Members Story]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[S-18 Rings Story]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[S-19 View As & Pin Views Story]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[S-31 Delegated Admins Story]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[S-37 Badge & QR Story]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[S-49 Events Before Story]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[S-62 Post-Event Story]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[Status Report 2026-10-15]]: S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.
- 2026-11-04 · flagged [[FR-14 Connections Frontend Requirements]]: S-23's open questions are decided (D-24 to D-29): one pending request per pair, a crossing request answers 409 with the other request's id (D-24); a deleted account's connections, requests and blocks end silently (D-25); a disconnect is not announced (D-26); Sent keeps declined and expired rows 30 days, no reminder (D-27); Scan someone in stays disabled, not in the MVP (D-28); s47 opens a member who isn't a connection, connectedAt null, no Disconnect (D-29). Move these rows out of Blocked by.
- 2026-11-04 · flagged [[BD-14 Connections Backend Delivery]]: S-23's open questions are decided (D-24 to D-29): one pending request per pair, a crossing request answers 409 with the other request's id (D-24); account deletion ends connections, requests and blocks silently (D-25); DELETE /connections/:userId sends no notification (D-26); the Sent list drops declined and expired requests 30 days after they ended (D-27); no POST /rings/:ringId/members { qrToken } in the MVP (D-28); GET /connections/:userId answers a member who isn't a connection with connectedAt null (D-29).
- 2026-11-08 · flagged [[FR-14 Connections Frontend Requirements]]: S-23 updated for backend main 12172c6: GET /rings/shared-with-me returns people (S7), the card opening from the row's ringId; photos are avatarUrl, a signed link (D-16), never avatarFileId: the request, contact and blocked rows should ask for avatarUrl; /views/pin and the perspectives still put the default Ring first
- 2026-11-09 · `tickets/pm/M-02-connections/F-14-connections/S-23-request-states-and-rings` · decided by Omar Fostok: the request states read "Not accepted" and "Request expired" (S2, S4, states, design table); Connection detail lists my live Rings only (S9); *Scan someone in* is not shown on the People tab, hidden rather than disabled (S12, D-28). The story stays approved
- 2026-11-09 · flagged [[D-28 Scan someone in is not in the MVP]]: Scan someone in is now hidden on the People tab, not shown disabled
- 2026-11-09 · `tickets/pm/M-02-connections/F-14-connections/S-23-disconnect-in-menu` · S9, S11: Disconnect lives in the ⋯ menu of Connection detail beside Block, for every connection, never a button on the page; decided by Omar Fostok, the story stays approved. The other three decisions of the same message are already recorded (previous entry)
- 2026-11-09 · flagged [[FR-14 Connections Frontend Requirements]]: s47 Disconnect lives in the ⋯ menu beside Block, for every connection, never a button on the page
- 2026-11-11 · `tickets/pm/M-02-connections/F-14-connections/S-23-design-nov-2026` · from the Nov 2026 design, decided by Omar Fostok: S11 Revoke access stays a button on s47, asks first, removes from every Ring, then the D-15 last-Ring choice (as the app does, FD-13); unticking a Ring that isn't the last asks nothing, the rule S-16 S5 now follows. The story stays approved
- 2026-11-11 · flagged [[FR-14 Connections Frontend Requirements]] (FD-13's deviation line is for /frontend to clear once its merge lands): S11 Revoke access on s47 is now the story, not a deviation; unticking a non-last Ring asks nothing
- 2026-11-12 · `tickets/pm/M-02-connections/F-14-connections/S-23-app-778d9b4` · decided by Omar Fostok 2026-11-11, app 778d9b4:
  - S8: Discover's People tile opens Contacts, with "Requests · N" in its header.
  - S17 Introduce added, in the MVP per D-38: the screen shows "Coming soon" until its endpoint exists, and the backend needs it (backend list item 12). What it sends is an open question.
  - The app's wording kept: "Can't add this person.", "…whichever comes first ends their access.", "You can't do that here.", "You haven't blocked anyone.", "Nothing shared with you right now." (S5, S9, S13).
  - Cleared the D-38 flag, and FD-13's 2026-11-09 Revoke-access flag (S11 already matches).

  The story stays approved.
- 2026-11-12 · flagged [[FR-14 Connections Frontend Requirements]]: S17 Introduce is an MVP part needing an endpoint; S8 People tile opens Contacts; the wording above
- 2026-11-12 · flagged [[BD-14 Connections Backend Delivery]]: S17 Introduce needs an endpoint (backend list item 12), its shape waiting on what Introduce sends
- 2026-11-17 · `tickets/pm/M-04-discovery/F-19-discover-hub/S-42-open-questions` · brought to [[D-41 Discover searches people by part of their Pin name|D-41]] (decided by Omar Fostok 2026-11-17):
  - S1: by Pin name is now Discover's search by part of a Pin name. A card opens only for someone who has me in a Ring; others show name, photo and *Connect*. My own Pin name is never listed.
  - S2: Connect from a Discover result sends `{ pinName }` with "Request sent." and Requested; "Asked to connect" with Accept opens S5.

  Cleared the D-41 flag. The story stays approved (the request routes are unchanged); say if it should go back to draft
- 2026-12-21 · S18 *Accept into several Rings* ([[D-63 Accept puts a person in several Rings at once|D-63]]), S19 *Delete a request* ([[D-64 A deleted request shows as declined|D-64]]) and S20 *Add them back* ([[D-65 Add back places them straight into your Ring|D-65]]) added (app-ready plan items 12–14); S5 points to S18; the open question on the badge's auto-accept answered by [[D-60 Auto-accept is a per-Ring switch, off by default|D-60]]. New scope approved by Omar Fostok 2026-12-21, so the story stays approved
- 2026-12-21 · flagged [[FR-14 Connections Frontend Requirements]]: S18 Accept into several Rings, S19 Delete a request and S20 Add them back written and approved
