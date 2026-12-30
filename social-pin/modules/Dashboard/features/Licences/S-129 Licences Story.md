---
id: S-129
type: story
module: dashboard
feature: licences
status: approved
scope: feature
screens: []
approvedBy: "Omar Fostok"
approvedAt: 2026-12-22
owner: "Omar Fostok"
depends: []
affects: ["F-45 Organizer Account & Team", "F-44 Organizers & Events Oversight", "F-46 Event Setup & Publishing", "F-47 Tickets & Registration", "F-49 Exhibitors & Booths"]
related: ["D-78 Licences in the first release", "D-42 An organizer is an approved company", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-75 Three team roles across all company events", "S-118 Organizers & Events Oversight Story", "S-119 Organizer Account & Team Story", "S-117 Operator Panel Story", "S-122 Attendees Story", "S-123 Exhibitors & Booths Story", "S-131 Exhibitor Workspace Story"]
pending: []
created: 2026-12-22
updated: 2026-12-22
tags: [story, story/approved, module/dashboard, layer/business]
---

# Licences · User Story

> ⚠ Affected by [[BI-34 Licences Backend Integration]] (2026-12-28): S1-S11 are on main. Open: S3 creating an event at the limit; S7 a renewal or an upgrade asked for is not tagged Requested; drafts count against a grant; companies approved before licences got Standard for one year, verified, a rule no decision sets. For /pm

> ⚠ Affected by [[BD-52 Licences Backend Delivery]] (2026-12-22): S3 refuses to create an event at the event limit, while S-120 S2 always allows a draft and D-78 puts the limit on publishing: which one? Held until answered. For /pm

**Feature:** [[F-62 Licences]] · **Status:** Approved 2026-12-22 by Omar Fostok (written 2026-12-22 from the Dashboard design; S1–S3, S9 and S11 brought to the owner's answers 2026-12-22) · **Frontend Requirements:** [[FR-55 Licences Frontend Requirements]] · **Backend Integration:** [[BI-34 Licences Backend Integration]] · **Verified by:** [[QB-27 Licences QA Backend]], [[Licences QA Frontend]]

A company runs events under one **Events manager licence** ([[D-78 Licences in the first release]]). The licence is the company's, runs for a year, and sets how many events, attendees and exhibitors it may have. It **replaces asking to organize**: the company owner asks for a licence with a plan and the business details, and can start drafts at once; **publishing and payouts wait until Social Pin staff verify the business**. In the first release the **super admin grants the licence by hand**, with a reason kept in the audit trail, and **payment happens outside the app**; buying online comes with Stripe ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]). The screens are Start · Buy a licence (OrgLicenceBuy) and Organizer · Licence (OrgLicence) on the Organizer Workspace page, and Admin Console · Licences (AdminLicences), in the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6) (sample data: TechSummit Ltd, Zaatar Go, Kite AI). No backend route exists for any of it yet.

**In the MVP:** S1 to S11 (S11 suspending, on the owner's word of 2026-12-22). **Later:** S12 buying and renewing online, with Stripe.

The design draws the first-release flow with online payment ("Pay and start", "Paid through the same checkout as tickets"). This story follows D-78 instead: the company **sends a request**, nothing is charged in the app, and staff grant the licence and record the payment made outside it. The design's third renewal card, "Upgrade to higher limits" (10 events, 20,000 attendees, 60 exhibitors), is **not a plan**: the plans are Starter, Standard and limits made by staff (Omar Fostok, 2026-12-22).

## Persona

- The **owner of a company** that wants to run events (Ziad Moussa, Zaatar Go, with no licence yet; Sam Khoury, TechSummit Ltd, with one). Only the owner asks for, renews or upgrades the licence; the team works under it through their roles ([[D-75 Three team roles across all company events]]).
- The **super admin** of Social Pin in the Admin Console, who verifies businesses and grants licences; an operator reads the list without acting ([[S-117 Operator Panel Story|Operator Panel]]).

## Stories

### S1 · Ask for a licence ([Start · Buy a licence](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgLicenceBuy))

**As a** company owner with no licence **I want** to ask for one with the plan I need **so that** my company can run events on Social Pin.

Acceptance criteria:
- [ ] A company owner whose company has no licence sees "Get an Events manager licence" · "{company} has no licence yet. A licence lets the company create and publish events, sell tickets and invite exhibitors, within yearly limits." This replaces asking to organize ([[S-119 Organizer Account & Team Story|Organizer Account & Team · S5]]).
- [ ] **1 · Pick the limits**, one of three: **Starter** "2 events, 2,000 attendees and 10 exhibitors in the year."; **Standard** "5 events, 5,000 attendees and 20 exhibitors in the year."; **Limits made for you** "For larger shows. Social Pin staff set the limits and grant the licence by hand." "You can upgrade at any time; an upgrade keeps the same end date."
- [ ] Each plan shows its price as **[PRICE]** a year until the owner sets the amounts; nothing is charged in the app ([[D-78 Licences in the first release]]).
- [ ] "The licence belongs to {company}, not to you. It runs for one year and your team works on it through their roles."
- [ ] **2 · Business details**, "Used once, to verify the business behind the events.": **Legal name**, **Registration number**, **Country**, **Website**, all required.
- [ ] "Social Pin staff check these once. You can create drafts straight away; publishing an event and receiving a payout wait for the check."
- [ ] **3 · Send**: the plan and "Runs one year from the day it is granted"; **Send the request**; "Social Pin staff answer in the app. Nothing is charged here: payment is arranged with Social Pin outside the app." No price is charged and no checkout opens in the first release.
- [ ] Once sent: "Your request is with Social Pin" · **Waiting for Social Pin** · "{plan}. You can create a first event now: it stays a draft until staff have checked the business details." · **Create the first event** · **See the request**.
- [ ] Only the company owner can ask; one request at a time per company.
- [ ] Not available yet: no route takes a licence request.

### S2 · The company's licence ([Organizer · Licence](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgLicence))

**As a** company owner or a member of its events team **I want** to see our licence and how much of it is used **so that** we know what we can still run this year.

Acceptance criteria:
- [ ] "Licence" in the sidebar under COMPANY · "{company} organizes events under one Events manager licence. It belongs to the company, not to a person; your team works on it through their roles."
- [ ] The licence card: **Events manager**, its state (**Waiting for Social Pin**, **Active**, **Ends in {n} days**, **Ended**) and the verification state (**Verification pending**, **Business verified**); **Started**, **Ends** ("{date} · {n} days left"), **How you got it** ("Granted by Social Pin").
- [ ] **Usage and limits**, one meter each for **Events**, **Attendees** and **Exhibitors**: "{used} of {max}" with a line, e.g. "2 more events can be created.", "3,522 more people can register across all events."
- [ ] **Where it is used**: one row per event with its state, attendees and exhibitors, and the total used. "A draft counts as an event from the day it is created. Attendees are counted when they register, exhibitors when they accept."
- [ ] **The attendee limit counts registrations across the licence year on all the company's events**; a **cancellation or refund frees the place** ([[D-78 Licences in the first release]], [[S-122 Attendees Story|Attendees · S6]]).
- [ ] Every member of the events team sees this screen; only the owner sees the renew, upgrade and business-details actions.
- [ ] Not available yet.

### S3 · Near and at a limit ([Organizer · Licence](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgLicence))

**As a** company owner **I want** to be told before a limit is reached and when it is **so that** sign-ups or exhibitors never stop by surprise.

Acceptance criteria:
- [ ] **At 80%** of a limit the meter turns to a warning ("Only 2 left. A warning shows from 80% of a limit.") and a banner names it: "**{limit} is close to its limit.** {used} of {max} are used. … upgrade to fill the rest." The owner is told in the app ([[D-78 Licences in the first release]]).
- [ ] **At 100%**: for attendees, new sign-ups stop on every event of the company; for exhibitors, new exhibitor invitations stop and **an invitation already sent can't be accepted**, the organizer being told when a company tries ([[S-123 Exhibitors & Booths Story|Exhibitors & Booths · S2]], [[S-131 Exhibitor Workspace Story|Exhibitor Workspace · S3]]); for events, no new event can be created. The owner is told in the app.
- [ ] People already registered and exhibitors already accepted keep their place.
- [ ] The registration form shows people that the event is full ([[S-121 Tickets & Registration Story|Tickets & Registration]]); inviting an exhibitor says "Your licence's exhibitor limit is reached. Upgrade to invite more." ([[S-123 Exhibitors & Booths Story|Exhibitors & Booths]]).
- [ ] Not available yet.

### S4 · Renew or upgrade ([Organizer · Licence](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgLicence))

**As a** company owner **I want** to renew the licence or move to higher limits **so that** we can keep running events, or run bigger ones.

Acceptance criteria:
- [ ] **Renew or upgrade** · "Pick what the licence should allow next. An upgrade applies at once and keeps the same end date."
- [ ] The choices: **Renew, same limits** ("One more year from {end date}."); **Upgrade** to the next plan (Starter to Standard); **Limits made for you** ("Social Pin staff set the limits and grant the licence by hand.").
- [ ] **Send the request**: it goes to staff as in S1; nothing is charged in the app. Once staff grant it, a renewal adds a year from the current end date and an upgrade changes the limits at once with **the same end date**.
- [ ] Not available yet.

### S5 · Business verification ([Organizer · Licence](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgLicence))

**As a** company owner **I want** to see where the check of my business stands **so that** I know when we can publish and be paid out.

Acceptance criteria:
- [ ] **Business verification** · "Checked once by Social Pin staff, before your first event is published or your first payout is made. Drafts never wait for it."
- [ ] Two steps: **Details submitted** ("{date} · legal name, registration number, country, website") and **Verified by Social Pin** ("{date} · you can publish and receive payouts"); when staff asked for more, the step reads **More details asked** with their message.
- [ ] Until verified, **Publish** is refused with "Social Pin is checking your business. You can publish once it is verified." ([[S-120 Event Setup & Publishing Story|Event Setup & Publishing · S6]]) and no payout is made.
- [ ] **Update business details**: "Changing the legal name or registration number sends the business for a new check. Published events stay up meanwhile."
- [ ] Not available yet.

### S6 · When a licence ends ([Organizer · Licence](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgLicence))

**As a** company owner **I want** to be warned before the licence ends and to know what still runs after **so that** live events are never cut off.

Acceptance criteria:
- [ ] **30 days before the end** the owner is warned in the app, and the licence reads **Ends in {n} days**.
- [ ] **After the end**: events that are live and events with no end date keep running; **nothing new can be published**; drafts can still be edited. The licence reads **Ended** with **Renew**.
- [ ] Not available yet.

### S7 · All licences, for staff ([Admin Console · Licences](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-AdminLicences))

**As** Social Pin staff **I want** every licence with its usage in one list **so that** I see who waits for verification, who is near a limit and whose licence ends soon.

Acceptance criteria:
- [ ] "Licences" in the Admin Console sidebar · "Every business with an Events manager licence: its usage, limits and end date."
- [ ] Tiles: **Licences**, **Ending within 30 days**, **Near a limit**, **Waiting for verification**, **Suspended** (S11).
- [ ] Filters, each with its count: **All**, **Ending soon**, **Near a limit**, **To verify**, **Suspended**.
- [ ] The table: **Business** (name and how it got the licence, "Granted by {staff}"), **Events**, **Attendees**, **Exhibitors** ("{used} of {max}", a warning colour from 80%), **Ends**, **Status** (**Active**, **Near a limit**, **Ends in {n} days**, **To verify**, **Suspended**). The open requests (S1, S4) are listed with **Requested**.
- [ ] Selecting a row opens it beside the list: the name, its status and "{how} · {n} events · ends {date}".
- [ ] Not available yet.

### S8 · Verify a business, or ask for more ([Admin Console · Licences](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-AdminLicences))

**As** the super admin **I want** to verify the business behind a licence, or ask for what is missing **so that** only checked businesses publish events and take payouts.

Acceptance criteria:
- [ ] A licence waiting for verification shows **Waiting for verification** · "{company} asked for a licence on {date} and has {n} draft(s). Owner {Pin name} · {website} · {n} members. It cannot publish or be paid out until you verify it." with the business details sent.
- [ ] **Verify**: the company can publish and be paid out; the owner is told in the app.
- [ ] **Ask for more details**: a message to the owner, shown on their verification steps (S5); the request stays waiting.
- [ ] Each verification and each ask is written to the audit trail with the staff member's name ([[S-117 Operator Panel Story|Operator Panel]]).
- [ ] Only the super admin acts; an operator reads.
- [ ] Not available yet.

### S9 · Grant a licence ([Admin Console · Licences](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-AdminLicences))

**As** the super admin **I want** to grant a licence, on a request or directly **so that** a business can run events once it has paid outside the app, or as a partner.

Acceptance criteria:
- [ ] **Grant a licence** · "No payment is taken in the app.": **Business, by Pin name** (filled in when granting a request), the plan or **Events**, **Attendees** and **Exhibitors** set by hand, **Ends** (one year by default), **Reason, kept in the audit trail** (required).
- [ ] **Business already verified**, a switch: "Off: {company} can create drafts but cannot publish or be paid out until you verify it."
- [ ] **Payment received outside the app**: **Amount** (with its currency) and **Reference** (an invoice or transfer number), kept on the grant and shown on the licence in the list (S7); both can be left empty for a partner granted free ([[D-78 Licences in the first release]]). The same is asked when granting a renewal or an upgrade.
- [ ] **Grant the licence**: "Licence granted to {company} until {date}. It is in the list below." The owner is told in the app. "The grant is written to the audit trail with your name and reason."
- [ ] Granting a renewal or an upgrade request (S4) applies it: a year more from the end date, or the new limits with the same end date.
- [ ] A request can also be declined, with a reason kept for staff; the owner is told.
- [ ] Not available yet.

### S10 · Change limits and the end date ([Admin Console · Licences](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-AdminLicences))

**As** the super admin **I want** to change a licence's limits or end date **so that** a business can be given what it needs between renewals.

Acceptance criteria:
- [ ] **Limits**: **Events**, **Attendees**, **Exhibitors**, **Ends on**, **Reason, kept in the audit trail** ("Why the limits or the date change"), **Save limits and end date**.
- [ ] Each change is written to the audit trail with the staff member's name, the old and new values and the reason; the owner is told.
- [ ] Not available yet.

### S11 · Suspend or restore a licence ([Admin Console · Licences](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-AdminLicences))

**As** the super admin **I want** to stop a business from publishing events **so that** I can act on a problem without taking its events down.

Acceptance criteria:
- [ ] **Suspend the licence** on a licence, with a **Reason, kept in the audit trail** and sent to the owner; **Restore the licence** on a suspended one. Both are in the first release (Omar Fostok, 2026-12-22, [[D-78 Licences in the first release]]).
- [ ] **A suspended licence works like an ended one** (S6): the company's **drafts stay** and can be edited, its **live events run to their end**, and **nothing new is published** until it is restored. The line reads: "Suspending stops the business from publishing events until the licence is restored. Live events run to their end; pause or take one down on Events."
- [ ] It replaces **Stop organizing** on the design's Organizers tab, which the Licences list replaces ([[S-118 Organizers & Events Oversight Story|Organizers & Events Oversight · S3]]).
- [ ] The company's licence screen reads **Suspended** with the staff's reason ([[S-119 Organizer Account & Team Story|Organizer Account & Team · S3]] shows the same state on the workspace card).
- [ ] Only the super admin suspends or restores; an operator reads. Each is an audit entry (`licence.suspend`, `licence.restore`).
- [ ] Not available yet.

### S12 · Buy or renew online · later

**As a** company owner **I want** to pay for the licence in the app **so that** I don't wait for staff to grant it.

Acceptance criteria:
- [ ] "Pay and start" and "Renew for a year" charge through the same checkout as tickets, once Stripe is connected ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]); the licence starts at once and the business still waits for verification to publish.
- [ ] Not available yet: later, with Stripe.

## States and motion the design asks for

- State: no licence (S1), request sent and waiting (S1), active and verified, verification pending, near a limit, ending within 30 days, ended (S2, S3, S5, S6).
- State: the grant form open and closed, and the granted confirmation (S9); a selected licence beside the list (S7).
- State: loading and couldn't-load as on every Organizer Workspace and Admin Console screen.
- Motion: none asked for.

## Rules the backend already enforces

None yet: no backend work exists for this feature. The rules it must enforce are on [[F-62 Licences]] and [[D-78 Licences in the first release]]: one licence per company; drafts at once, publishing and payouts after verification; the limits and what stops at 100%; the end date kept on an upgrade; what still runs after the end; every staff action in the audit trail.

## Open questions

- Answered 2026-12-22 by Omar Fostok on [[D-78 Licences in the first release]]: staff can suspend a licence, in place of Stop organizing, and it works like expiry (S11); no third plan (S1, S4); a payment outside the app is recorded on the grant with its amount and reference (S9); the attendee limit counts registrations across the licence year on all the company's events, and a cancellation frees the place (S2); an invitation can't be accepted at the exhibitor limit and the organizer is told (S3).
- The amount of each plan's price, shown as [PRICE] until the owner sets it (S1).

## Log

- 2026-12-22 · `tickets/pm/M-10-dashboard/F-62-licences/S-129-written` · written on Omar Fostok's word from Start · Buy a licence, Organizer · Licence and Admin Console · Licences of the Social Pin Dashboard design, to D-78: S1 ask for a licence (a request, no payment), S2 the licence, S3 limits, S4 renew or upgrade, S5 verification, S6 the end, S7 to S10 staff list, verify, grant, change; S11 suspend waiting on the owner; S12 buying online later · `/pm`
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-62-licences/S-129-answers` · the owner's answers on D-78 folded in: S11 suspending is in the first release, replaces Stop organizing and works like expiry; no third plan; the price shows [PRICE] (S1); staff record an outside payment's amount and reference on the grant (S9); the attendee limit across the licence year on all events, a cancellation frees the place (S2); an invitation can't be accepted at the exhibitor limit, the organizer told (S3); the D-78 flag cleared. The story stays approved: the change records the owner's decision · `/pm`
- 2026-12-22 · flagged [[FR-55 Licences Frontend Requirements]]: S1 the price shows [PRICE]; S9 the grant records an outside payment's amount and reference; S11 suspend and restore are in the first release, like expiry. For /frontend
