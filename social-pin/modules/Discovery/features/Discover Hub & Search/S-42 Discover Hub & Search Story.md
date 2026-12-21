---
id: S-42
type: story
module: discovery
feature: discover-hub
status: approved
scope: feature
screens: [s38, s44, s68]
approvedBy: "Omar Fostok"
approvedAt: 2026-12-21
owner: "Omar Fostok"
related: ["D-62 Signed-in people may open a stranger's Core Ring", "S-15 Ring Access Engine Story", "F-22 Events Before", "GET /search/pin-names", "GET /events", "D-41 Discover searches people by part of their Pin name", "D-37 Discover opens a Pin by its exact Pin name in the MVP", "D-15 Several Rings per connection, remove or disconnect", "S-01 Account Story", "S-23 Connections Story", "S-29 Companies Story", "F-12 View As & Pin Views", "F-14 Connections", "F-15 Companies", "F-20 PinCast & Nearby", "F-36 Gemma AI"]
created: 2026-10-18
updated: 2026-12-21
tags: [story, story/approved, module/discovery, layer/business]
---

# Discover Hub & Search · User Story

**Feature:** [[F-19 Discover Hub & Search]] · **Status:** Approved 2026-11-17 by Omar Fostok, as rewritten that day to [[D-41 Discover searches people by part of their Pin name|D-41]] with Q1–Q4; Q5–Q7 added 2026-11-23; S8 and the D-62 changes approved 2026-12-21 by Omar Fostok · **Frontend Requirements:** [[FR-19 Discover Hub & Search Frontend Requirements]] · **API Integration:** [[BI-19 Discover Hub & Search Backend Integration]] (the exact-name lookup, and the search on backend `main`; Connect from a stranger's row not yet, [[B-30 Connect from a Discover search row is refused for a person you can't already open|B-30]]) · **Design:** [Discover search, 8 screens](https://claude.ai/artifact/VtuKA2ezgz1snhMbBUmSbd)

Discover is the tab for finding someone on purpose: a person whose Pin name you know or partly remember, an event, a company, an exhibitor, the people around you. You type part of a Pin name and see who matches. Someone who has you in one of their Rings opens as their card. Anyone else shows the name and photo they signed up with, and a Connect button; since 2026-12-21 a tap opens their **Core Ring** when they let strangers see it ([[D-62 Signed-in people may open a stranger's Core Ring|D-62]]), and nothing else they share in their Rings.

**In the MVP** ([[D-41 Discover searches people by part of their Pin name|D-41]], decided 2026-11-17 by Omar Fostok, replacing [[D-37 Discover opens a Pin by its exact Pin name in the MVP|D-37]]'s exact-name rule): S1–S5, and S8 (suggestions while typing, added 2026-12-21). **Later** (D-37, unchanged): Gemma queries (S6), matching imported contacts (S7), and a business Pin opening its company screen.

## Persona

A **personal user** with a name in mind ("she's `!tarek…` something") or a goal in mind (find the event, start a PinCast), opening the Discover tab (s38). Also a **visitor at an event** reaching the exhibitors list from here. And **the person being searched for**, who decides whether strangers can find them (S5).

## Stories

### S1 · The hub ([[Screen Index#s38|s38]])

**As a** user opening Discover, **I want** one screen with a search field and the entry points, **so that** I reach the right tool in one tap.

Acceptance criteria:
- [ ] Top: the field **"Search by Pin name"** (it searches Pin names only; Gemma is later, S6). Below it, two cards: *PinCast* ("{count} nearby — go visible to see them", → [[Screen Index#s39|s39]]) and *Import contacts* ("LinkedIn, phone, a card"). Then **RECENT SEARCHES** (S3) and **BROWSE**: *People*, *Events*, *Companies*, *Exhibitors*.
- [ ] *People* opens Contacts, with "Requests · N" when someone is waiting ([[S-23 Connections Story|Connections · S8]]). *Events* switches to the Events tab, *Companies* opens My companies ([[Screen Index#s72|s72]]), and *Exhibitors* opens the exhibitors list ([[Screen Index#s54|s54]]).
- [ ] Entries for features not built yet are shown, not hidden: *Import contacts* says "Coming soon" and doesn't open (S7).
- [ ] Recent searches render under the field when there is at least one; while a search is shown (S2), they are hidden.

### S2 · Search by part of a Pin name ([[Screen Index#s38|s38]] → [[Screen Index#s44|s44]])

**As a** user who knows or partly remembers someone's Pin name, **I want** to type part of it and see who matches, **so that** I can open their card or ask to connect.

Acceptance criteria:
- [ ] The search runs **as I type, from 3 letters**. A leading `!` or `@` is ignored, and case doesn't matter. It matches Pin names only, never display names or anything shared in a Ring.
- [ ] **The letters may be anywhere in the Pin name** (`rek` finds `!tareknassar`). **People who have me in one of their Rings come first** (Q1).
- [ ] **A full Pin name typed** is listed first; no card opens by itself. A tap on a connected person opens their card; a tap on someone I'm not connected with opens their **Core Ring** when their "Strangers can see my Core Ring" switch is on (`canOpenCard: true`), and otherwise does nothing, only Connect working (Q2, amended by D-62).
- [ ] Results come **20 per page**; the next page loads when I reach the bottom of the list (S4).
- [ ] **Every row shows the account name and photo from sign-up**, the Connected row included, never a Ring's: a Ring's name or photo in the list would say which Ring I'm in (Q5). The card (s44) shows the Ring's.
- [ ] **Four kinds of row:**
  - **Connected**: someone who has me in one of their Rings. The row shows their sign-up name and photo, and a tap opens their card (s44), which shows the name and photo of the Ring I'm in.
  - **Not connected**: only their account name and photo (from sign-up, nothing from their Rings), their Pin name, and **Connect**. A tap opens their **Core Ring**, read-only with Connect, when their switch is on ([[S-15 Ring Access Engine Story|Ring Access Engine · S9]], [[D-62 Signed-in people may open a stranger's Core Ring|D-62]]); with it off, the row doesn't open. Not available yet: stranger rows carry `canOpenCard: false` today.
  - **Requested**: after I tap Connect, or when my request is already waiting, the button reads **Requested** and does nothing more.
  - **Asked to connect**: someone who sent me a request shows "Asked to connect" with **Accept**. Accept accepts their request as on [[S-23 Connections Story|Connections · S5]], and the row becomes Connected.
- [ ] **Connect** sends the normal connection request ([[S-23 Connections Story|Connections · S2]]), and "Request sent." confirms it (S4). Not available yet for a stranger's row (one that doesn't open a card): the request is refused today, [[B-30 Connect from a Discover search row is refused for a person you can't already open|B-30]].
- [ ] **No photo:** a person outline. **No name:** the Pin name is shown as the name.
- [ ] **Never shown:** blocked people, whichever side blocked, and myself.
- [ ] **Who is found** is set by S5: anyone, unless they turned off "Let people find me by Pin name". Then only people already in their Rings find them.
- [ ] Outside production builds only, demo people (they have no account) can appear and open their sample card. A production build never shows demo people.
- [ ] Later (D-37): a company or exhibitor Pin name (for example `!vertexlabs`) opening its own screen (s55). In the MVP every card opens on s44.

### S3 · Recent searches ([[Screen Index#s38|s38]])

**As a** user, **I want** my recent searches kept, **so that** a person I looked up last week is one tap away.

Acceptance criteria:
- [ ] Only people whose card opened are kept: newest first, one per name, at most 20. Typed text and people I only saw in the results are never kept.
- [ ] Each entry shows the Pin name and the display name at the time. Tapping opens that person again, read afresh, since what they share may have changed.
- [ ] Swipe to remove one; *Clear all* empties the list.
- [ ] **Kept on this phone, per user.** The list is tagged with the signed-in user, so another account on the phone reads none of it, and it is forgotten on sign-out. It isn't synced across devices: the API has no list.
- [ ] An entry that no longer opens stays in the list with the neutral message "This Pin isn't available to you"; it is not removed automatically.

### S4 · The search's states ([[Screen Index#s38|s38]])

**As a** user, **I want** the search to say what it is doing, **so that** I'm never left looking at a blank list.

Acceptance criteria:
- [ ] **Fewer than 3 letters:** no search runs, and a hint says to type at least 3 letters.
- [ ] **Searching:** shimmer rows stand in for the results.
- [ ] **No matches:** "No Pin names match …", with what I typed.
- [ ] **No connection** (offline, no answer): said in place of the results, with **Try again**.
- [ ] **The next page:** shimmer rows under the results while it loads (Q7). If it fails, a row there says so and lets me try again, and the results already shown stay.
- [ ] **Request sent.:** a short confirmation after Connect; the row then reads Requested.
- [ ] **Too many searches:** past the limit on how many searches one person can make, "Too many searches, try again in a minute" in place of the results (Q4).

### S5 · "Let people find me by Pin name" (Me › Privacy, [[Screen Index#s68|s68]])

**As a** person who could be found, **I want** to choose whether strangers can find me by my Pin name, **so that** I decide who reaches me.

Acceptance criteria:
- [ ] A switch, **"Let people find me by Pin name"**, on the Privacy screen (Me › Privacy, [[S-01 Account Story|Account · S1]]), under **PEOPLE**. On by default. No "NEW" tag on it (Q6).
- [ ] Under it, what a stranger sees: my account name and photo from sign-up and a Connect button, and my **Core Ring** if I let strangers see it ("Strangers can see my Core Ring", on by default, [[S-15 Ring Access Engine Story|Ring Access Engine · S9]]); never anything from my other Rings. Where that second switch sits, and whether it merges with this one, is not decided yet (D-62, *Still open*).
- [ ] **On:** anyone can find me in Discover (S2).
- [ ] **Off:** only people already in my Rings find me. I disappear from new searches **at once** (Q3).
- [ ] Blocked people never find me, whichever way the switch is set.

### S6 · Ask Gemma ([[Screen Index#s38|s38]]) · later (D-37)

**As a** user, **I want** to ask the same field a question ("who did I meet at TechSummit?"), **so that** discovery works in my words.

Acceptance criteria:
- [ ] A query that does not start with `!` is treated as a Gemma prompt and opens the assistant sheet.
- [ ] Not available yet, and not in the MVP: the field searches Pin names only, and nothing is sent to Gemma.

### S7 · Import contacts ([[Screen Index#s38|s38]] → [[Screen Index#s03|s03]]) · later (D-37)

**As a** user, **I want** to find which of my phone contacts are on Social Pin, **so that** I can connect with people I already know.

Acceptance criteria:
- [ ] Contacts permission is requested on the tile, with a sentence saying that only hashed emails and phone numbers leave the device.
- [ ] Results list only the matches, shown as in S2 (a card for someone who has me in a Ring, name, photo and Connect for others); nobody who is not in my contacts is ever listed.
- [ ] The matching (hashed emails and phone numbers against users) needs a privacy review before it ships.
- [ ] Not available yet, and not in the MVP: the *Import contacts* card says "Coming soon" and doesn't open s03 until the privacy review is done.

### S8 · Suggestions while typing ([[Screen Index#s38|s38]])

**As a** user typing in Discover **I want** the people and events that match to show under the field as I type **so that** I reach the one I mean before I finish typing.

Acceptance criteria:
- [ ] **From 3 letters**, as I type (300 ms after the last keystroke, as S2), a suggestion list opens under the field with two groups:
  - **PEOPLE**: the first 3 matches from `GET /search/pin-names?q=&limit=3`, each row as in S2 (sign-up name and photo, Pin name, relationship, Connect or Accept), in S2's order;
  - **EVENTS**: the first 3 matches from `GET /events?view=discover&q=&limit=3` (published, not ended), each with its name, date and city; a tap opens the event ([[F-22 Events Before]]).
- [ ] **See all people** under PEOPLE opens the full results (S2) for what I typed; **See all events** opens the Events tab searching the same words.
- [ ] A group with no match is left out; with no match in either, "No Pin names or events match …" (S4's wording, widened).
- [ ] The two groups load on their own: one that fails or is slow doesn't hold the other back; a failed group shows "Couldn't load" with **Try again** in its place.
- [ ] **Recent searches stay on the phone** (S3, [[D-37 Discover opens a Pin by its exact Pin name in the MVP|D-37]]): opening a person's card from a suggestion keeps them, as S3 says; events and typed text are never kept.
- [ ] The search limit (S4, `E_SEARCH_02`) counts each people search; past it, PEOPLE shows "Too many searches, try again in a minute" and EVENTS still shows.
- [ ] Fewer than 3 letters: no suggestions, and recent searches show (S1).
- [ ] People exist today (`GET /search/pin-names`, [[BD-19 Discover Hub & Search Backend Delivery|BD-19]]). For events, `q` exists on `GET /events`; the backend confirms it matches part of an event's name from 3 letters, as people do, or says what it matches (the small backend part).

## States and motion the design asks for

- State: the hub with recent searches, fewer than 3 letters, searching (shimmer), results, the next page loading (shimmer rows) or failing, no matches, no connection with Try again, Request sent., the Privacy switch. The 8 screens are in the [design](https://claude.ai/artifact/VtuKA2ezgz1snhMbBUmSbd).
- Motion: the brief gives the hub no signature motion; opening a card reuses the profile-card reveal of the scan flow (QR-to-person) in its reduced form; tiles use the standard push transition.

## What the decision allows

- **Search by part of a Pin name**, and only by Pin name: as you type, from 3 letters, 20 per page (D-41).
- **Anyone can be found,** unless they turned the switch off (S5). Off, only people already in their Rings find them.
- **A stranger sees the account name and photo** from sign-up, the Pin name, and their relationship to me (Connect, Requested, Asked to connect); **and their Core Ring, read-only, when they let strangers see it** ([[D-62 Signed-in people may open a stranger's Core Ring|D-62]], amending D-41's rule 3). Nothing from any other Ring.
- **A card opens for someone who has me in one of their Rings,** with what that Ring shows me, **or a stranger's Core Ring** as above. Which Ring it is is never said: the view of my oldest live membership in their Rings ([[D-15 Several Rings per connection, remove or disconnect|D-15]], [[F-12 View As & Pin Views]]).
- **Blocked people never appear,** whichever side blocked, and I never see myself.
- The Pin-name availability check (`GET /profiles/pin-name/:pinName/availability`) is for choosing a Pin name; Discover never uses it.

## What the backend has to build

What exists today is `GET /views/pin/:pinName`: an exact name, answered only when I'm in one of that person's Rings ([[BI-19 Discover Hub & Search Backend Integration|BI-19]]). The search needs:

1. A search by part of a Pin name, paged 20 at a time. The letters match anywhere in the Pin name. People who have the searcher in a Ring come first, and a full Pin name match is listed first (Q1, Q2).
2. Each result carries:
   - the Pin name;
   - the account name and photo from sign-up, on every row, never a Ring's (Q5);
   - the relationship to me (connected, requested, asked me);
   - whether the row opens a card.
3. Blocked people (either side), the searcher, and people with the switch off who don't have the searcher in a Ring are never returned.
4. The setting "Let people find me by Pin name" on the account, on by default, read and changed from Me › Privacy. Turned off, it applies to the next search at once (Q3).
5. Connect and Accept from a result use the connection request routes of [[S-23 Connections Story|S-23]].
6. A limit on how many searches one person can make, for example about 30 a minute; the exact number is the backend's. Over it, an answer the app shows as "Too many searches, try again in a minute" (Q4).

## Decided in this story

Answers to the open questions D-41 left, decided by Omar Fostok 2026-11-17 (Q1–Q4); the row's name and photo and two design choices, decided by Omar Fostok 2026-11-23 (Q5–Q7).

| # | Question | Decided |
|---|---|---|
| Q1 | Matching and order | The letters may be anywhere in the Pin name. People who have me in a Ring come first (S2). |
| Q2 | A full Pin name typed | Listed first, no card opens by itself. A tap opens a connected person's card; a tap on someone not connected does nothing, only Connect works (S2). **Amended 2026-12-21** by [[D-62 Signed-in people may open a stranger's Core Ring\|D-62]]: a tap on a stranger opens their Core Ring when their switch is on. |
| Q3 | Turning the switch off | They disappear from new searches at once (S5). |
| Q4 | Abuse | A limit on searches per person, about 30 a minute, the exact number the backend's. Over it: "Too many searches, try again in a minute" (S4). |
| Q5 | Which name and photo a row shows | Every row, the Connected one included, shows the sign-up name and photo, never a Ring's; the card (s44) then shows the Ring's (S2). |
| Q6 | A "NEW" tag on the find-me switch | None (S5). |
| Q7 | Loading more | Shimmer rows under the results while the next page loads (S4). |

## Open questions

From [[D-41 Discover searches people by part of their Pin name|D-41]]'s *Still open*: matching, a full Pin name, the switch and abuse are answered in *Decided in this story* (Q1–Q4). The account name and photo question is answered by the backend ([[BD-19 Discover Hub & Search Backend Delivery|BD-19]], 2026-11-23): they exist on the default profile from sign-up (`fullName`, and `avatarFileId` with a signed link, [[D-16 Files load from signed links that expire in 15 minutes|D-16]]); a person without a photo shows the outline.

Later, from D-37:

- S7: the matching rule and what a match returns; disabled until the privacy review.
- [[S-89 Gemma AI Story|Gemma AI · S7]]: the assistant sheet behind S6.
- [[S-29 Companies Story#Open questions|Companies · Open questions]]: whether a business has a Pin name that opens its company screen (the `!vertexlabs` path to s55).

## Log

- 2026-11-12 · `tickets/pm/M-04-discovery/F-19-discover-hub/S-42-app-778d9b4` · rewritten to D-37's MVP scope:
  - S1 hub as the app has it;
  - S2 exact Pin name only, with the not-available line, my own Pin opening View as, and demo people only outside production;
  - S3 recent searches newest first, at most 20, swipe to remove, Clear all, kept on this phone per user (answers the open question);
  - S4, S5, S7, name search and the s55 path are later.

  Decided by Omar Fostok 2026-11-11, app 778d9b4. The story stays approved. Clears the D-37 flag.
- 2026-11-12 · flagged [[FR-19 Discover Hub & Search Frontend Requirements]]: the same; S1 hub entries, recent searches on the phone, demo people only outside production
- 2026-11-16 · `tickets/pm/M-04-discovery/F-19-discover-hub/S-42-tidy` · tidied: S1's "restores its scroll and last query" removed (decided by Omar Fostok 2026-11-16, not needed; the app doesn't do it); S6 and S7 (merged T-030, T-031) folded in, S7's no-reveal and privacy-review rule now an S5 criterion; the offline / no-answer state added (said under the field, the name can be sent again, app 778d9b4); the Companies · S6 link repointed to S-29's Open questions, the S6 and S7 self-links to S2 and S5; cleared the S-29 flag. The story stays approved (records decisions already made). Flagged [[FR-19 Discover Hub & Search Frontend Requirements]] and [[BD-19 Discover Hub & Search Backend Delivery]]
- 2026-11-17 · `tickets/pm/M-04-discovery/F-19-discover-hub/S-42-pin-name-search` · rewritten to [[D-41 Discover searches people by part of their Pin name|D-41]] (decided by Omar Fostok 2026-11-17) and back to **draft**, since it changes what was approved:
  - S1 the field reads "Search by Pin name";
  - S2 search by part of a Pin name, with the four kinds of row;
  - S3 recent searches unchanged;
  - S4 the search's states (new);
  - S5 "Let people find me by Pin name" (new);
  - Gemma is now S6 and Import contacts S7, both later.

  "Rules the backend already enforces" is replaced by *What the decision allows* and *What the backend has to build*; the Ring the card shows is the oldest live membership (D-15). The no-partial-match and submit-only rules and "my own Pin name opens View as" are removed (I never see myself), and D-41's Still open is added to the open questions. The design is linked. Clears the D-41 and FR-19 flags. Flagged [[FR-19 Discover Hub & Search Frontend Requirements]], [[BD-19 Discover Hub & Search Backend Delivery]], [[BI-19 Discover Hub & Search Backend Integration]] and [[S-01 Account Story]]
- 2026-11-17 · `tickets/pm/M-04-discovery/F-19-discover-hub/S-42-open-questions` · D-41's open questions answered, decided by Omar Fostok 2026-11-17, in a new *Decided in this story* table (Q1–Q4):
  - Q1 the letters match anywhere, with people who have me in a Ring first (S2);
  - Q2 a full Pin name is listed first and opens nothing by itself (S2);
  - Q3 switched off, they leave new searches at once (S5);
  - Q4 a per-person limit, about 30 a minute, with "Too many searches, try again in a minute" (S4).

  *What the backend has to build* follows (items 1, 4 and 6). Only the account name and photo question stays open, for `/backend`. The story stays draft. [[S-01 Account Story|S-01]] S7 (the switch) and [[S-23 Connections Story|S-23]] S1–S2 (Connect from a result) written in the same branch. Flagged [[FR-19 Discover Hub & Search Frontend Requirements]]
- 2026-11-23 · `tickets/pm/M-04-discovery/F-19-discover-hub/S-42-row-identity` · decided by Omar Fostok 2026-11-23, in *Decided in this story* as Q5–Q7:
  - Q5: every result row, the Connected one included, shows the sign-up name and photo, never a Ring's, and the card (s44) shows the Ring's (S2, and item 2 of *What the backend has to build*);
  - Q6: no "NEW" tag on the find-me switch (S5);
  - Q7: "Loading more" shows shimmer rows (S4).

  Aligned with the BD-19 flag of 2026-11-23 and cleared it: the account name and photo question is answered (the default profile from sign-up). The header's API line and S2's Connect now say a stranger's row can't be asked yet ([[B-30 Connect from a Discover search row is refused for a person you can't already open|B-30]]). The story stays approved: these record what was decided and built. Flagged [[FR-19 Discover Hub & Search Frontend Requirements]]
- 2026-12-21 · S8 *Suggestions while typing* added (app-ready plan item 3, 26 Nov 2026 meeting notes): people and events from 3 letters, See all, recent searches still on the phone; the events `q` match is the small backend part. The stranger lines follow [[D-62 Signed-in people may open a stranger's Core Ring|D-62]]: the intro, S2's Q2 and Not connected row, S5's "what a stranger sees", *What the decision allows* and Q2 in *Decided in this story*. New scope approved by Omar Fostok 2026-12-21, so the story stays approved
- 2026-12-21 · flagged [[FR-19 Discover Hub & Search Frontend Requirements]]: S8 Suggestions while typing (people and events from 3 letters, See all) added, and the stranger row opens their Core Ring when their switch is on (D-62): add the rows
- 2026-12-21 · flagged [[BD-19 Discover Hub & Search Backend Delivery]]: S8: suggestions read GET /events?view=discover&q=&limit=3; confirm q matches part of an event's name from 3 letters (the small backend part)
