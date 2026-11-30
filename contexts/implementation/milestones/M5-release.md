# M5 — Release validation and stabilization readiness

**M3.1-T03/T04 planning source binding:** https://github.com/adityaa11/bride-assistant.git at `d054e8a18c63a22ed3298e883143b73832e8c610`.

**PA-M2-T07-01 planning source binding:** https://github.com/adityaa11/bride-assistant.git at `ad10fb47284517d0a77bdc39d228764f03b4c630`.

**Status:** `planned` · **Advances:** every Project Context acceptance outcome.  
**Outcome:** A release candidate has complete product, accessibility, security, data-integrity, recovery, and operations evidence with a controlled go/no-go result. **Entry:** M3 and M4 gates pass or approved scope deferral is explicitly recorded. **Excludes:** new scope. **Handoff:** monitored operational ownership. **Risk:** launching with an untested critical boundary; any authorization, privacy, lifecycle, availability, or restore failure is no-go.

| ID | Bounded outcome / scope; exclusions | Dependencies | Interfaces and preserved/replaced boundary | Evidence / handoff | Fixture → backend replacement / open trigger |
| --- | --- | --- | --- | --- | --- |
| M5-W01 | Traceability-based end-to-end acceptance across every Project Context outcome; excludes untraced feature requests. | M3-W07/M4-W02–06 `sequence` | Exercises public/customer/admin and shared-record seams. | Result per acceptance row, defects or deferrals recorded; handoff W05. | N/A. |
| M5-W02 | Desktop/mobile responsive and critical-flow accessibility validation; excludes a new design system and M3.1 repair implementation. | M1-W07 plus implemented replacements and M3.1-T01/T02/T04 CK `PASS` for the public/home/booking/Booking Saya surfaces `interface` | Validates M1 contracts against real adapters. | Review evidence for public/customer/admin; handoff W05. | Confirms all M1 replacement invariants. |
| M5-W03 | Migration, Neon database/object backup/restore, document recovery, rollback/compatibility rehearsal; approve accountable RPO/RTO, backup terms and restore ownership. No production claim without account evidence. | M2-W01/M4-W07 `sequence`; H-M2-07-TECH `interface` | Validates operational data/document boundaries and the fifth D-03 decision; does not replace T07 behavior or M4 adapters. | Account-backed terms, owner/date/evidence and restore/rollback exercise; handoff W05. | N/A; unresolved recovery gate keeps proof disabled. |
| M5-W04 | Production observability and runbooks for status mistakes, WhatsApp outage, document failure, availability conflict; excludes tool selection beyond approved need. | M2-R01/M3-W07/M4-W07 `sequence` | Creates operational response seam. | Production-like runbook exercise/signals; handoff W05. | N/A. |
| M5-W05 | Explicit production activation/go-no-go review; excludes implicit approval. | M5-W01–04 `sequence` | Check separate technical, policy and operational states, all five D-03 approvals and trusted production profile before enabling proof. | Signed go/no-go or scoped non-proof deferral; operational handoff. | N/A; unresolved approval, class, adapter or recovery gate is no-go for proof. |

**Graph:** `M5-W01, M5-W02, M5-W03, M5-W04 → M5-W05`; the four predecessors are parallel-safe once their listed dependencies pass.  
**Exit:** traceability report, recovery/rollback evidence, runbooks, and critical checks pass. Failure means rework or a clearly scoped non-release; no silent progression.


**M3.1 handoff (updated 30 November 2026):** T01/T02 have CK `PASS` for home/booking and Booking Saya. T03 prepares the shared published-package card; T04 activates it on `/` and `/beranda` after T03 CK `PASS`, excluding `/booking` package selection. W02 consumes T01/T02/T04 reviewed live results for release validation; the M3 core exit and M4 backend handoffs stay unchanged. The mistaken M5-UI-T01 ticket is superseded history.
