# M4 proof integration and production-control proposal

- Source code: `https://github.com/adityaa11/bride-assistant.git` at `41f59e58c7bd4cb2a2f03259f6a172cc5f593ec5`.
- Authority: [M4 W01/W02/W07](../../contexts/implementation/milestones/M4-evidence-publishing.md), [D-03](../../contexts/implementation/decisions.md#d-03-sensitive-document-policy), [H-M2-06](../../evidence/m2-t06/H-M2-06-contract-v1.md), [H-M2-07-TECH](../../evidence/m2-t07/H-M2-07-TECH-v2.md), and [M4-SQL-01](migration-proposal.md#m4-sql-01--private-payment-proof).
- State: proposal for review. The rendered [before/after proof ERD](proposed-proof-erd.png) and its SQL definition require explicit confirmation before migration-dependent work. This document does not approve policy, production upload, deletion, or release.

## Proposed owner split and true path

| Owner | Proposed result | Activation / handoff |
| --- | --- | --- |
| W01 | Implement Neon Object Storage behind the accepted two-operation `DocumentStore`; add a separate deletion port and durable proof metadata/audit/hold linkage from M4-SQL-01. | Preparation for W02. The only production byte owner remains `DocumentStore`. A changed provider path needs a minimal account-backed put/read/private-access/remove check; local Docker and disposable byte adapter prove business behavior. |
| W02 | Owner-only upload while `Menunggu Pembayaran`, then authorized private owner/admin read and manual admin review of the **same** booking. | Activate ordinary `/booking-saya` and `/admin/bookings` paths only when the validated profile permits them. Review never changes official status; the existing admin status command remains separate. |
| W07 | Validate scanner, retention, hold, audit order, privacy and incident controls against the W01/W02 live callers. | Supplies four accountable D-03 decisions and evidence to M5. M5-W03 owns recovery; M5-W05 alone authorizes production proof activation. |

Expected path: authenticated booking owner → server owner/status check → extension, detected signature, size and three-file validation → scanner decision → `DocumentStore.put` → SQL association/audit → authorized private read/review. An opaque key, browser role, fixture endpoint or local file cannot grant access. No public proof URL is proposed. If an object/SQL step fails, the operation must reconcile or remove an orphan without claiming a saved proof.

## Confirmed controls to carry into tickets

JPEG/PNG/PDF, at most 10 MiB each and three files per payment request; generated opaque key; infected/unavailable/timeout scan fails closed into quarantine. The shared H-M2-07 lifecycle keeps operational proof eight calendar months from final review or upload if never reviewed, and a professionally classified statutory record at least ten years from its approved start. Unknown class, missing approval or active hold denies production deletion. Eligible deletion removes bytes and proof-specific metadata/audit but preserves booking status history. Development's five-minute rehearsal is disposable and cannot become a production setting.

## Decisions still required

| D-03 slot | Accountable proposal required from owner | Evidence needed before approval | Gate |
| --- | --- | --- | --- |
| `pdpBasisNoticeContact` | Processing basis, final notice and data-subject request contact. | Owner, approved text/version, date and review evidence. | W07 / production proof. |
| `scannerProviderTerms` | Actual scanner provider, terms, cost and failure behavior. | Owner, provider contract/configuration and infected/timeout/unavailable proof. | W07 / production proof. |
| `holdCriteria` | Who places/releases a business or legal hold, allowed reasons and review cycle. | Owner, decision record and hold/release/audit tests. | W07 / production deletion. |
| `indonesianTenYearRetentionDetermination` | Accountant/legal conclusion for proof bytes and proof audit records, with start event. | Named professional owner, conclusion, date and cited basis. | W07 / production deletion. |
| `neonRpoRtoBackupRestoreOwner` | Database/object RPO, RTO, terms and restore owner. | Account-backed restore evidence. | M5-W03, then M5-W05. |

The proposal makes no choice for these slots. Record approved values, owner, date and evidence in the policy ledger; validate them against trusted deployment identity. Unknown combinations fail closed. The application must not parse policy documents or switch domain behavior on environment names.

## Required review evidence

Disposable Docker PostgreSQL and local `DocumentStore`: empty booking, ineligible status, cross-customer/admin denial, invalid bytes, fourth file, scanner outcomes, review/status separation, audit order, hold, expiry, interrupted deletion retry and booking-history preservation. Current-revision ordinary customer/admin desktop/mobile and keyboard evidence must follow one proof ID from upload to review. The changed Neon adapter receives one scoped provider-path check; existing M2 Vercel/Neon baseline is reused. No per-ticket redeploy is proposed.
