# M4 ticket freeze, order and review proposal

- Source code: `https://github.com/adityaa11/bride-assistant.git` at `41f59e58c7bd4cb2a2f03259f6a172cc5f593ec5`.
- Authority: [Project](../../contexts/project.md), [Stack](../../contexts/stack.md), [Implementation Context](../../contexts/implementation.md), [M4 milestone](../../contexts/implementation/milestones/M4-evidence-publishing.md), [M4 route inventory](../../contexts/implementation/m4-route-control-inventory.md), [cross-phase verification](../../contexts/implementation/verification.md), and the focused proposals in this directory.
- State: proposed planning map, **not executable tickets**. No GO/CK/CFC/HMN action follows from this document.

## Dependency batches

| Batch | Candidate owner | Required predecessor and consumer | Gate before ticket freeze or activation |
| --- | --- | --- | --- |
| A | W08a truthful help | M3-T05 prepared communication aid → M5-W02 | Ticket-scoped Review Contract; no SQL. Can be frozen separately. |
| A | W03 cancellation | M3-T07 date transaction → W04/M5 | Confirm M4-SQL-02 rendered ERD and rejected-request behavior before migration-dependent work. |
| B | W04 reschedule | W03 shared request schema and M3-T07 date transaction → M5 | Consume W03's committed schema, not a parallel duplicate; confirm M4-SQL-02 for W04 dependency. |
| A | W01 proof byte/linkage preparation | M2-T06/H-M2-07-TECH → W02/W05 | Confirm M4-SQL-01; narrow Neon adapter check; no production activation. |
| B | W02 proof upload/review | W01 + M3 admin/owner booking → W07/M5 | Technical/protected work may be scoped under a disabled production profile; activation waits on D-03 scanner/privacy controls and M5-W05. |
| B | W05 durable content | M2 authorization/byte seam, W01 adapter where media used → W06 | Confirm M4-SQL-03; permission decision before publishing. Draft-only scope may be separately bounded. |
| C | W06 public governed reads | W05 authorized projection → M5 | Permission basis and withdrawal behavior approved; no draft/private byte leak. |
| C | W07 proof controls | W01/W02 and H-M2-07-TECH → M5-W03/W05 | Four accountable D-03 decisions plus actual control evidence. |
| Separate | W08b live help | W08a + D-04 → M5 | Official number and procedure approved. |
| Separate | W09 customer directory | M2 identity + M3 booking reads → M5 | Confirm read-only boundary; edit/delete requires separate ownership/history/retention decision. |

W03/W01/W05 are parallel only after their independent SQL proposals and own gates. W03→W04 and W05→W06 are required sequence. A bounded set can proceed for confirmed subsets without treating later gates as approved. No ticket exists solely to restate evidence or workflow bookkeeping.

## Expected-use paths and retirement

- Proof: protected owner upload → validated bytes → `DocumentStore` + SQL record/audit → authorized admin review → same customer record. Retire production fixture/local byte fallback; retain named review fixtures only.
- Exceptions: owner `/booking-saya` request → one booking/request transaction → admin `/admin/bookings` decision → status/history/reservation and date-only customer calendar. Retire fixture exception actions.
- Content: admin `/admin/content` or `/admin/events` write → durable record/media/authorization → W06 published-only `/` projection and active event filter. Retire ordinary fixture commands, fixture media and permanently empty public arrays.
- Help: `/bantuan`/post-submit → truthful unavailable or approved link. Never infer official number or replace saved booking authority.
- Directory: admin identity → real customer ID and booking history → live booking detail. Retire fixture names-as-keys and fixture detail links.

Each material production function must have an actual production caller and an observable endpoint; unit tests alone do not prove activation. Preparation-only work names its immediate consuming ticket. T01/T02/T05 byte/control seams cannot create dormant production fallbacks.

## Review bindings

| ID | Candidate evidence requirement |
| --- | --- |
| RC-M4-01 | Fresh Docker migration, actual rendered ERD committed to Atlas evidence and compared against the fresh schema for each confirmed SQL migration; W09 cites the rendered unchanged-schema ERD and fresh current-state comparison. No test seed in migration graph. |
| RC-M4-02 | Role/owner denial before record or byte access; other-customer facts and private storage keys absent from public output. |
| RC-M4-03 | Concurrent cancellation/reschedule/date-closure conflict and rollback, pending old-date reservation, approved release/move, same booking ID and ordered status history. |
| RC-M4-04 | Proof file validation, scanner fail-closed, hold/retention, private read, deletion retry and booking-history preservation, with a separate official status action. |
| RC-M4-05 | Admin write → authorized published public read; draft/withdrawn/media denial; event filters produce real results; empty and read-failure states differ. |
| RC-M4-06 | Current-revision ordinary-route desktop/mobile/keyboard captures, action-to-result path, focus, labels, long content, denied/unavailable capability and M3/M3.1 regression. |
| RC-M4-07 | Only W01's changed Neon Object Storage adapter receives the smallest provider-specific check; reuse approved M2 Vercel/Neon baseline for local tickets. M5-W03 owns account-backed recovery; M5-W05 owns release. |

Future frozen tickets must map each accepted criterion to ticket-specific binary Review Contract rows, including security readiness IDs from the [set assessment](README.md). This table is a planning checklist, not a second acceptance contract. Use disposable local Docker PostgreSQL and local `DocumentStore` for tests. An actual deployment/provider claim requires its named remote evidence.

## Proposed notification extension — not yet an accepted work package

[Shared transactional outbox and customer/admin inbox proposal](notification-outbox-proposal.md) responds to the fixed-empty customer bell and absent admin notification control. After a product scope decision and accepted context refresh, split the durable outbox/domain-producer/worker owner from customer and admin inbox UI owners if each remains a bounded GO/CK review. The common writer consumes current domain-specific source IDs within the same transaction; the generic worker only reads the outbox. No audit table becomes the inbox, and no unsupported domain action is claimed as covered. M5-W01/W02 would validate both ordinary routes, while M5-W04 would observe worker lag/failures. M4-SQL-04 has a separate rendered ERD confirmation gate.
