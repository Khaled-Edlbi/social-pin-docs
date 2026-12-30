---
id: S-117
type: story
module: dashboard
feature: operator-panel
status: approved
scope: feature
screens: []
approvedBy: "Omar Fostok"
approvedAt: 2026-12-22
owner: "khaled"
depends: []
affects: ["F-44 Organizers & Events Oversight"]
related: ["F-30 Audit Log", "S-74 Audit Log Story", "S-31 Delegated Admins Story", "F-44 Organizers & Events Oversight", "F-45 Organizer Account & Team", "D-42 An organizer is an approved company", "D-52 Each stand team member gets their own Event Ring and pass", "D-78 Licences in the first release", "D-75 Three team roles across all company events", "F-62 Licences", "S-129 Licences Story", "BD-43 Operator Panel Backend Delivery"]
pending: []
created: 2026-10-27
updated: 2026-12-22
tags: [story, story/approved, module/dashboard, layer/business]
---

# Operator Panel · User Story

> ⚠ Affected by [[BD-43 Operator Panel Backend Delivery]] (2026-12-30): On main at ca2d955: the waiting-on-staff list, the audit trail showing staff changes only, and a deleted account can no longer be changed, which closes that open point of the 2026-12-28 flag. For /pm

> ⚠ Affected by [[BI-30 Operator Panel Backend Integration]] (2026-12-28): the admin routes are on main. Open: a Ring, business or event grant is stored but gives nothing; super admins can act on each other; a deleted account can still be changed. For /pm

**Feature:** [[F-42 Operator Panel]] · **Status:** Approved 2026-12-22 by Omar Fostok (first approved 2026-12-04 by khaled; S1, S8–S10 brought 2026-12-22 to the licence model and the owner's answers) · **Frontend Requirements:** [[FR-43 Operator Panel Frontend Requirements]] · **Backend Integration:** [[BI-30 Operator Panel Backend Integration]] · **Verified by:** [[QB-33 Operator Panel QA Backend]], [[Operator Panel QA Frontend]]

Social Pin staff run the platform from the Admin Console, a web workspace in the Dashboard. They find an account and see its state, suspend or reactivate it, set its platform role, grant and revoke scoped roles, read what each role allows, read the audit trail, and watch the platform's totals. They see counts and account state only, never a profile, a Ring or a membership. The screens are the Admin Console page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-admin) (sample data throughout); the Events screen of the same page is [[F-44 Organizers & Events Oversight]], and the Licences screen, which takes the place of the Organizers tab ([[D-78 Licences in the first release]]), is [[F-62 Licences]]. S3 to S7 record the API the backend has already built for these screens.

## Persona

A **super admin** (Sam Khoury in the design) who runs Social Pin, and an **operator** (Rana Itani, an `ADMIN`), who works the console day to day. Both sign in with their own Social Pin account and pick "Admin Console" on the workspace chooser ([[S-119 Organizer Account & Team Story|Organizer Account & Team · S1–S3]]). Only `SUPER_ADMIN` and `ADMIN` reach the console ([[Spec Map]] §4b).

## Stories

### S1 · Overview ([Admin · Overview](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-AdminOverview))

**As a** member of staff **I want** the platform's totals and what is waiting on me on one page **so that** I start the day knowing where to look.

Acceptance criteria:
- [ ] The sidebar of every Admin Console screen lists Overview, Accounts, Roles and permissions, Licences, Events, Audit trail (Licences replaces the design's Organizers entry, [[D-78 Licences in the first release]]), with "Switch workspace" at its top and the signed-in person and their role ("Super admin", "Operator · Admin") at its foot.
- [ ] The heading line reads "Platform totals: counts only, never whose they are. Figures as of {time}.", the time from `generatedAt` of `GET /admin/stats` (S7). **Refresh** reads it again.
- [ ] Tiles: Accounts ("Of {n} not deleted"), Signed in in the last 30 days, Pro accounts ("On the Pro plan"), Live Rings ("Across every account"), Profiles ("Main and extra profiles"), Organizers (companies with a live licence), Published events, Audit events in 24 h ("Every staff change logged").
- [ ] **Accounts by status** ("All {n}, deleted included"): Active, Pending verification, Suspended, Deleted, from the lifecycle counts of S7.
- [ ] **Waiting on staff**: licence requests to grant, businesses waiting for verification, and events paused by staff, each with its company and date and a tag (Licence request, Verification, Paused), each opening Licences or Events; "See all". Not available yet: it comes from [[S-129 Licences Story|Licences · S7–S8]] and [[S-118 Organizers & Events Oversight Story|Organizers & Events Oversight · S4]].
- [ ] **Latest staff actions**: When, Who, Action, the newest audit entries (S6), with a link to Audit trail.
- [ ] "Signed in, last 30 days" and "Pro accounts" come from `GET /admin/stats` (`activeLast30Days` and the Pro count, [[BD-43 Operator Panel Backend Delivery]]).
- [ ] Not available yet: the Organizers and Published events tiles, which `GET /admin/stats` does not count ([[F-44 Organizers & Events Oversight]], [[F-62 Licences]]).

### S2 · Accounts ([Admin · Accounts](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-AdminAccounts), [Admin · Dialogs](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-AdminDialogs))

**As a** super admin **I want** to find an account, see its state and act on it **so that** I can stop abuse and set who is staff, without seeing what the person shares.

Acceptance criteria:
- [ ] Heading line: "Find an account and see its state. Profiles, Rings and memberships stay private: you see how many, never what's in them."
- [ ] **Search by email or phone**; filters **Plan** (Any plan, Free, Pro), **Platform role** (Any role, User, Organizer, Exhibitor, Admin, Super admin), **Joined** (Any time, Last 7 days, Last 30 days, This year, Pick dates…); status chips Active, Pending, Suspended, Deleted with their counts. All from `GET /admin/users` (S3).
- [ ] The table: Account (email or phone), Plan, Role, Status, Joined; a count line under it.
- [ ] A row opens the account panel, from `GET /admin/users/:id` (S3): its id, contact and status; **Rings owned**, **Ring memberships**, **Profiles** and **Signed in on** as numbers only; Plan, Last sign-in, Email verified, Phone verified, Findable by Pin name, Deleted on.
- [ ] **Platform role** (User, Organizer, Exhibitor, Admin, Super admin) and **Save**, with "Only a super admin can change it. Nobody changes their own. You can add a reason; it goes on the audit entry." `PATCH /admin/users/:id/role` (S3).
- [ ] **Scoped role grants**: the list (for example "RING_ADMIN · Ring Alma Team; BUSINESS_STAFF · Business Alma Group") and **+ Grant a role**, from S4.
- [ ] **Suspend account** ("Signs them out everywhere at once. Logged in the audit trail.") opens the dialog "Suspend {contact}?": "They are signed out everywhere at once and can't sign in until someone reactivates the account. Their Rings and connections are kept." A **Reason** field ("Kept in the audit trail with your name. Not sent to the person."), Cancel, Suspend account. `PATCH /admin/users/:id/status` (S3).
- [ ] **Reactivate account** on a suspended one: "They can sign in again; their Rings and connections were kept."
- [ ] A deleted account offers neither: "Deleted through account deletion, not by staff. Nothing to suspend or reactivate."
- [ ] **Grant a role** dialog ("To {contact}"): RING_ADMIN (One Ring, "On which Ring", "Ring id, for example rg_4410"), BUSINESS_STAFF (One business, a business id), EVENT_SCANNER (One event, an event id), and the GLOBAL roles ("GLOBAL · makes them an operator"). A scoped role needs its Ring, business or event ("Admins can grant these too."); a GLOBAL role takes none ("Only a super admin can grant it; an admin doesn't see these options."). "Grant {role}". `POST /admin/users/:userId/roles` (S4).
- [ ] **Revoke** on a grant: "Revoke RING_ADMIN on Alma Team?" · "{contact} stops administering that Ring at once. Their membership of it stays. Logged in the audit trail." Keep it, Revoke. `DELETE /admin/users/:userId/roles/:assignmentId` (S4).

### S3 · Account moderation and platform role

*From T-068 (status then: In progress), merged 2026-10-27.*

The panel's first screens, for staff rather than users: find an account,
read its state, suspend or reactivate it, and set the platform role on it.
`GET /admin/users` with a search over email and phone and filters for
status, account type, role and creation window, `GET /admin/users/:id`,
`PATCH .../:id/status` and `PATCH .../:id/role`, the last SUPER_ADMIN-only
because `users.role` is the string `RolesGuard` matches. Code:
`src/modules/admin/admin-user.*`, `entities/admin-user.entity.ts`,
`E_ADMIN_01` and `E_ADMIN_02`.

Two behaviours carry the weight. Suspension ends the session now: the
account's live refresh tokens are revoked in the same transaction as the
status change, so it cannot mint a new access token. And the detail screen
returns `_count`s, not rows — how many rings and profiles an account has,
never whose they are or what is in them, so what a viewer may see stays
with `RingAccessService`.

Screens: S2, S8.


### S4 · Scoped role grants

*From T-069 (status then: In progress), merged 2026-10-27.*

List, grant and revoke the scoped grants in `user_roles`:
`GET/POST /admin/users/:userId/roles` and `DELETE .../roles/:assignmentId`.
The scope type comes from the role rather than the request; a GLOBAL role
takes no scope id and every other scope requires one, which is what the
partial unique index on the null case and the duplicate check both depend
on. A revoke is scoped by user as well as assignment id, so a grant cannot
be revoked through another user's route. Codes `E_ADMIN_03` to `E_ADMIN_07`.

A GLOBAL grant is SUPER_ADMIN-only: `JwtStrategy` puts GLOBAL-scoped role
names into the same array `RolesGuard` matches, so granting a role named
`ADMIN` globally is the same privilege as writing `users.role`, and it is
gated the same way — in the service, because the route itself stays open to
ADMIN for the scoped grants that are the common case.

Not to be confused with [[S-31 Delegated Admins Story|Delegated Admins]]
(its "What the backend has to build" and S3/A3), which is ring-level
(`/rings/:ringId/admins`, owner only, `assertCanAdminister`).
Both have to exist; neither closes the other.

Screens: S2, S8.


### S5 · Roles and permissions catalogue

*From T-070 (status then: In progress), merged 2026-10-27.*

Read-only views of the seeded RBAC reference data, so the panel can show
what a grant would mean: `GET /admin/roles` for roles with their permission
keys and holder counts, and `GET /admin/roles/permissions` for the whole
catalogue. Roles are seeded, so there is deliberately no write route.

The permission catalogue is unpaged on purpose: it is reference data the
role editor needs in full to render its checkboxes, and paging it would only
make the client stitch the pages back together. The permission join rows are
flattened once, in `toView`, so the entity needs no second shape.

Screens: S9.


### S6 · Audit-log read endpoints

*From T-071 (status then: In progress), merged 2026-10-27.*

The trail the panel writes, made readable: `GET /admin/audit-logs`, filtered
by actor, action, resource and time window, and `GET /admin/audit-logs/:id`
for one entry with its full `metadata`.

The detail route is SUPER_ADMIN-only because `metadata` is the one field
that can carry the shape of a change; `E_ADMIN_08` when the entry is not
there. The reads come from `AuditLogService`, which already owns the table
([[S-74 Audit Log Story|Audit Log · S4]]), rather than a second query path into
`audit_logs`. The table stays append-only: no route deletes an entry at any
role.

Screens: S1, S10.


### S7 · Platform stats

*From T-072 (status then: In progress), merged 2026-10-27.*

`GET /admin/stats`: the dashboard's landing figures — the account lifecycle
broken down by status, live ring, profile and role counts, and the audit
events of the last 24 hours.

Counts only, by design. An operator learns how many rings exist, never whose
they are or what is in them: an aggregate that cannot be attributed to a
person is not a privacy decision at all. Every figure is one `count` with a
`where`, issued in parallel and deliberately without a transaction — they
are independent reads, and wrapping them would hold one open across thirteen
queries to buy a snapshot nothing here depends on. `generatedAt` is returned
so the client can say how fresh the tiles are rather than implying they are
live.

Screens: S1.

### S8 · Accounts, as an operator ([Admin · Accounts, as an operator](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-AdminOperator))

**As an** operator **I want** the same Accounts screen with only what I may do **so that** I never meet a button that fails.

Acceptance criteria:
- [ ] A notice above the list: "You're an operator. These stay with the super admin:" · "Changing anyone's platform role, and granting or revoking a GLOBAL role." · "Granting, verifying, changing or suspending a licence (you can read the requests and the list)." · "Opening an audit entry in full; you see who, what, on what and when."
- [ ] The account panel shows the platform role read-only, marked "Super admin only".
- [ ] **Grant** offers RING_ADMIN, BUSINESS_STAFF and EVENT_SCANNER, with "On which Ring, business or event" chosen by id; "GLOBAL roles aren't offered: only a super admin grants them."
- [ ] Suspend and reactivate work on an account below the operator's level: "Signs them out everywhere at once. Logged in the audit trail with your name."
- [ ] On their own account the actions are replaced by "This is your account" · "Nobody acts on their own account. Ask the super admin for any change to it."; on an account at or above their level, by "Ask the super admin if something needs doing here."
- [ ] The server refuses all of the above on its own whatever the screen shows, with the coarse admin errors (`E_ADMIN_01`, `E_ADMIN_02`); the screen never says why a target is off-limits beyond these lines.

### S9 · Roles and permissions ([Admin · Roles & permissions](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-AdminRoles))

**As a** member of staff **I want** to read what each role lets its holder do **so that** a grant on Accounts means something before I make it.

Acceptance criteria:
- [ ] Heading line: "What each role lets its holder do, so a grant on Accounts means something before you make it. Roles come with Social Pin and can't be edited here."
- [ ] A list of roles, each with its scope, its number of permissions and its number of holders, from `GET /admin/roles` (S5).
- [ ] A role opens its card: what it is, Holders (a count), Scope, Who can grant it, Permissions ("None in the Admin Console." when it has none).
- [ ] The line under the list: "Holders are a count: who holds a role is read one account at a time, on Accounts. A role is scoped to one of four things: GLOBAL, a Ring, a business or an event."
- [ ] **Every permission**: "The whole catalogue, on one page." Key, What it allows, Roles that have it, from `GET /admin/roles/permissions` (S5), unpaged.
- [ ] The role names, descriptions and permission keys shown are the seeded ones the API returns. The design's (SUPER_ADMIN, ADMIN, ORGANIZER, EXHIBITOR, USER; RING_ADMIN, BUSINESS_STAFF, EVENT_SCANNER) are placeholders; the seeded list stays in the backend and is not copied into the docs.
- [ ] Where the design describes ORGANIZER and EXHIBITOR, it says they give nothing in the Admin Console: running events goes by the company holding a licence ([[D-42 An organizer is an approved company]], [[D-78 Licences in the first release]]), and a stand team member gets their own Event Ring and pass ([[D-52 Each stand team member gets their own Event Ring and pass]]).
- [ ] Where the design describes EVENT_SCANNER, it says it is a platform grant made by staff, not the **Door scanner** of a company's team: that is a team role the company's owner gives ([[D-75 Three team roles across all company events]], [[S-119 Organizer Account & Team Story|Organizer Account & Team · S6]]).

### S10 · Audit trail ([Admin · Audit trail](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-AdminAudit))

**As a** member of staff **I want** to read every staff change **so that** any action in the console can be traced to a person.

Acceptance criteria:
- [ ] Heading line: "Every staff change, written with the change itself. Nothing here can be edited or deleted, at any role."
- [ ] Filters: **Who**; **Action** (Any action, `user.suspend`, `user.reactivate`, `role.grant`, `licence.grant`, `licence.suspend`, `event.pause`); **On** (Anything, Accounts, Role grants, Licences, Events); **When** (Last 24 hours, Last 7 days, Last 30 days, Pick dates…). `GET /admin/audit-logs` (S6).
- [ ] The table: When, Who, Action (with what it was on).
- [ ] A row opens the entry: its id and action, Who, on what, When in full, From IP, Device, and **What changed**, "Shown to super admins only." `GET /admin/audit-logs/:id` (S6); an operator sees the row without What changed.
- [ ] The `licence.*` actions (grant, verify, ask for more details, change limits, record a payment, suspend) are written by [[F-62 Licences]] and the `event.*` actions by [[F-44 Organizers & Events Oversight]]; not available yet.

## States and motion the design asks for

- State: each dialog opens over its screen, which dims behind it.
- State: a suspended or deleted account shows its status in the panel and only the action that applies (or none).
- State: an operator sees the actions they may not take as text, never as a disabled button that fails (S8).
- Motion: none asked for.

## Rules the backend already enforces

- Suspension revokes the account's live refresh tokens in the same transaction as the status change (S3).
- The account detail returns counts, never rows (S3).
- A GLOBAL grant and a platform-role change are super-admin-only; a scoped grant needs its scope id, a GLOBAL one takes none (S3, S4).
- No operator acts on its own account or one at or above its own privilege; the errors are coarse on purpose ([[F-42 Operator Panel]], product rules).
- Every mutation is written to the audit trail in the same transaction; the trail is append-only, and the full `metadata` is super-admin-only (S6).

## Open questions

- None. Answered: "Signed in, last 30 days" and "Pro accounts" are in `GET /admin/stats` ([[BD-43 Operator Panel Backend Delivery]], S1); the door scanner is a team role of its own, not `EVENT_SCANNER` ([[D-75 Three team roles across all company events]], S9).

## Log

- 2026-12-04 · S1, S2 written and S8–S10 added from the Admin Console page of the Social Pin Dashboard design; S3–S7 kept; the stale Delegated Admins · S6 link in S4 repointed and the S-31 flag cleared · `/pm`
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-62-licences/S-129-answers` · the owner's answers folded in: Licences replaces Organizers in the sidebar; Waiting on staff lists licence requests, verifications and paused events (S1); the stats question answered from BD-43; S8's operator notice and S10's actions name licences; S9 says EVENT_SCANNER is not the team's Door scanner (D-75); the D-75 and BD-43 flags cleared · `/pm`
- 2026-12-22 · flagged [[FR-43 Operator Panel Frontend Requirements]]: S1 Waiting on staff lists licence requests, verifications and paused events; the stats tiles come from GET /admin/stats (BD-43); S8 the operator notice names licences; S9 EVENT_SCANNER is not the team's Door scanner; S10 licence.* actions include suspend and restore. For /frontend
