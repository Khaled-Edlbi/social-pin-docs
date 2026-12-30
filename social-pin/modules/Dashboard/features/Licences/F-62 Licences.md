---
id: F-62
type: feature
module: dashboard
feature: licences
priority: high
release: mvp
screens: []
depends: ["F-45 Organizer Account & Team", "F-44 Organizers & Events Oversight"]
affects: ["F-45 Organizer Account & Team", "F-44 Organizers & Events Oversight", "F-46 Event Setup & Publishing", "F-47 Tickets & Registration", "F-49 Exhibitors & Booths"]
related: ["D-78 Licences in the first release", "D-76 Licences come later", "D-42 An organizer is an approved company", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "F-27 Payments & Orders"]
created: 2026-12-22
updated: 2026-12-28
tags: [feature, module/dashboard, priority/high, release/mvp]
---

# Licences

**Backend:** S1–S11 on `main` 2026-12-28 ([[BD-52 Licences Backend Delivery|BD-52]], [[BI-34 Licences Backend Integration|BI-34]]); reading the notices and the exhibitor invite's refusal pending, creating an event at the limit held · **Priority:** High · **Release:** MVP · **Deadline:** — · **Module:** [[M-10 Dashboard Module|Dashboard]]

**Layers:** [[S-129 Licences Story|Story]] · [[FR-55 Licences Frontend Requirements|Frontend Requirements]] · [[BD-52 Licences Backend Delivery|Backend Delivery]] · [[BI-34 Licences Backend Integration|Backend Integration]] · [[Licences Frontend Delivery|Frontend Delivery]] · [[QB-27 Licences QA Backend|QA Backend]] · [[Licences QA Frontend|QA Frontend]]

A company runs events on Social Pin with an **Events manager licence** ([[D-78 Licences in the first release]]). The licence is the company's, yearly, and sets how many events, attendees and exhibitors it may have. It **replaces "ask to organize"**: a company asks for a licence with a plan and its business details instead of asking to be approved ([[D-42 An organizer is an approved company]]). It can start drafts at once; publishing and payouts wait until Social Pin staff have verified the business and granted the licence.

In the first release the **super admin verifies and grants the licence by hand**, with a reason kept in the audit trail, and the company **pays outside the app**. Buying a licence online comes with Stripe ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]).

## Design reference

| Screen | Name | Note |
|---|---|---|
| [Organizer · Licence](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgLicence) | The company's licence | plan, limits used, end date |
| Organizer · Buy a licence | Ask for a licence | plan and business details; buying online later |
| Admin · Licences | Staff verify and grant | Admin Console |

No ids in [[Screen Index]]: the Dashboard design's artboards are linked by name.

## Product rules

- **One Events manager licence per company**, yearly, owned by the company, never by a person.
- **Plans:** **Starter** (2 events, 2,000 attendees, 10 exhibitors), **Standard** (5 events, 5,000 attendees, 20 exhibitors), and **limits made by staff** for a company that needs others.
- A company **asks for a licence** with a plan and its business details. It can **make drafts at once**; **publishing and payouts wait until staff verify the business**.
- In the first release the **super admin verifies the business and grants the licence by hand**, with a **reason kept in the audit trail** ([[F-42 Operator Panel]]). Payment happens **outside the app**; buying online comes with Stripe.
- **At 80% of a limit** the owner is warned. **At 100%** new sign-ups (attendees) or exhibitor invitations stop, and the owner is told.
- **Renew or upgrade keeps the same end date**: an upgrade changes the limits for the rest of the year.
- **When a licence ends**, live and open-ended events keep running; **nothing new can be published**. The owner is **warned 30 days before the end**.

## Decisions

- [[ND-76 Licences in the first release]] → [[D-76 Licences come later]] (decided 2026-12-22): **replaced** by D-78.
- [[ND-78 Revisit licences in the first release]] → [[D-78 Licences in the first release]] (decided 2026-12-22): licences in the first release, as above.

## Related

- [[F-45 Organizer Account & Team]] — the company asks for a licence there, in place of asking to organize; the owner sees the licence and its limits.
- [[F-44 Organizers & Events Oversight]] — staff verify the business and grant the licence in the Admin Console, in place of approving a company.
- [[F-46 Event Setup & Publishing]] — drafts at once; publishing waits for the licence and stops when it has ended or the event limit is reached.
- [[F-47 Tickets & Registration]] — new sign-ups stop at the attendee limit.
- [[F-49 Exhibitors & Booths]] — exhibitor invitations stop at the exhibitor limit.
- [[F-27 Payments & Orders]] — payouts wait for the verified business; buying the licence online comes with Stripe.

Project context: [[Architecture]] · [[API Conventions]] · [[Spec Map]]

## Log

- 2026-12-22 · created on Omar Fostok's word, release MVP, from [[D-78 Licences in the first release]] · `/owner`
