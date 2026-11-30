# M4 booking exception workflow proposal

- Source code: `https://github.com/adityaa11/bride-assistant.git` at `41f59e58c7bd4cb2a2f03259f6a172cc5f593ec5`.
- Authority: [Project D4/D7](../../contexts/project.md#rejection-cancellation-and-rescheduling), [M4 W03/W04](../../contexts/implementation/milestones/M4-evidence-publishing.md), M3-T07 approved date transaction, and [M4-SQL-02 with rendered ERD](migration-proposal.md#m4-sql-02--cancellation-and-reschedule-requests).
- State: proposal for review; M4-SQL-02 and its rendered [before/after ERD](proposed-exception-erd.png) require explicit confirmation before SQL-dependent work.

## Ownership and order

W03 owns the shared `booking_exception_request` persistence contract and the cancellation path. W04 consumes that contract for rescheduling, so W04 is sequential after W03's committed schema handoff, while its domain transaction and UI remain a distinct review outcome. Both reuse M3-T07's date lock and reservation invariant; neither creates a second availability system.

## Proposed request and decision behavior

| Action | Entry condition | Persisted result and date effect |
| --- | --- | --- |
| Request cancellation | Authenticated booking owner; current status `Booking Berhasil`; nonblank `Alasan`; no pending exception. | Insert immutable request, set `Menunggu Pembatalan Booking`, append history. Existing reservation and date remain. |
| Approve cancellation | Admin sees the same pending request, expected status and ID. | In one transaction mark request approved, set `Dibatalkan`, append history and release this booking's reservation. An independent admin closure remains in place. |
| Request reschedule | Owner at `Booking Berhasil`; new wedding date, location and reason; no pending exception. | Insert immutable request, set `Menunggu Reschedule Booking`, append history. Old date stays reserved; new date is only a proposal, not a hold. |
| Approve reschedule | Admin sees the same pending request and current booking; destination date remains available under date lock. | Lock old and new dates in stable order, move the unique reservation, update booking date/location, append status/history and approve request atomically. Booking returns to `Booking Berhasil`. Conflict rolls everything back. |
| Reject either request — **proposed choice** | Admin sees a pending request. | Mark request rejected, restore `Booking Berhasil`, append status history and retain old date/location/reservation. The accepted context did not specify rejection behavior; this row needs an explicit product decision. |

Repeated or stale requests/decisions return typed conflict or the original result under an explicit idempotency key; they never duplicate history, free a date early or change another customer's record. The request ID and booking UUID are the cross-surface correlation. The original submitted booking snapshot and price remain immutable. Initial-request rejection while `Menunggu Konfirmasi` is U2 and outside W03/W04.

## Actual route and review obligations

Customer `/booking-saya` request → authorized server transaction → admin `/admin/bookings` decision → same customer record and `/booking` date-only projection. Retire ordinary fixture exception actions on activation. Preserve summary-copy/new-booking actions, M3 admin status commands and closure behavior. Verify zero records, ineligible record, invalid form, other-customer/non-admin denial, stale request, pending, approval, rejection, database failure and retry. Docker tests must cover concurrent target-date booking/closure, old-date retention while pending, conflict rollback and successful old-date release. Current desktop/mobile and keyboard observations must prove each route and the same ID. M5-W01/W02 receive the reviewed route evidence.

## Decision to record

Confirm or amend the rejection row and M4-SQL-02 before freezing W03/W04. Ticket approval or silence does not confirm the SQL proposal. If rejection semantics alter request fields or history, revise and re-render the ERD before asking again.
