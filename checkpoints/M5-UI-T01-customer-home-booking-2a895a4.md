# M5-UI-T01 GO checkpoint — live customer home and booking UI

- Ticket: [M5-UI-T01](../tickets/m5-customer-ui-readiness/M5-UI-T01-customer-home-booking.md), batch `BAP-M5-UI-SET-01`; state `awaiting_review`.
- Code repository: `https://github.com/adityaa11/bride-assistant.git`; exact code commit: `2a895a4d384e3f736d451bc61d19f47a219e51fd`.
- Planning ticket artifact commit: `3e36427` in the validated `bride-assistant-artifacts` repository. The ticket was frozen before the code commit; the work already in the checkout was reconciled to that bounded contract and reviewed at the committed revision.
- Predecessors: M1 T09/T10 source/reference UI and M3-T03/T05/T07 CK PASS. Result: submitted for independent CK review, not self-approved.

## Implemented scope

`/beranda` now renders the source-derived home hero and botanical art with owner-scoped booking counts, nearest date, booking preview and only published live package cards. `/booking` now renders the source-derived hero, calendar-first details form and result flow. The user's annotated deviations are recorded: date-first step labels, visible `PAKET PILIHAN` and selected name, removal of internal ID prose, aligned date/time controls, and a package detail panel that wraps maximum-length content and expands long item lists. The existing server package, availability and booking APIs remain authoritative. Named fixture review routes remain separate.

## Review Contract Closure

| Row | Ticket authority / required proof | Evidence and exact validation | Status |
| --- | --- | --- | --- |
| `RC-01` | Home source hierarchy and live own-booking/published-package empty and one-package states at 826px/390px | [Source 826](../evidence/m5-ui-t01/reference-home-826.png), [source 390](../evidence/m5-ui-t01/reference-home-390.png), [live 826](../evidence/m5-ui-t01/home-826.png), [live 390](../evidence/m5-ui-t01/home-390.png), [route observations](../evidence/m5-ui-t01/observations.json): `0`, `0`, `Belum ada`, one package and no overflow; `npm test` 15/15 including live/fixture boundary. | `PROVEN` |
| `RC-02` | Source booking regions, user-approved date-first steps and selected-package panel; selected-date form/summary behavior and date/time alignment | [Source 826](../evidence/m5-ui-t01/reference-booking-826.png), [source 390](../evidence/m5-ui-t01/reference-booking-390.png), [live 826](../evidence/m5-ui-t01/booking-826.png), [live 390](../evidence/m5-ui-t01/booking-390.png), [observations](../evidence/m5-ui-t01/observations.json) and [validation notes](../evidence/m5-ui-t01/validation.md). Browser selected `2026-12-15`, summary updated and submit enabled. No booking was submitted. | `PROVEN` |
| `RC-03` | Maximum accepted text and item-list readability at 826px/390px, without clipping | [826px expanded stress](../evidence/m5-ui-t01/booking-detail-max-826.png), [390px expanded stress](../evidence/m5-ui-t01/booking-detail-max-390.png), [method and measurements](../evidence/m5-ui-t01/validation.md). Synthetic values: 120/600/120 characters, six items, maximum price; browser scroll width equaled viewport at both widths. | `PROVEN` |
| `RC-04` | Preserve M3 server authority and review-route isolation | `app/(customer)/beranda/page.tsx`, `app/(customer)/booking/page.tsx`, `shared/customer-package-selection.tsx`, `shared/prepared-booking-form.tsx`, `tests/workspace-boundaries.test.mjs`. `npm run lint`, `npm run typecheck`, `npm test` (15/15), `npm run build`, and cached diff check PASS. Live route captures contain current published data, not fixture counts/cards. | `PROVEN` |

Internal readiness: `READY_FOR_CK`.

## Actual Use Path

- `EUP-M5-UI-01`: authenticated `/beranda` → `loadPublicPackages` and `listCustomerBookings` in the server route → typed live props → `CustomerHome` → own counts, empty/preview state and published package cards. Current route browser observation used a fresh zero-booking customer and one live published package.
- `EUP-M5-UI-02`: authenticated `/booking?packageId=<uuid>` → UUID validation and `loadPublicPackages` → `CustomerPackageSelection` → `PreparedBookingForm` / `LiveAvailabilityCalendar` → server date-only availability and local selected date/package display → existing `POST /api/customer/bookings` on submission. Browser exercised selection and enabled-submit state without posting. Server-owned price, promotion, owner and booking transaction paths were not changed.
- Retired live UI paths: hard-coded home counts/dates/three-package cards, old booking package-card/handoff composition and the old date-after-package step order. Named M1 scenario routes remain fixture-only, not a production fallback.

## Empty state, migration inventory and limits

A new disposable customer with no bookings rendered `0`, `0`, `Belum ada` and the booking empty panel. The local published catalogue had one package and the live home/booking routes showed one. No schema, SQL migration, production data or provider path changed. No migration command or Vercel/Neon probe ran; existing approved M3 backend evidence remains the dependency baseline. The temporary browser account was deleted after capture; cleanup detail is in [validation](../evidence/m5-ui-t01/validation.md). The edited historical M3 browser specs were not executed because their harness starts a migrated disposable DB; this ticket instead executed the current live route browser check and all static/unit gates. CK should judge the ticket rows against these exact observations and may report a gap if a required proof is insufficient.

![Current booking page at 826px](../evidence/m5-ui-t01/booking-826.png)
