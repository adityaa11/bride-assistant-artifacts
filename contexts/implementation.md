# Implementation Context — Bride Assistant Planner / Ranur Bridal Care

**PA-M2-T07-01 planning source binding:** https://github.com/adityaa11/bride-assistant.git at `ad10fb47284517d0a77bdc39d228764f03b4c630`.

**Context ID:** `BAP-IMPLEMENTATION-CONTEXT` · **Revision:** `3.9` · **Date:** 30 November 2026
**M3.1-T03/T04/T05 planning source binding:** https://github.com/adityaa11/bride-assistant.git at `d054e8a18c63a22ed3298e883143b73832e8c610`.
**Status:** `ready` · **Project state:** `hybrid` · **Ticket-generation readiness:** `M1.1/M2/M2.1/M3/M3.1 exits PASS; M4 ordinary-route inventory recorded; bounded ticket-set planning may proceed; M4/M5 production gates retained`
**Source code repository / M3.1 exit commit:** `https://github.com/adityaa11/bride-assistant.git` / `41f59e58c7bd4cb2a2f03259f6a172cc5f593ec5` (prior planning baseline: `fcaae2455308f10f2e46a0092fa097135b56994d`).

M3-W01–W05 carry Project D8: reject same-package promotion date overlaps at admin creation/edit, then automatically apply the one eligible published/active promotion using the booking creation date in Asia/Jakarta and persist its price snapshot. The `0003` first-admin bootstrap is the approved [M2.1 predecessor](implementation/milestones/M2.1-first-admin-bootstrap.md). M3 SQL-01/04/07 received their required proposal confirmations, actual rendered ERDs and fresh Docker comparisons during their ticket reviews; [M3 exit](implementation/milestones/M3-booking-core.md#m3-exit--29-november-2026) records the approved handoff.

## Read first

1. This routing index, then [milestone map](implementation/milestones.md).
2. For M4 planning, read [M3.1 exit](implementation/milestones/M3.1-customer-ui-realignment.md#m31-exit--30-november-2026), [M3 exit](implementation/milestones/M3-booking-core.md#m3-exit--29-november-2026), [M4](implementation/milestones/M4-evidence-publishing.md), the [M4 route/control inventory](implementation/m4-route-control-inventory.md), the [M2.1 admin handoff](implementation/milestones/M2.1-first-admin-bootstrap.md), [architecture](implementation/architecture.md), [decisions](implementation/decisions.md), and [verification](implementation/verification.md).
3. M1.1 has no refactor ticket after its [W02 decision](../evidence/M1.1-W02-disposition-79b3478.md). M2 and M3 tickets T01–T07 and M2.1-T01 have CK `PASS`; generate M4 tickets only against their direct handoffs, the [M3.1 prevention review](implementation/milestones/M4-evidence-publishing.md#m31-lessons-applied-to-m4-planning--30-november-2026), and still-open decision gates.
4. For M5 planning, read the [M5 assembled-route gate](implementation/milestones/M5-release.md#m31-prevention-gate-for-m5--30-november-2026) and [verification map](implementation/verification.md); use M4's actual ticket handoffs or explicit deferrals when they exist.

## Current execution

| Next milestone | Eligible packages | Blocking decisions | Required predecessor evidence |
| --- | --- | --- | --- |
| M1.1 — Architecture audit and bounded refactor | Complete; W03 skipped after W02 no-refactor decision | None | T01 CK PASS and [W02/exit record](implementation/milestones/M1.1-architecture-audit-refactor.md#w02-reconciliation-and-m11-exit--23-november-2026) at `79b3478`. |
| M2 — Authoritative foundation | Complete; technical exit `PASS` | None for M2 exit | [T01–T07 CK approvals and exit record](implementation/milestones/M2-foundation.md#m2-exit--24-november-2026). |
| M2.1 — First-admin bootstrap | Complete; CK `PASS` | None | [M2.1-T01 CK](../feedback/M2.1-T01-first-admin-bootstrap-fcaae24-ck.md), confirmed 0003 proposal and actual ERD. |
| M3 — Authoritative booking core | Complete; T01–T07 CK `PASS` | None for M3 exit | [M3 exit](implementation/milestones/M3-booking-core.md#m3-exit--29-november-2026) and H-M3-07 at `1981c95`. |
| [M3.1 — live customer UI realignment](implementation/milestones/M3.1-customer-ui-realignment.md) | Complete; T01–T08 CK `PASS` | None for local M3.1 exit | [M3.1 exit](implementation/milestones/M3.1-customer-ui-realignment.md#m31-exit--30-november-2026); reviewed public/customer handoffs to M5-W02. |
| M4–M5 | M4 planning may continue in parallel; M5 remains planned | D-03/D-04 and customer-CRUD authority as applicable | M3/M3.1 handoffs, [M4 route inventory](implementation/m4-route-control-inventory.md), [M5 assembled-route gate](implementation/milestones/M5-release.md#m31-prevention-gate-for-m5--30-november-2026), and production-hardening gates. |

## Target-product baseline

Ranur Bridal Care will receive one responsive web application with public discovery, a customer workspace, and a separate admin workspace. Customers can discover packages, sign in, submit one durable booking request, follow its official status, and optionally hand off payment proof; admin controls catalogue, official decisions, availability, and published content. The shared booking record—not WhatsApp—remains authoritative. A date is unavailable through deliberate admin closure or a `Booking Berhasil` booking; pending bookings alone do not reserve dates. Snapshots prevent later catalogue changes from rewriting history. Claims are documented or user-intent in [Project Context](project.md) and [Stack Context](stack.md).

The system boundary is Next.js/React/TypeScript, Better Auth, PostgreSQL, Zod, `DocumentStore`, and `wa.me` handoff. Payment gateways, automated WhatsApp, native mobile, and browser-local production state are excluded. Server-enforced role/ownership, transactional availability, private proof bytes, and published-only public content are material quality constraints.

## Production-aligned environment principle

[PA-M2-T07-01](implementation/decisions/PA-M2-T07-01-approved.md) establishes a project-wide separation: versioned policy authority and approval evidence → environment profile and adapter selection → validation against policy and trusted deployment identity → validated runtime values consumed by shared domain behavior. Production requirements remain authoritative. Development/test may use synthetic data, controlled clocks, shortened intervals and disposable resources only through validated profiles. Production cannot activate test adapters or shortened controls; development/test cannot target production data, object stores or credentials. Unknown combinations fail closed. Each package owns only its named subset of this principle; T07 owns the proof-policy foundation, M4 owns live proof integration, and M5 owns recovery and release.

## Repository reconciliation

`hybrid` — the repository retains the M1 fixture/review routes and local Portfolio, Testimonials and Events media paths, while M2 supplies persistent auth and M3 supplies authoritative catalogue, booking and date decisions at the exit commit. The standalone customer/admin HTML remains UI reference evidence, not production data. T07 activated the protected booking and availability routes and retired their production fixture/localStorage decisions; named M1 review routes remain non-authoritative. The production `DocumentStore` adapter, proof/exception flows, governed content and release evidence remain for M4/M5.

## Registries

### Milestones

| ID | Status | Detail | Direct dependencies | Read when |
| --- | --- | --- | --- | --- |
| M1 | complete | [Fixture UI](implementation/milestones/M1-fixture-ui.md) | — | Reviewed fixture/UI baseline and exit evidence. |
| M1.1 | complete | [Architecture audit and bounded refactor](implementation/milestones/M1.1-architecture-audit-refactor.md) | M1 | T01 audit approved; W02 no-refactor decision; conditional W03 skipped; exit PASS at `79b3478`. |
| M2 | complete | [Foundation](implementation/milestones/M2-foundation.md) | M1.1 | T01–T07 CK `PASS`; technical exit recorded, with M4/M5 production gates retained. |
| M2.1 | complete | [First-admin bootstrap](implementation/milestones/M2.1-first-admin-bootstrap.md) | M2-T03/T04/T05 | CK `PASS`; approved 0003 ERD and admin sign-in handoff. |
| M3 | complete | [Booking core](implementation/milestones/M3-booking-core.md) | M2; M2.1 for W02/W06 admin activation | T01–T07 CK `PASS`; H-M3-07 reservation/date transaction and activated routes hand off to M4/M5. |
| M3.1 | complete | [Live customer UI and package-card standardization](implementation/milestones/M3.1-customer-ui-realignment.md) | M3; M1 T04/T09/T10/T11 references | T01–T08 CK `PASS`; confirmed T03 ERD and actual schema review; M5-W02 consumes reviewed public/customer results including T08. |
| M4 | planned | [Evidence & publishing](implementation/milestones/M4-evidence-publishing.md) | M3/M3.1; D-03/D-04 and customer-CRUD authority as applicable | [Ordinary-route inventory](implementation/m4-route-control-inventory.md) recorded; bounded ticket-set planning may proceed, while decision-gated branches remain unready for executable tickets; W03/W04 consume H-M3-07. |
| M5 | planned | [Release readiness](implementation/milestones/M5-release.md) | M3/M3.1, M4 | W01/W02 independently audit assembled ordinary routes; W05 retains go/no-go. |

### Decisions

| ID | Status | Detail | Affects |
| --- | --- | --- | --- |
| D-01 | superseded | [Decision register](implementation/decisions.md#d-01-vercel-application-and-documentstore-platform) | Historical; replaced by D-06 |
| D-02 | confirmed | [Decision register](implementation/decisions.md#d-02-runtime-and-auth-data-integration) | M2–M5 / M2-R02 |
| D-03 | confirmed technical foundation; five production approvals pending | [Decision register](implementation/decisions.md#d-03-sensitive-document-policy) and [PA-M2-T07-01](implementation/decisions/PA-M2-T07-01-approved.md) | T07 technical CK can precede approvals; M4/M5 activation remains gated |
| D-04 | deferred | [Decision register](implementation/decisions.md#d-04-official-whatsapp-handoff) | M3–M4; [code `.env.example`](https://github.com/adityaa11/bride-assistant/blob/1981c95d1d8bd487e78b830c5bab6d282a6e16d9/.env.example) |
| D-05 | confirmed | [Decision register](implementation/decisions.md#d-05-production-postgresql-provider-and-location) | M2–M5 / M2-R01 |
| D-06 | confirmed | [Decision register](implementation/decisions.md#d-06-production-documentstore-provider-and-location) | M2–M5 / M2-R01, M4-W01 |
| D-C05 | confirmed | [Decision register](implementation/decisions.md#confirmed-constraints) | M1-W07, M3-W07 / admin closure and successful-booking availability |

## Change routing

- Package or interface change: update its milestone record, package graph, fixture-replacement map, and this registry.
- Decision change: update decisions and architecture first; mark dependent milestones `revisiting` or context `stale` where boundaries change.
- Project/Stack Context change: reassess target baseline and affected milestones before generating dependent tickets.
- Evidence that a fixture/backend contract diverges: update its M1 fixture-replacement row and successor backend package together.
- M1.1 audit finding: record evidence and disposition before creating a refactor ticket; refresh affected context decisions if a candidate crosses an accepted boundary.

## Readiness

`ready`: M1/M1.1 fixture and architecture exits, M2 technical exit, M2.1 first-admin handoff, and M3 booking-core exit are recorded. M3 T01–T07 CK `PASS` establishes durable catalogue/booking facts, retry-safe submission, official admin status and transactional date closure/reservation in the disposable local profile. H-M3-07 is the M4 exception interface; M4 cancellation approval must release its reservation in the shared date transaction, while a pending exception retains it. The payment-proof capability remains in the product plan. M4/M5 production policy, provider integration, recovery and activation remain gated until their accountable approvals and evidence exist. The official WhatsApp number remains deferred and the live handoff disabled.
