# M4 evidence, exceptions, and governed publishing — ticket-set assessment

- Set ID: `BAP-M4-SET-01`; state: **not-ready**; planning revision 0.4; selected milestone M4, work packages W01–W09.
- Source code: `https://github.com/adityaa11/bride-assistant.git` at `41f59e58c7bd4cb2a2f03259f6a172cc5f593ec5`.
- Authority: [Project Context](../../contexts/project.md), [Stack Context](../../contexts/stack.md), [Implementation Context](../../contexts/implementation.md), [M4 milestone](../../contexts/implementation/milestones/M4-evidence-publishing.md), [ordinary-route inventory](../../contexts/implementation/m4-route-control-inventory.md), [architecture](../../contexts/implementation/architecture.md), [decisions](../../contexts/implementation/decisions.md), and [verification](../../contexts/implementation/verification.md).
- Direct accepted inputs: M2-T05 authorization and M2-T06 repository/DocumentStore contracts; H-M2-07-TECH and its CK-approved technical foundation; M2.1 admin entry; M3-T07 date transaction and M3 exit; M3.1 T01–T08 UI exit. This assessment creates no SQL migration, runnable ticket, code, GO authorization, or production activation. The three original SQL proposals and rendered before/after ERDs are in the [migration proposal](migration-proposal.md); the newly requested [M4-SQL-04 outbox proposal](notification-outbox-proposal.md) has a separate rendered ERD and context-refresh gate. Explicit confirmation is pending for all SQL work.
- Initial pre-write artifact status (revision 0.1): staged index empty, no tracked modifications; four pre-existing untracked paths: `checkpoints/.gitkeep`, `evidence/.gitkeep`, `feedback/.gitkeep`, `tickets/.gitkeep`. Reserved new path: `tickets/m4-evidence-publishing/README.md` only. No collision.

## Single-directory review package

All M4 proposal Markdown and its rendered ERDs are in this directory. Start with the [decision ledger](decision-ledger.md), then review the focused records below. These are planning proposals, not approved tickets or implementation authority.

| Review record | What it resolves |
| --- | --- |
| [SQL migration proposal](migration-proposal.md) | M4-SQL-01/02/03 definitions, purpose, responsibilities and rendered before/after proof, exception and content ERDs. |
| [Proof integration and controls](proof-controls-proposal.md) | W01/W02/W07 byte, review, retention, scanner, hold and D-03 handoffs. |
| [Exception workflows](exception-workflows-proposal.md) | W03/W04 cancellation/reschedule path and explicit rejection choice. |
| [Content and publication](content-publication-proposal.md) | W05/W06 durable admin content, media permission and public reads. |
| [Help and customer directory](help-directory-proposal.md) | W08a/W08b D-04 split and W09 read-only/CRUD decision, with a rendered unchanged-schema ERD. |
| [Execution and review](execution-review-proposal.md) | Dependency batches, actual use paths, fixture retirement and evidence gates. |
| [Decision ledger](decision-ledger.md) | Every pending confirmation, accountable owner and dependent gate. |
| [Shared outbox and in-app notifications](notification-outbox-proposal.md) | User-raised customer/admin notification gap, generic transaction/outbox consumer, source coverage, proposed M4-SQL-04 and rendered ERD. |

## Candidate registry and ownership

| Candidate | Distinct outcome / owner | Prerequisite and handoff | Freeze status |
| --- | --- | --- | --- |
| M4-T01 / W01 | Neon Object Storage adapter, private byte retrieval and durable proof linkage/deletion port; one byte owner | M2-T06/H-M2-07-TECH → T02/T05; provider-path change requires the smallest account-backed adapter check | Rendered M4-SQL-01 proposal is available; explicit confirmation and exact operational adapter contract remain pending; production proof remains disabled under D-03. |
| M4-T02 / W02 | Customer upload and admin review of the same proof record; review alone does not alter official booking status | T01 + M3 booking owner/admin services → W07/M5 | Blocked by T01; D-03 controls must fail closed, with release activation reserved to M5-W05. |
| M4-T03 / W03 | Customer cancellation request and admin decision, including atomic reservation release only on approval | H-M3-07 → M5 route validation | Bounded domain outcome; has rendered M4-SQL-02 proposal; explicit confirmation, including rejection behavior, remains required before SQL-dependent GO. |
| M4-T04 / W04 | Customer reschedule request and admin decision, including atomic old-date/new-date move | H-M3-07 → M5 route validation; sequence after T03 shared request schema; separate domain outcome | Bounded domain outcome; has rendered M4-SQL-02 proposal; explicit confirmation, including rejection behavior, remains required before SQL-dependent GO. |
| M4-T05 / W05 | Authorized durable content CRUD and media association on /admin/content and /admin/events | M2 authorization/DocumentStore + T01 adapter → T06 | Draft management can be scoped technically; publication requires per-item permission basis, withdrawal and ownership rules. Rendered M4-SQL-03 proposal is available; explicit confirmation and publication-permission decision remain required. |
| M4-T06 / W06 | Public published-only portfolio, testimonial and dated-event reads, including real All/Upcoming/Past filtering | T05 governed records → M5 | Blocked on T05 publication authority; no public proof or draft byte path. |
| M4-T07 / W07 | Production proof control/policy validation and four accountable D-03 decisions | T01–T06 relevant controls + H-M2-07-TECH → M5-W03/W05 | Blocked on PDP, scanner, hold and statutory-classification approvals; recovery remains M5-W03. |
| M4-T08a / W08 | Truthful unavailable help control on /bantuan and post-submit handoff | M3-T05 prepared link → M5 | A separately executable UI slice is possible without D-04; no number or live link inferred. |
| M4-T08b / W08 | Official configured WhatsApp link and procedure | T08a + D-04 → M5 | Blocked on official number and handling procedure. |
| M4-T09 / W09 | Authorized customer directory and live booking-history links | M2 identity + M3 booking reads → M5 | Even read-only scope needs explicit bounded approval; edit/delete ownership, history and retention semantics remain undecided. |

Additional tickets above are justified only by separate byte-provider, proof-review, exception transaction, content write, public read, policy, help and directory authority boundaries. T08a/b split a currently truthful UI repair from the later official communication decision. The producer owns its contract; consumers prove only their handoff. No CK failure repair or duplicated owner is included.

## Entry, endpoint, activation and retirement map

- Proof: authenticated owner booking → validated proof upload → private DocumentStore byte plus linked metadata/audit → authorized admin review and private owner/admin retrieval. T01 prepares the adapter/linkage for T02; T02 activates only under its accepted gates. No public key/URL, local fixture byte fallback or upload-implies-status transition.
- Cancellation: owner booking at Booking Berhasil → request with reason → pending state/history while reservation remains → admin approval/rejection → atomic status/history and reservation release only on approval → both ordinary customer/admin routes and date-only calendar. T03 owns the transaction and UI path; fixture exception commands become unreachable.
- Reschedule: same owner/record → requested date → pending state/history while old date stays reserved → admin decision → lock/check both dates, atomically move reservation and update date/status/history or roll back → both routes/calendars. T04 owns the transaction and UI path; no partial date release.
- Content: authorized admin content/event command → durable record and one DocumentStore association → governed publication state → T06 published-only projection and authorized media → public portfolio/events. T05 retires ordinary fixture commands/media; T06 retires permanently empty public collections and inert event filters. Review-only fixture routes remain non-authoritative.
- Help: /bantuan and post-submit → honest unavailable state (T08a), then only after D-04 an approved configured link (T08b). Saved booking remains authoritative.
- Directory: admin identity → real customer/booking read → live detail link; T09 retires fixture identities and fixture detail links only after its scope decision.
- W07 validates production proof controls; it does not replace T02 route activation or M5 release authority. Each active ticket must prove actual ordinary route-to-effect; unit-only paths are insufficient. M5-W01/W02 receive route evidence, M5-W03 recovery, M5-W05 release.

## Reuse decisions

| ID | Decision and evidence | Owner / consumers / boundary |
| --- | --- | --- |
| RD-M4-01 | `reuse-existing`: M2-T05 `authorizeRequest` and M2-T06 authorized repository result contract already provide actor, parsed input, typed absence/conflict/failure. | M2 owns; T02–T06/T09 consume. Record ownership is checked after session/role, before byte access. |
| RD-M4-02 | `reuse-existing`: `shared/document-store.ts` owns put/read; local adapter is disposable and its keys confer no permission. | M2 contract; T01 implements Neon, T02/T05 consume. One production byte owner; no generic second store. |
| RD-M4-03 | `reuse-existing`: H-M3-07 `lockDate`, reservation and closure transaction semantics. | M3 owns date invariant; T03/T04 consume, each with operation-specific atomic transition. |
| RD-M4-04 | `keep-local`: proof review, content publication and booking exception approval have different asset, permission and audit lifecycles. | T02/T05/T03/T04 own their domain rule; shared authorization/byte/date primitives do not merge these policies. |
| RD-M4-05 | `planning-required`: M4-SQL-02 proposes one shared exception-request ledger for T03/T04. | T03 would own and T04 would consume after explicit ERD and rejection-behavior confirmation; no speculative generic request registry. |

## Security readiness

Scoped lens: OWASP ASVS 5.0.0, OWASP Top 10:2025, NIST CSF 2.0 and NIST SP 800-53 Release 5.2.0. These references guide the review; authority remains Project/Stack/Implementation Context and accepted handoffs.

| ID | Disposition | Boundary, authority, required review binding |
| --- | --- | --- |
| SEC-M4-01 | implement-now | Owner/admin record authorization before proof, exception, content or directory access; Project role/privacy and M2-T05. RC-M4-SEC-01 must prove other-customer and non-admin denial through actual routes and no byte read. |
| SEC-M4-02 | implement-now | Atomic date/status/history integrity, pending reservation retention and stale/concurrent conflict; Project D2/D7 and H-M3-07. RC-M4-SEC-02 must prove Docker transaction/rollback and date-only projection. |
| SEC-M4-03 | implement-now | Private proof and draft/media publication denial, key not authority, validated bytes and separate review/status action; D-03, M2-T06 and M4 milestone. RC-M4-SEC-03 must prove invalid/absent/denied and no public proof URL. |
| SEC-M4-04 | preserve-seam | Policy authority/profile/runtime separation from PA-M2-T07-01; T01/T02/W07 must consume validated configuration without environment-name policy branches. RC-M4-SEC-04 checks the composition boundary. |
| SEC-M4-05 | deferred-policy | D-03 PDP, scanner, hold, statutory class and M5 recovery values; W07/M5 owners. No production proof activation until approved. |
| SEC-M4-06 | deferred-policy | Per-item customer media permission/withdrawal evidence; W05/W06 cannot infer it from a publish flag. |
| SEC-M4-07 | deferred-policy | Official WhatsApp contact/procedure and customer CRUD authority; W08b/W09 owners. |

No planning-review-required change to accepted architecture was found; unresolved policy blocks the affected candidate tickets rather than authorizing an inferred control.

## UI readiness and proof

Established Soft Rose Atelier visual contract, State 2. Existing customer/admin pages are Mode A; newly added proof and exception action surfaces use the same established hierarchy. T02–T06/T08/T09 must preserve the distinct customer, admin and public frames, readable status and one primary action per region. Current-revision desktop/mobile and keyboard captures must show zero, loading, read failure, invalid/denied, pending and success states where applicable. Customer and admin views must show the same record; content publish must reach the public route. M1/M3.1 committed captures may serve as unchanged comparison baselines; current changed action/route observations must be freshly captured. Visible clipboard, upload, link and filter controls need actual success and denied/unavailable behavior. Preserve CSP and existing asset/origin policy; no new browser source is authorized here.

## SQL and local verification gate

Current tables implicated by W03/W04: `auth.user(id PK)` 1→many `booking(customer_id FK, id PK)`; `booking(id PK)` 1→many `booking_status_history(booking_id FK, id PK)`; `booking(id PK)` 1→0..1 `booking_date_reservation(booking_id PK/FK, wedding_date UNIQUE)`; `admin_closed_date(date PK)` is independent and conflicts through the shared date lock. Durable request facts are not represented in this schema. A proposed migration must define exact request tables/columns, keys, FK/cardinality, reason/date/decision history, cancellation rejection/retry and reschedule date semantics, then show a rendered before/after ERD and definition/purpose/responsibilities. Obtain **fresh explicit user confirmation** before writing, changing, removing or running any SQL migration or beginning migration-dependent implementation. Repeat if the proposal materially changes. W01/W05 have separate SQL proposals. GO/CFC must commit actual rendered ERDs, embed them in checkpoints and compare against a freshly migrated disposable Docker database; CK must inspect them. Test-only data uses disposable Docker transactions/containers and local DocumentStore, never a seed migration. A changed Neon object adapter warrants the smallest provider-path check; prior M2 provider baseline is reused elsewhere.

## Exact blockers and next eligible work

This set is **not-ready** under the ticket-set finalization gate: T01/T03/T04/T05 now have concrete SQL proposals and rendered ERDs but require separate explicit confirmation; T05/T06 need a publication-permission decision; T07 needs four D-03 approvals; T08b needs D-04; T09 needs a bounded customer-directory/CRUD decision. The candidate registry is a planning map, not frozen executable tickets. The first bounded executable opportunity is T08a after a ticket-specific Review Contract is written; T03/T04 can follow their confirmed ERD proposals, independently of D-03/D-04. No automatic GO/CK/CFC/HMN follows from this record.

## Revision 0.2 — rendered SQL proposal (30 November 2026)

[M4-SQL-01/02/03 definitions, purposes, responsibilities and before/after ERDs](migration-proposal.md) are proposed for user review only. No migration or dependent implementation is authorized by this record. The exception-rejection behavior and one-batch-per-booking rule are explicit proposed choices; D-03 and publication permission decisions remain separate gates.

## Revision 0.3 — consolidated M4 review package (30 November 2026)

The single-directory records above cover every M4 W01–W09 work package and its SQL, policy, product, route, security, UI and validation proposal. The decision ledger is the reviewer entry point. The set remains **not-ready** until the applicable explicit decisions are recorded; no runnable ticket, SQL migration, code or production activation is created by this package.

## Revision 0.4 — notification and outbox planning gap (30 November 2026)

The customer frame has a fixed empty notification bell and the admin frame has no bell; Stack Context explicitly deferred notifications. The user requested a generic pattern that consumes domain-specific events without replacing their audit trails. [This proposal](notification-outbox-proposal.md) defines transactional event capture, a generic outbox consumer and recipient inboxes, with [rendered before/after ERD](proposed-notification-erd.png). It is **new proposed scope**, not a frozen M4 ticket or accepted context amendment. Event coverage, recipients, retention and M4-SQL-04 require separate decisions; M5 would validate and observe the assembled path after authorization. Existing M4-SQL-01/02/03 definitions are unchanged.
