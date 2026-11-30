# M4 decisions required before ticket execution or activation

- Source code: `https://github.com/adityaa11/bride-assistant.git` at `41f59e58c7bd4cb2a2f03259f6a172cc5f593ec5`.
- Authority: [Project](../../contexts/project.md), [M4 milestone](../../contexts/implementation/milestones/M4-evidence-publishing.md), [D-03/D-04](../../contexts/implementation/decisions.md), [ticket assessment](README.md) and the focused proposals in this directory.
- State: **pending review**. This ledger records proposals and decision requests, not approval. A decision becomes effective only when an accountable response identifies the exact proposal revision and is recorded in the affected ticket/checkpoint. A material change to SQL requires a revised rendered ERD and fresh confirmation.

| ID | Needed decision / proposal | Accountable owner and evidence | Blocks |
| --- | --- | --- | --- |
| M4-DEC-SQL-01 | Confirm or amend [private proof M4-SQL-01](migration-proposal.md#m4-sql-01--private-payment-proof), including one batch per booking and the [rendered ERD](proposed-proof-erd.png). | User's explicit schema confirmation; record exact proposal revision. | SQL migration and migration-dependent W01/W02 work. |
| M4-DEC-SQL-02 | Confirm or amend [exception M4-SQL-02](migration-proposal.md#m4-sql-02--cancellation-and-reschedule-requests) and [rendered ERD](proposed-exception-erd.png). | User's explicit schema confirmation; record exact proposal revision. | SQL migration and migration-dependent W03/W04 work. |
| M4-DEC-EXC-01 | Confirm or amend the proposed admin rejection outcome: restore `Booking Berhasil`, retain old reservation/date/location, close request and append history. | Product decision owner; accepted status/history semantics. | W03/W04 ticket freeze. |
| M4-DEC-SQL-03 | Confirm or amend [content M4-SQL-03](migration-proposal.md#m4-sql-03--durable-governed-content) and [rendered ERD](proposed-content-erd.png). | User's explicit schema confirmation; record exact proposal revision. | SQL migration and migration-dependent W05/W06 work. |
| M4-DEC-PERM-01 | Define per-item publication basis, evidence, approver, edit/replacement validity and withdrawal effect. | Accountable content/privacy owner, dated decision and evidence; see [publication proposal](content-publication-proposal.md). | W05 publication and W06 public media/content activation. |
| M4-DEC-D03-01 | Approve PDP processing basis, notice and data-subject contact. | Accountable owner/date/evidence in D-03 ledger. | Production proof control/release. |
| M4-DEC-D03-02 | Select scanner provider, terms/cost and failure path. | Accountable owner/date/provider evidence. | Production proof control/release. |
| M4-DEC-D03-03 | Approve hold reasons, placement/release authority and review. | Accountable owner/date/evidence. | Production proof deletion/release. |
| M4-DEC-D03-04 | Determine ten-year applicability to proof bytes/audit and start event. | Accountant/legal owner, dated conclusion and cited basis. | Production proof deletion/release. |
| M4-DEC-M5-01 | Agree Neon database/object RPO/RTO, backup terms and restore owner. | M5-W03 account-backed recovery evidence. | M5-W05 production activation. |
| M4-DEC-D04-01 | Approve official WhatsApp E.164 number, handling procedure and configuration owner. | Accountable business owner/date/configuration and link evidence. | W08b live handoff; W08a honest unavailable state can proceed. |
| M4-DEC-CUST-01 | Confirm the proposed read-only W09 customer directory boundary. | Product owner/date; fields, access and live history-link scope. | W09 ticket freeze. |
| M4-DEC-CUST-02 | Define edit/delete ownership, immutable booking-history effect and retention/deletion authority if full CRUD is requested. | Product/privacy owners and explicit bounded decision. | Any later customer edit/delete ticket. |
| M4-DEC-NOTIF-01 | Accept customer and admin in-app notification scope, the event/recipient matrix and the shared transactional writer + generic outbox consumer; refresh accepted Project/Stack/Implementation Context. | Product owner, dated scope and recipient decision; see [notification proposal](notification-outbox-proposal.md). | Any notification ticket freeze. |
| M4-DEC-SQL-04 | Confirm or amend [M4-SQL-04 outbox/inbox schema](notification-outbox-proposal.md#m4-sql-04--proposed-durable-outboxinbox-schema) and its [rendered ERD](proposed-notification-erd.png). | User's explicit schema confirmation after diagram/explanation review; record exact revision. | SQL migration and dependent implementation. |
| M4-DEC-NOTIF-02 | Decide admin recipient snapshot, actor self-notice, event types, retention, role-loss access and whether missing closure/catalogue/content CRUD audit sources must be added. | Product/privacy owner and domain owners; revised ERDs for any new SQL. | Complete event coverage and activation claims. |

The SQL confirmation is **separate** from ticket approval, prior migration approvals and policy decisions. The four D-03 values do not authorize M5 release by themselves. Missing decisions fail only their dependent path; they do not silently authorize fixtures, inferred contact numbers, public proof access or customer-record deletion.

## Proposal review order

1. Review the three original rendered ERDs and [exact definitions, purposes and responsibilities](migration-proposal.md), plus the separate [M4-SQL-04 rendered ERD and explanation](notification-outbox-proposal.md). Record confirmations or requested changes **separately**.
2. Decide rejected-exception behavior and publication permission, then freeze only the corresponding bounded W03/W04 and W05/W06 tickets.
3. Record D-03, D-04 and customer-directory decisions with their accountable owners; W08a may be scoped independently.
4. M5-W03 supplies recovery. M5-W05 alone decides production proof/release activation.

No SQL file, provider probe, production upload, deletion, public publication or notification activation is authorized by this ledger.
