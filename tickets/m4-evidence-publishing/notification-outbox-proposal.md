# M4 shared domain-event outbox and in-app notifications — proposal

- Source code repository: `https://github.com/adityaa11/bride-assistant.git` at `41f59e58c7bd4cb2a2f03259f6a172cc5f593ec5`.
- Planning input: user request of 30 November 2026 to preserve domain-specific audit trails and add a generic consumer that provides outbox events. This is **new proposed scope**, not yet an accepted Project/Stack/Implementation Context decision or executable ticket.
- Current code evidence: `CustomerFrame` in `shared/customer-home.tsx` has a bell/popover with fixed “Belum ada kabar terbaru” copy and no read API. `AdminWorkspaceFrame` in `shared/admin-workspace-frame.tsx` has no notification control. No notification/outbox SQL table or worker exists. [Stack Context](../../contexts/stack.md) explicitly deferred notifications because no product requirement had established them.
- Related plans: M3's append-only `booking_status_history`; [M4 proof audit, exception and content proposals](migration-proposal.md); [M5 W01/W02](../../contexts/implementation/milestones/M5-release.md) validate assembled routes and W04 owns operational signals. Operational observability and compliance audit are not a user inbox.
- Status: **proposal only**. [Rendered before/after ERD](proposed-notification-erd.png) and definition below require explicit confirmation before any SQL migration or migration-dependent implementation. Existing M4-SQL-01/02/03 proposals are unchanged.

## Proposed architecture

Domain writers retain their own authoritative event/history record. In the **same PostgreSQL transaction** as each durable domain outcome, they call one shared typed `appendOutboxEvent(client, { sourceKind, sourceId, eventType, aggregateType, aggregateId, actorId, recipientIds, occurredAt })` contract. It writes a minimal outbox event and the intended recipients. A generic worker consumes only the outbox, materializes recipient-specific in-app notifications idempotently, and marks dispatch progress. The notification UI reads only its authenticated user's inbox. An outbox event is a delivery signal and correlation pointer; it never replaces a domain audit row or becomes proof of an official booking decision.

A post-commit sweep of unrelated audit tables is **not** the primary path: it could miss a change between commits or deliver a notice for a rolled-back operation. Every participating producer must prove domain write + outbox write commit or roll back together. For object storage operations, the event is enqueued only when the authoritative SQL association or review transaction succeeds; failed byte/SQL reconciliation must not produce a successful notice.

## M4-SQL-04 — proposed durable outbox/inbox schema

**Definition.** Add three `public` tables:

- `domain_event_outbox(id uuid PK, source_kind text NOT NULL, source_id uuid NOT NULL, event_type text NOT NULL, aggregate_kind text NOT NULL, aggregate_id uuid NOT NULL, actor_id text NULL FK → auth.user.id RESTRICT, occurred_at timestamptz NOT NULL, created_at timestamptz NOT NULL, processed_at timestamptz NULL, attempts integer NOT NULL DEFAULT 0 CHECK (attempts >= 0), next_attempt_at timestamptz NOT NULL, last_error_code text NULL, UNIQUE(source_kind, source_id, event_type))`. Source/aggregate identifiers hold no name, message body, file key, signed URL or secret. `source_kind + source_id` is a typed pointer to a domain-owned history/event row; a polymorphic SQL FK is deliberately absent. The shared writer validates the source type and writes in the source transaction. Delivery bookkeeping may update; source identity/type/time may not.
- `domain_event_recipient(event_id uuid NOT NULL FK → domain_event_outbox.id RESTRICT, recipient_user_id text NOT NULL FK → auth.user.id RESTRICT, PRIMARY KEY(event_id, recipient_user_id))`. The domain writer snapshots recipients at the successful transaction. Zero recipients is allowed for a domain event with no approved notification rule or an empty initial admin roster; the event is still outboxed.
- `user_notification(id uuid PK, event_id uuid NOT NULL, recipient_user_id text NOT NULL, created_at timestamptz NOT NULL, read_at timestamptz NULL, UNIQUE(event_id, recipient_user_id), FOREIGN KEY(event_id, recipient_user_id) → domain_event_recipient(event_id, recipient_user_id) RESTRICT)`. One recipient gets at most one inbox item per event. Read state belongs to that recipient and cannot mark another user's item read.

**Purpose.** Reliably bridge several domain-specific event sources to customer/admin in-app notification views, with retries and deduplication but without duplicating their audit facts.

**Responsibilities and boundaries.** Domain tables own facts and audit/retention. The outbox owns transactional delivery intent, a stable source pointer, recipient snapshot and retry state. The inbox owns per-user unread/read state. UI copy and deep links derive from an allowlisted `event_type` after a fresh owner/admin authorization check; raw audit detail and private proof metadata are not copied into the inbox. No email, push, SMS or WhatsApp dispatch is authorized. Outbox/inbox retention and admin recipient policy need explicit product/privacy decisions before ticket freeze. Do not treat outbox rows as permanent compliance audit evidence.

**Relationships/cardinalities.** One `auth.user` may act on zero to many events and receive zero to many recipient rows. One outbox event has zero to many recipient rows. Each recipient row produces zero or one inbox item until dispatch, then exactly one; `user_notification` has a composite FK to that recipient row. Existing `booking_status_history`, `payment_proof_audit_event`, exception and content authorization records remain domain-owned and structurally unchanged by M4-SQL-04.

## Source coverage and proposed notification rules

| Domain-specific source | Transactional producer / recipient proposal | Current gap |
| --- | --- | --- |
| `booking_status_history` — initial submission | Existing M3 booking transaction appends outbox event; snapshot active admin IDs. | M3 route must be extended without changing booking authority or duplicating history. |
| `booking_status_history` — official admin transition | Same admin decision transaction appends event for booking owner; avoid a duplicate message to acting admin. | Requires integration with the approved M3 status command. |
| `payment_proof_audit_event` — accepted upload | M4 proof association transaction appends event for active admins, only after bytes and SQL record are reconciled. | M4-SQL-01 and D-03 gates remain. Review alone must never be described as payment approval. |
| `booking_exception_request` plus status history | Request transaction notifies active admins; decision transaction notifies booking owner, keyed by stable request/history ID. | M4-SQL-02 and rejection behavior remain pending. |
| `content_publication_authorization` | Shared writer may outbox approved/withdrawn publication events with **zero inbox recipients** until a business notification rule exists. | Publishing is not automatically a customer notification; permission decision remains pending. |
| Admin availability closure/open, catalogue edits and content edit/delete | No complete append-only domain event source is currently planned for each action. | A generic outbox cannot claim to consume events that do not exist. Add a separate domain audit owner and revised ERD only if these actions must enter the feed. |

The candidate notification text is deliberately minimal: “booking submitted”, “official status changed”, “payment proof received for review”, “exception request received” and “exception decision recorded”, each linking to an authorized booking detail. Exact wording, recipient selection and whether proof review itself merits a customer notice are **proposed product decisions**, not established facts.

## Consumer, UI and operational proof

Worker: fetch pending events with row locking, insert `user_notification` using the composite unique key, mark processed in the same transaction, retry failures with bounded backoff. A crash before completion may retry but cannot duplicate a recipient item. A zero-recipient event completes without a user notice. No broad polling of private audit tables or generic JSON payload interpreter.

Customer: replace the fixed empty bell on live `/beranda`, `/booking` and `/booking-saya` with owner-only zero/unread/read/error states and links to own booking details. Admin: add a corresponding control to the existing frame, with admin-only inbox and current role check. No fake unread badge or browser-local authoritative read state. The Soft Rose Atelier customer frame and distinct admin frame retain their own information hierarchy; the shared contract is data/behavior, not one generic visual component. Current desktop/mobile and keyboard observations must cover empty, unread, read, error, retry and cross-user denial.

Local Docker tests: domain mutation/outbox atomicity and rollback; missing/duplicate source; concurrent worker retry; zero admins; role change after recipient snapshot; idempotent materialization; per-user read denial; no sensitive payload; proof byte failure; same-record customer/admin UI. M5-W01/W02 validates the assembled route; M5-W04 observes worker lag/failures and runbook response. Provider checks follow the local-first policy and do not automatically require a deployment probe.

## Decisions required before this becomes M4 work

1. Confirm that both authenticated customer and admin need **in-app** notification inboxes, and name which events are user-visible. External channels are a separate decision.
2. Confirm the recipient rule for admin notices: proposed snapshot of active admins at event commit, and whether the actor receives their own notice.
3. Define outbox and inbox retention, removal, and behavior when a recipient loses admin access. Current-role authorization must still block reads.
4. Decide whether closure, catalogue and content CRUD need their own durable domain audit rows; they cannot be claimed as covered until those sources and any SQL changes receive their own proposals.
5. Confirm M4-SQL-04's rendered ERD, definition, purpose and responsibilities separately under `AGENTS.md`. If a domain audit schema changes as a result, show a revised before/after ERD and seek fresh confirmation.

The accepted Implementation Context must be refreshed to allocate this new capability before executable M4 tickets are frozen. A plausible split is shared outbox/worker producer integration, customer inbox, and admin inbox, with one owner for each and M5 validation; this document does not silently create those tickets.
