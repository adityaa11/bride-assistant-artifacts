# M4 help handoff and customer-directory proposal

- Source code: `https://github.com/adityaa11/bride-assistant.git` at `41f59e58c7bd4cb2a2f03259f6a172cc5f593ec5`.
- Authority: [M4 W08/W09](../../contexts/implementation/milestones/M4-evidence-publishing.md), [D-04](../../contexts/implementation/decisions.md#d-04-official-whatsapp-handoff), [route inventory](../../contexts/implementation/m4-route-control-inventory.md), M2 identity and M3 booking handoffs.
- State: proposal for review. These slices have **unchanged SQL schema**: they use existing `auth.user(id PK)` and `booking(id PK, customer_id FK → auth.user.id)`; no new table or migration is proposed. The [rendered unchanged-schema ERD](unchanged-directory-erd.png) names the existing PK/FK/cardinality chain; no M4 migration is defined for this read-only slice. Its purpose is to reuse authoritative identity and booking rows, whose responsibilities remain identity ownership, booking ownership and append-only status history. This statement does not authorize later customer edit/delete schema changes.

![Current identity and booking schema, unchanged for W09](unchanged-directory-erd.png)

## W08 — official help

| Slice | Proposed user outcome | Gate |
| --- | --- | --- |
| W08a | `/bantuan` and the prepared post-submit aid truthfully say official WhatsApp contact is unavailable when no approved configuration exists. A visible button must not promise that it opened WhatsApp if it only changes local text. Booking remains saved and readable. | Can be bounded without D-04. |
| W08b | With approved E.164 official number and handling procedure, the visible action opens the configured `wa.me` destination with safe prefilled text after the durable booking exists. | D-04 decision first. No number is inferred from fixture, blank env or developer preference. |

D-04 must record the number, accountable owner, hours/handling procedure, what the admin does with an inbound message, configuration/rotation owner and evidence that the link reaches the official destination. WhatsApp is a communication aid, never booking/payment authority. W08a and W08b are distinct because the former repairs a false promise now, while the latter crosses a new external communication decision. Verify configured and unconfigured states, denied/unavailable browser capability, keyboard/focus, mobile and post-submit booking survival. No Vercel check is needed until the configured provider/deployment path is activated.

## W09 — admin customer records

**Proposed smallest executable scope:** first replace `/admin/customers` fixture people with an admin-only, read-only directory sourced from `auth.user.id` and the established booking ownership relation. Show real customer ID, supported display/contact fields and live `/admin/bookings` history links. Two customers with the same name remain distinct. Empty/search/error/role-denial states are explicit. Fixture identities and fixture detail URLs become unreachable from the ordinary route after activation. The existing `Add via Booking` control must navigate to a real authorized flow or be honestly unavailable.

This read-only slice needs **explicit scope confirmation** because the M4 milestone says it may be bounded separately only after its exact authorized boundary is confirmed. It does not silently satisfy the Project Context's full customer CRUD outcome. Before any edit/delete ticket, decide who may change identity fields, whether changes propagate to immutable booking snapshots, what happens to booking ownership/history on deletion, and what privacy/retention policy permits removal. A later schema change would need its own rendered ERD and confirmation.

Use disposable Docker identities/bookings and actual admin/other-role routes to prove no fixture seed, same-name separation, owner privacy, live history links and zero/error states. Capture current desktop/mobile and keyboard evidence. W09 hands its reviewed route to M5-W01/W02.
