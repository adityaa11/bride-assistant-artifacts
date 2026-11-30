# Cross-phase Verification and Readiness

**M3.1-T03/T04 planning source binding:** https://github.com/adityaa11/bride-assistant.git at `d054e8a18c63a22ed3298e883143b73832e8c610`.

**PA-M2-T07-01 planning source binding:** https://github.com/adityaa11/bride-assistant.git at `ad10fb47284517d0a77bdc39d228764f03b4c630`.

**Source code repository / M3 exit commit:** `https://github.com/adityaa11/bride-assistant.git` / `1981c95d1d8bd487e78b830c5bab6d282a6e16d9`.

| Concern | Evidence | Gate |
| --- | --- | --- |
| UI/fixture contract | Named scenarios, responsive visual review, loading/empty/error states, no direct fixture import in features; T18 route-level upload/read/replace/cleanup, isolated roots and public/customer negatives for Portfolio, Testimonials and Events | M1 and regression thereafter |
| Architecture and code efficiency | M1.1 source/use-path audit, reproducible finding register, targeted measurement for efficiency claims, explicit dispositions, conditional ticket reviews, and direct M1 contract regressions | M1.1 before M2 execution |
| Identity/authorization | Server-side role and cross-customer denial tests | M2 onward |
| Lifecycle/availability | M3: same-key replay/changed-payload conflict, valid/invalid admin transitions and manual payment confirmation, admin closure without a booking, successful-booking reservation, initial pending non-reservation, pending-exception retention, cross-surface date projection, transaction/concurrency conflict and customer privacy. M4: approved cancellation releases and reschedule moves the existing reservation atomically with status/history. | M3/M4/M5 |
| M3.1 live customer UI | T01: source-to-live home/booking comparison at 826px and 390px; zero own bookings, one published package, date selection, field alignment, long-content expansion and no horizontal overflow. T02: source-to-live Booking Saya comparison across its 1280/1050/820/640px reference boundaries and 390px, with own-record search/filter, status/history, empty/error, long-content and access-denial evidence. T03: component contract/preview/disclosure preparation proof. T04: fresh live `/` and `/beranda` call graph, rendered/keyboard/overflow and booking-link regression proof; `/booking` package selection stays unchanged. Preserve M3 server authority throughout. | T01/T02 CK PASS; T03 then T04 CK before M5-W02 consumes shared-card activation |
| Historic integrity | Immutable submitted form, package/promotion and final-price snapshots; append-only status history; promotion regression after catalogue changes | M3/M5 |
| Private bytes/content | Every uploaded proof/content byte passes through `DocumentStore`; T07 proves shared policy/profile isolation, five-minute disposable lifecycle and controlled-clock eight-month/ten-year start events; M4 proves live adapter, scanner, hold, private denial, audit order, permission and PDF range behavior | T07 technical; M4 production integration |
| Operations | Trusted environment identity and bidirectional adapter/data isolation; M5 account-backed database/object backup/restore, RPO/RTO ownership, runbooks and signals; M5-W05 explicit activation | M2/T07 technical, M5 production |

## Milestone gates

- M1: reviewed fixture scenarios, three T18 fixture media paths and their local `DocumentStore` byte seam, UI/backend replacement map and public/customer negatives; failure means revise fixtures/contracts.
- M1.1: audit findings are evidenced and disposed; accepted M1.1 refactors pass bounded review and preserve M1 behavior, visual fidelity, accessibility, security, and media boundaries; a justified no-refactor decision closes the conditional branch. Unresolved impact on M2 seams blocks exit.
- M2: approved D-02/D-05/D-06, protected-route/role denial, migration and adapter-contract evidence. T07's shared proof foundation passed technical CK with explicit pending D-03 decisions; failure would block only its dependent technical consumers.
- M3: [T01–T07 CK PASS and exit](milestones/M3-booking-core.md#m3-exit--29-november-2026) prove the local same-record, retry, snapshot, transition, closure/reservation, privacy and activation paths. M3 exit passes at `1981c95`; this does not claim deployment or provider adapter verification.
- M3.1: independent CK reviews T01 home/booking, T02 Booking Saya, T03 shared-card preparation, and T04 activation on `/` and `/beranda` against M1 T04/T09/T10/T11 references and user direction; `/booking` selection remains outside T04; no M3 backend migration or release claim.
- M4: proof/content privacy, shared retention/hold/scanner behavior, request/approval and publication evidence; missing D-03 decisions keep production proof disabled.
- M5: every Project Context acceptance row has a result; account-backed recovery and all five D-03 approvals are checked. M5-W05 alone authorizes production proof activation; critical authorization, privacy, lifecycle, availability or restore failure is no-go.

## Readiness split

Implementation-context readiness is `ready` for M4 ticket planning from Project v3.3, Stack v1.5, approved M2/M2.1 handoffs and the M3 exit. M4 work must retain its own D-03, D-04, content-permission and provider gates where applicable. M5 remains gated by M4 and account-backed recovery and activation evidence. The local M3 exit does not authorize production proof media access or release.
