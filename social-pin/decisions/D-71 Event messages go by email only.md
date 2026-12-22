---
id: D-71
type: decision
status: decided
features: [messages]
decision: ND-71
decidedBy: "Omar Fostok"
decidedAt: 2026-12-22
owner: "Omar Fostok"
affects: ["F-55 Messages", "F-39 Notifications"]
related: ["ND-71 Message channels and limits", "D-68 An event may have no end date", "D-70 Speakers without a Pin get a private invitation", "F-45 Organizer Account & Team"]
created: 2026-12-22
updated: 2026-12-22
tags: [decision, decision/decided]
---

# ✅ D-71 · Event messages go by email only

**Answers:** [[ND-71 Message channels and limits]] · **Decided by:** Omar Fostok · **On:** 2026-12-22 · **Feature:** [[F-55 Messages]]

> This card is the answer to [[ND-71 Message channels and limits]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-71 Message channels and limits]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 1.**

- An event's messages go **by email only**.
- **Sent by default:** the **confirmation**, and **reminders one day and one hour before** the event. The organizer **can change** the reminders.
- The organizer **can send emails** to the attendees.
- An **unsubscribe link** is on reminders, the thank-you and organizer emails (not on the confirmation, nor on a change of date, time or venue, which always goes).
- **Limit on organizer emails:** at most **one a day before the event**, **three a day during it**, and **one a day for an event with no end date** ([[D-68 An event may have no end date]]).
- **Ruled out:** push (option 2) and text messages (option 3).

## Why

- On Omar Fostok's word, 2026-12-22 (the event decisions of 22 Dec 2026).
- Email reaches people who registered without the app open, costs nothing per message, and the limits keep an organizer from flooding attendees.

## What it changes

- [[F-55 Messages]]: one channel, email; default reminders a day and an hour before (the week-before reminder is no longer a default); the unsubscribe link; the daily limits.
- [[F-39 Notifications]]: event messages are not push notifications.
- [[D-70 Speakers without a Pin get a private invitation]]: the speaker's invitation is one of these emails.

## Answered since (2026-12-22, Omar Fostok)

- **Unsubscribing covers that event only**, never the organizer's other events.
- **Every organizer email counts once toward the daily limit, whoever it goes to**: an email to one group counts the same as one to everyone.
- **The email service is the backend's choice**; emails go **from a no-reply address with the organizer's name** as sender name.
- **Language:** the person's **app language**, **English** when there is none.
- **"Send me a test" goes to the signed-in team member's email** ([[S-128 Messages Story]] S2).

## Still open

- Nothing on this card.

## Log

- 2026-12-22 · the two open points answered on Omar Fostok's word · `/owner`
- 2026-12-22 · flagged [[S-128 Messages Story]]: unsubscribing covers that event only; every organizer email counts once toward the daily limit, whoever it goes to (S4, S6). For /pm
- 2026-12-22 · flagged [[FR-54 Messages Frontend Requirements]]: unsubscribing covers that event only; every organizer email counts once toward the daily limit, whoever it goes to. For /frontend
- 2026-12-22 · flagged [[F-39 Notifications]]: event messages go by email only: they never use the app's push notifications
- 2026-12-22 · flagged [[S-128 Messages Story]]: The email service is the backend's choice, from a no-reply address with the organizer's name; the person's app language, English as fallback; Send me a test goes to the signed-in team member. For /pm
- 2026-12-22 · flagged [[FR-54 Messages Frontend Requirements]]: No-reply sender with the organizer's name; app language with English fallback; the test goes to the signed-in team member. For /frontend
