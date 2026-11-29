# M5 customer UI readiness — bounded ticket set

- Set ID: `BAP-M5-UI-SET-01`; state: `superseded` by [M3.1 set](../m3.1-customer-ui-realignment/README.md); planning revision: `1.0`; selected work package: M5-W02, customer home and booking slice only.
- Code repository / planning source commit: `https://github.com/adityaa11/bride-assistant.git` / `856fa46b423d94f6d9fe57150c288871c256191c`.
- Authority: [Project](../../contexts/project.md), [Stack](../../contexts/stack.md), [Implementation Context](../../contexts/implementation.md), [M5-W02](../../contexts/implementation/milestones/M5-release.md), approved [M3 exit](../../contexts/implementation/milestones/M3-booking-core.md#m3-exit--29-november-2026), and the code repository's `docs/frontend/M1_REMAINING_UI_REFERENCE_CONTRACT.md` T09/T10 with `project's goal/UI Reference/home.html` and `booking.html`. The user's current browser annotations authorize the specific live-data, workflow-order, selected-package, and long-content corrections where the static reference differs.
- Pre-write artifact status: index clean, no tracked modifications; pre-existing untracked `checkpoints/.gitkeep`, `evidence/.gitkeep`, `feedback/.gitkeep`, `tickets/.gitkeep` are excluded from this set. Reserved new paths: this README and `M5-UI-T01-customer-home-booking.md`; no collision.
- M3-T01–T07 remain approved. This set does not reopen their database, authority, lifecycle, availability, or booking decisions. M5 release activation remains separately gated.

## Registry and order

| Ticket | Outcome | State | Dependencies | Order |
| --- | --- | --- | --- | --- |
| [M5-UI-T01](M5-UI-T01-customer-home-booking.md) | Live customer home and booking UI aligned to the accepted references and the user's annotated corrections | superseded | M1 T09/T10 reference contract; M3-T03/T05/T07 CK PASS | sole ticket, GO checkpoint submitted at code commit `2a895a4d384e3f736d451bc61d19f47a219e51fd`; historical only; CK target is M3.1-T01 |

One ticket owns the cohesive customer UI repair because the changed home and booking surfaces share the same frame, source-derived visual language, live package projection, and browser review boundary. Separate route tickets would duplicate the same shell and data-boundary proof. It adds desktop/mobile, long-content, empty-state and interaction evidence beyond the approved M3 functional checkpoints.

## Entrypoint, endpoint and handoff

`/beranda` and `/booking?packageId=<uuid>` server compositions → existing owner-scoped booking and published-package reads → `CustomerHome` and `CustomerPackageSelection` / `PreparedBookingForm` / `LiveAvailabilityCalendar` → user-visible source-aligned home and booking workflow. The handoff to later M5-W02 release validation is the reviewed customer UI and its current-revision evidence, not an M5 go/no-go decision.

## Reuse and readiness

- `RD-M5-UI-01` reuse-existing: `CustomerFrame` retains customer navigation/shell ownership for both routes; it accepts active route and optional fixture scenario, and produces customer chrome. No new shell or auth decision.
- `RD-M5-UI-02` reuse-existing: M3 public package projection, owner-scoped booking read, and date-only availability API remain server authority; client displays typed facts and posts a package UUID plus user form facts. No fixture fallback on live routes.
- `RD-M5-UI-03` keep-local: home hero/summary and booking calendar/form serve different information and interaction purposes; their styles remain route-specific while the existing customer shell is shared.
- Frontend readiness: established Soft Rose Atelier, State 2 / Mode A. Review ordered landmarks, source typography/color/geometry, 826px and 390px reflow, keyboard/disabled/error/selected states and maximum accepted text lengths.
- Security readiness: `applicable` for browser output and existing owner/publication boundary. `SEC-M5-UI-01` preserve-seam: no auth, API, booking transaction, provider or SQL change; review binding `SRB-M5-UI-01` checks live routes do not use fixture/private data or a client price as authority. OWASP ASVS 5.0.0 browser/output and access-control topics, OWASP Top 10:2025, NIST CSF 2.0 Protect and SP 800-53 AC/SI are scoped lenses, not new policy.
- SQL classification: not applicable. The ticket consumes previously approved M3 typed application interfaces; it creates, changes, removes and runs no migration and makes no schema decision. Local browser evidence uses the existing local Docker app without invoking migration tooling. Any SQL-dependent change requires a separate proposal and the AGENTS.md rendered-ERD confirmation gate.

## Next action

This original classification is superseded by explicit user instruction. The same code revision is owned by M3.1-T01 and its checkpoint; no CK should review M5-UI-T01. M5-W02 remains a later release-validation consumer.
