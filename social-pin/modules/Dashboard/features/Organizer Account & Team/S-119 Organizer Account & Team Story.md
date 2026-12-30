---
id: S-119
type: story
module: dashboard
feature: organizer-account
status: approved
scope: feature
screens: []
approvedBy: "Omar Fostok"
approvedAt: 2026-12-22
owner: "Omar Fostok"
depends: []
affects: ["F-46 Event Setup & Publishing", "F-50 Check-in"]
related: ["D-75 Three team roles across all company events", "D-42 An organizer is an approved company", "D-01 Code-only login", "S-02 Auth & Sign-up Story", "S-29 Companies Story", "S-117 Operator Panel Story", "S-118 Organizers & Events Oversight Story", "F-02 Auth & Sign-up", "F-15 Companies", "F-30 Audit Log", "D-78 Licences in the first release", "F-62 Licences", "S-129 Licences Story", "S-131 Exhibitor Workspace Story", "S-124 Check-in Story", "BD-45 Organizer Account & Team Backend Delivery"]
pending: []
created: 2026-12-04
updated: 2026-12-22
tags: [story, story/approved, module/dashboard, layer/business]
---

# Organizer Account & Team · User Story

**Feature:** [[F-45 Organizer Account & Team]] · **Status:** Approved 2026-12-22 by Omar Fostok (S1–S7 first approved 2026-12-04 by khaled; S5's licence request 2026-12-22; S1, S3, S4 and S6 brought to the owner's answers 2026-12-22; S8–S12 later) · **Frontend Requirements:** [[FR-45 Organizer Account & Team Frontend Requirements]] · **Backend Integration:** [[BI-29 Organizer Account & Team Backend Integration]] · **Verified by:** [[QB-28 Organizer Account & Team QA Backend]], [[Organizer Account & Team QA Frontend]]

The way into the Dashboard. A person signs in with the same Social Pin account they use in the app, with a 6-digit code, and picks a workspace: the Admin Console if they are staff, their company's Organizer Workspace if it holds an Events manager licence. A company owner whose company has no licence yet asks Social Pin for one, with a plan and the business details, and can make drafts at once; publishing and payouts wait until staff verify the business ([[D-78 Licences in the first release]], [[D-42 An organizer is an approved company]]). The owner gives the company's people a role on the events team: owner, staff or door scanner. The screens are the Start page and Organizer · Team of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-start) (sample data throughout). Code sign-in exists today ([[F-02 Auth & Sign-up]]); the workspaces, the request and the team do not.

## Persona

Anyone with a Social Pin account who comes to the Dashboard at a desk: a **company owner** (Sam Khoury, TechSummit Ltd; Lina Haddad, Acme Studio, not organizing yet), a **member of the company** given a role on its events team, a **member of staff** (who then works in [[F-42 Operator Panel]]), or someone with neither (Dana Saad). The Dashboard never creates an account: that happens in the app.

## Stories

### S1 · Sign in with a code ([Sign in](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-Main))

**As a** person with a Social Pin account **I want** to sign in to the Dashboard the way I sign in to the app **so that** I have one account and nothing new to remember.

Acceptance criteria:
- [ ] The left side reads "Social Pin Dashboard" · "Run Social Pin and its events, from your desk." · "Staff keep the platform safe in the Admin Console. Companies with an Events manager licence create and run their events in the Organizer Workspace." · "One account: sign in with the same email or phone you use in the app." · "Privacy stays the app's: counts and what people gave you, never their Rings." · "For Social Pin staff, and for companies that organize or exhibit at events." (in place of the design's "approved organizers only": a company organizes under a licence, [[D-78 Licences in the first release]], and an exhibiting company has its own workspace, [[S-131 Exhibitor Workspace Story|Exhibitor Workspace · S1]])
- [ ] **Sign in** · "We'll send a 6-digit code, like in the app." An **Email | Phone** switch, the field (you@company.com, or Phone number), **Send code**: `POST /auth/login { identifier }` ([[D-01 Code-only login]]).
- [ ] Then "Code sent to {destination}", the 6-digit code, **Use another {email | phone}**, **Verify and continue**: `POST /auth/login/verify { identifier, code }`. On success, the workspace chooser (S3), or the no-workspace screen (S4).
- [ ] Under the form: "No account yet? Create one in the Social Pin app first. A company owner can then get an Events manager licence from here." The Dashboard offers no sign-up.
- [ ] The session is the app's (access and refresh tokens, as [[S-02 Auth & Sign-up Story]] describes for the app).

### S2 · When sign-in goes wrong ([Sign-in states](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-SignInStates))

**As a** person signing in **I want** to know what went wrong and what to do **so that** I am never stuck on the sign-in screen.

Acceptance criteria:
- [ ] **Wrong code**: "That code isn't right. Check it and try again." under the code; Verify and continue stays.
- [ ] **Code expired**: "This code has expired." and **Send a new code**; once sent, "New code sent" and "You can ask for another in 60 seconds."; before, "Codes work for a few minutes, as in the app."
- [ ] Both come from 400 `E_AUTH_05`, which does not tell wrong from expired: the screen shows "expired" when the code's `expiresAt` has passed, as the app does ([[S-02 Auth & Sign-up Story|Auth & Sign-up · S2]]). After five wrong tries (429 `E_AUTH_06`) only Send a new code is left.
- [ ] **Account suspended** (403 `E_AUTH_03` on verify): "This account is suspended" · "Social Pin staff have suspended it. While it is, you can't sign in to the Dashboard or the app." · **Use another account**. A session whose account is suspended later is signed out at once (401 `E_AUTH_03`).
- [ ] The left side of the screen stays as it is in every state.

### S3 · Choose a workspace ([Choose a workspace](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-Workspace))

**As a** person who works in more than one place **I want** to pick where I work now **so that** each workspace shows only its own screens.

Acceptance criteria:
- [ ] The header shows the person (initials, name, Pin name) and **Sign out**.
- [ ] "Choose a workspace" · "You can switch any time from the top of the sidebar."
- [ ] **Social Pin staff**: the **Admin Console** card ("Accounts, roles, licences, events oversight, audit trail", tagged with the platform role, for example "Super admin"), only for `SUPER_ADMIN` and `ADMIN`.
- [ ] **Organizer workspaces**: one card per company the person works on that holds a licence or has asked for one, with its initial, name, "{plan} licence · {n} events · you're the {role}" and a tag for where it stands (Waiting for Social Pin, Verification pending, Licence active, Suspended, Ended), as [[S-129 Licences Story|Licences · S2, S5]] shows them.
- [ ] **Get a licence**: a company owner whose company has no licence and no request sees that company's card with **Get a licence**, which opens S5 ([[D-78 Licences in the first release]]). Someone who is not the owner never sees it.
- [ ] **Exhibitor workspaces** are listed under them ([[S-131 Exhibitor Workspace Story|Exhibitor Workspace · S1]]).
- [ ] The chooser is also reached from "switch" at the top of the sidebar (S7).
- [ ] Not available yet: no route says which organizer workspaces a person has with their licence state.

### S4 · Signed in, no workspace ([Signed in, no workspace](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-NoWorkspace))

**As a** person with no workspace **I want** to be told how to get one **so that** I know whether the Dashboard is for me.

Acceptance criteria:
- [ ] "Nothing to open here yet" · "The Dashboard is for Social Pin staff and for companies that organize events. Your account has neither yet. Everything else you do on Social Pin stays in the app."
- [ ] **Run events for your company**: "Set up your business account in the app first: Me › My companies. Once you own a company, get an Events manager licence here and Social Pin staff will review it."
- [ ] **Working on someone else's event?**: "Join their company in the app with the invitation or code they sent you. Its owner then gives you a role on their team, and their workspace shows here the next time you sign in."
- [ ] "Signed in with the wrong account? **Use another one**" signs out and returns to S1.

### S5 · Ask for a licence ([Start · Buy a licence](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgLicenceBuy))

**As a** company owner **I want** to ask Social Pin for an Events manager licence **so that** my company can create and run events here.

Acceptance criteria:
- [ ] Asking to organize is replaced by asking for a licence ([[D-78 Licences in the first release]]): the owner of a company with no licence picks a plan (Starter, Standard, or limits made by staff) and gives the business details (legal name, registration number, country, website), then **Send the request**. The screen and its states are [[S-129 Licences Story|Licences · S1]].
- [ ] The company card keeps: initial, name, "You own it · {domain} · {n} people", and its state: **No licence yet**, **Waiting for Social Pin**, **Licence active · verification pending**, **Licence active · business verified**, **Not granted**. One company per person in the MVP ([[S-29 Companies Story|Companies · P14]]), so the company is not picked.
- [ ] Once the request is sent the company **can make drafts at once**: its Organizer Workspace opens. **Publishing an event and receiving a payout wait** until staff verify the business ([[S-120 Event Setup & Publishing Story|Event Setup & Publishing · S6]]).
- [ ] Not granted: "Your request wasn't granted this time. You can ask again." · **Ask again**. The reason staff kept is not shown.
- [ ] Nothing is charged in the app: payment is arranged with Social Pin outside the app in the first release; buying online comes later with Stripe ([[S-129 Licences Story|Licences · S12]]).
- [ ] "← Back to workspaces".
- [ ] Only the company's owner sends the request; staff grant and verify it in [[S-118 Organizers & Events Oversight Story|Organizers & Events Oversight · S1]] and [[S-129 Licences Story|Licences · S8–S9]].
- [ ] The design's Ask to organize events screen (OrgAsk), with its optional note, is replaced and not built.
- [ ] Not available yet: no route sends or reads a licence request.

### S6 · The events team ([Organizer · Team](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgTeam), [Organizer · People dialogs](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgPeopleDialogs))

**As a** company owner **I want** to give my company's people a role on our events **so that** each can do their part and no more.

Acceptance criteria:
- [ ] "Team" · "People from {company} who work on your events. Each signs in with their own Social Pin account." · **Add from the company**.
- [ ] The three roles, each with what it can do: **Owner** "Everything, including the team and the company's licence. The company owner." · **Staff** "Sets up and runs events: details, tickets, attendees, exhibitors, reports. Can also scan." · **Door scanner** "Only the check-in screen of the events on today. Sees the ticket at the door, nothing else."
- [ ] The table: Person (initials, name, Pin name), Role (a choice of Staff or Door scanner; the owner's is fixed), Last here (for example "Today, 09:41 · door 1"), **Remove**.
- [ ] Under it: "Only the owner gives roles. Someone who leaves {company} in the app leaves this team too."
- [ ] **Add to the team**: "People in {company} who aren't on the team yet." A list to pick from, a **Role** (Staff, Door scanner), "Someone not in the company joins it in the app first. A team role gives no admin rights on the company's Rings." · "Add {name}".
- [ ] A door scanner's Dashboard is only the check-in of the events on today ([[F-50 Check-in]]); they type the door's name on the scan screen ([[S-124 Check-in Story|Check-in]]).
- [ ] **Door scanner is a team role of its own**, given by the company's owner; it is not the platform's `EVENT_SCANNER` grant made by staff ([[D-75 Three team roles across all company events]], [[S-117 Operator Panel Story|Operator Panel · S9]]).
- [ ] The role stays when an event's entry control is None or tick-off: the person then has nothing to scan at that event.
- [ ] Not available yet: no route lists, adds, changes or removes team roles.

### S7 · The Organizer Workspace frame ([Organizer · Events](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEvents))

**As a** member of an organizer's team **I want** the same sidebar on every screen **so that** I always know which company and which event I am working on.

Acceptance criteria:
- [ ] The top of the sidebar: the company's initial and name, "Organizer · switch" (to S3).
- [ ] The event in view (for example "TECHSUMMIT '26") with its screens: All events, Event setup, Tickets & registration, Attendees, Exhibitors & booths, Check-in, Analytics & report.
- [ ] **Company**: Team (owner only).
- [ ] The foot: the person and their role on the team.
- [ ] Staff see every screen; a door scanner sees only Check-in (S6).

S8 to S12 come from the [Dynamic Event Model](https://claude.ai/artifact/JfTt7pma6voGDGBNiLt8yU#people) research (2026-12-07): once an event is made of modules that are switched on or off, one person can no longer run everything, and the three roles of S6 become roles built from modules. No screens are designed for them yet. They are **later**, not the MVP (Omar Fostok, 2026-12-22): the MVP has the three roles of S6, Owner, Staff and Door scanner, one per person across all the company's events ([[D-75 Three team roles across all company events]]). The criteria are kept for when they come.

### S8 · Roles built from modules · later

> **Later**, not the MVP (Omar Fostok, 2026-12-22; [[D-75 Three team roles across all company events]]). The criteria are kept for when it comes.

**As a** company owner **I want** roles made of modules and levels **so that** each person on a large team sees and changes only their part.

Acceptance criteria:
- [ ] A permission is a module plus a level: **No access**, **View** or **Manage**. A role is a named set of permissions.
- [ ] Ten ready-made roles, each listed with what it can view or manage: **Owner** (everything, plus the team and roles) · **Event manager** (everything in an event except payouts and the team) · **Registration** (form, tickets, guest list, approvals, waitlist) · **Content** (agenda, speakers, activities) · **Partners** (exhibitors, products, sponsors, catalogue review) · **Marketing** (event page, promotion, messages) · **Finance** (orders, refunds, payouts, invoices; views the rest) · **On-site lead** (check-in, badges, walk-ins, announcements) · **Door scanner** (scanning only, as S6) · **Viewer** (reads analytics and reports).
- [ ] **Custom role**: the owner names a role and chooses a level for each module.
- [ ] A company with one person needs none of this: that person is the Owner and does everything.
- [ ] Not available yet: the team has only the three roles of S6.

### S9 · A role for all events or for chosen ones · later

> **Later**, not the MVP (Omar Fostok, 2026-12-22; [[D-75 Three team roles across all company events]]). The criteria are kept for when it comes.

**As a** company owner **I want** to give someone a role on all our events or only on some **so that** a freelancer on one event sees nothing of the others.

Acceptance criteria:
- [ ] Adding or editing a team member asks for the role and **All events** or a list of events to pick from.
- [ ] The sidebar (S7) shows only the events the person's role reaches, and in each only the modules it reaches.
- [ ] A module switched off on an event is hidden from everyone, whatever their role (the event settings: Event Settings & Templates, a feature the owner has yet to create).
- [ ] Not available yet.

### S10 · Sensitive actions · later

> **Later**, with S8, not the MVP (Omar Fostok, 2026-12-22; [[D-75 Three team roles across all company events]]). Until then the three roles of S6 decide who does what. The criteria are kept for when it comes.

**As a** company owner **I want** four actions granted on their own **so that** someone who manages a module cannot publish, pay out, export or message everyone by accident.

Acceptance criteria:
- [ ] Four actions are granted apart from the modules: **publishing an event**, **refunds and payouts**, **exporting attendee data**, **messaging everyone**.
- [ ] The Owner has all four; any other role has one only when the owner grants it.
- [ ] Not available yet.

### S11 · An owner per module · later

> **Later**, with S8, not the MVP (Omar Fostok, 2026-12-22; [[D-75 Three team roles across all company events]]). The criteria are kept for when it comes.

**As an** event manager **I want** to name who is responsible for each module of an event **so that** no module is left without someone before we publish.

Acceptance criteria:
- [ ] Each module switched on for an event can name one person from the team.
- [ ] The publish checklist ([[S-120 Event Setup & Publishing Story|Event Setup & Publishing · S6]]) shows that person next to the module, and lists a module with nobody named.
- [ ] Not available yet.

### S12 · The event's activity log · later

> **Later**, not the MVP (Omar Fostok, 2026-12-22; [[D-75 Three team roles across all company events]]). The criteria are kept for when it comes.

**As a** company owner **I want** to see who changed what on an event **so that** I can trace a wrong price, a refund or a role given.

Acceptance criteria:
- [ ] A list per event, newest first: who (team member), what (setting changed, module switched on or off, ticket level edited, refund made, role given or removed, event published) and when.
- [ ] It names team members only; it never shows an attendee's answers or data.
- [ ] Not available yet; the platform's own log is [[F-30 Audit Log]].

## States and motion the design asks for

- State: the sign-in states of S2 change only the right-hand side.
- State: the request's four states (S5) are one screen.
- State: the dialogs open over Team, which dims behind them.
- Motion: none asked for.

## Rules the backend already enforces

- Code-only sign-in, no password ([[D-01 Code-only login]]); five wrong tries lock the code (429 `E_AUTH_06`).
- A suspended account cannot sign in and loses an open session at once (`E_AUTH_03`).
- Nothing else yet: the workspaces, the request and the team roles have no backend.

## Open questions

- What the request asks for: answered by [[D-78 Licences in the first release]], a plan and the business details (S5).
- How the chooser offers a company with no licence yet to its owner: answered 2026-12-22 on [[D-78 Licences in the first release]], a **Get a licence** card (S3).
- Whether the door scanner is the `EVENT_SCANNER` grant: answered 2026-12-22 on [[D-75 Three team roles across all company events]], a team role of its own that stays when entry control is off (S6).
- Whether people can be added to the events team before the licence is granted. The backend built so far ([[BD-45 Organizer Account & Team Backend Delivery]], branch `dashboard/F-45/organizer-workspaces`, not on main) refuses adding until the company is an approved organizer; under D-78 a company makes drafts as soon as it asks, so the owner decides whether its team can be built then too. Its organize request keeping only a note is replaced by the licence request (S5).
- How the three roles of S6 map onto the ten of S8 once they ship (S6's Staff to Event manager is the likely reading, not decided). Not needed for the MVP: S8 is later.

## Log

- 2026-12-04 · written from the Start page and Organizer · Team of the Social Pin Dashboard design · `/pm`
- 2026-12-04 · the cards it builds on moved from `depends` to `related`, so the story is not held until they are done and can be approved now · `/pm`
- 2026-12-09 · S8 to S12 added from the Dynamic Event Model research: roles built from modules, per-event roles, sensitive actions, an owner per module, the event's activity log; new scope, so the story is back to draft for approval on khaled's word · `/pm`
- 2026-12-09 · flagged [[FR-45 Organizer Account & Team Frontend Requirements]]: S8-S12 added (roles built from modules, per-event roles, sensitive actions, an owner per module, the event's activity log); the story is back to draft. For /frontend
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-45-organizer-account/S-119-dec-22-decisions` · S8–S12 marked later on Omar Fostok's word; the MVP keeps the three roles of S6 across all company events (D-75); the D-75 flag handled and cleared · `/pm`
- 2026-12-22 · flagged [[FR-45 Organizer Account & Team Frontend Requirements]]: 22 Dec decisions: S8-S12 later; the MVP keeps the three roles of S6 (D-75). For /frontend
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-45-organizer-account/S-119-dec-22-answers` · S10 and S11 later with S8, from D-75's answer, the three roles of S6 deciding until then; the status line reads approved · `/pm`
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-62-licences/S-129-written` · S5 to the licence model of [[D-78 Licences in the first release]]: the owner asks for a licence with a plan and the business details in place of asking to organize; drafts at once, publishing and payouts after staff verify the business; the screen is [[S-129 Licences Story|Licences · S1]]; the D-78 flag cleared. The story stays approved: the change records the owner's decision · `/pm`
- 2026-12-22 · flagged [[FR-45 Organizer Account & Team Frontend Requirements]]: S5 follows the licence model (D-78): the owner asks for a licence with a plan and business details in place of asking to organize; drafts at once, publishing and payouts after verification; the screen is S-129 S1. For /frontend
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-62-licences/S-129-answers` · the owner's answers folded in: S1's sign-in lines speak of licences and of exhibiting companies, not approved organizers; S3 shows the licence state on each organizer card, **Get a licence** to an owner with none (D-78) and the exhibitor workspaces; S4 says get a licence; S6's Door scanner is a team role of its own, not EVENT_SCANNER, that stays when entry control is off (D-75); BD-45's choice on adding people before the licence moved to the open questions for the owner; the D-75, D-78 and BD-45 flags cleared. The story stays approved: the change records the owner's decision · `/pm`
