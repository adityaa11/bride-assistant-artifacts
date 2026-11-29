# M5-UI-T01 — source-aligned live customer home and booking UI

- State: `superseded` by [M3.1-T01](../m3.1-customer-ui-realignment/M3.1-T01-live-customer-ui.md) on explicit user correction; historical GO checkpoint retained, not eligible for CK; GO checkpoint: [2a895a4](../../checkpoints/M5-UI-T01-customer-home-booking-2a895a4.md); batch: `BAP-M5-UI-SET-01`; milestone/work-package trace: M5-W02, customer home/booking repair slice.
- Code repository / planning source commit: `https://github.com/adityaa11/bride-assistant.git` / `856fa46b423d94f6d9fe57150c288871c256191c`.
- Authority: [set index](README.md), [M5-W02](../../contexts/implementation/milestones/M5-release.md), M1 T09/T10 reference contract and mapped `home.html`/`booking.html`, approved M3-T03/T05/T07 interfaces, and the user's live browser annotations in the current task.
- Dependencies: M1 customer reference baseline and M3-T03/T05/T07 CK PASS. Successor: M5-W02 critical-flow accessibility/responsive acceptance; no M5 release activation.
- Activation: `active-in-this-ticket` on existing `/beranda` and `/booking` routes. Legacy path: no production fixture fallback; named M1 review routes remain fixture-only. SQL classification: `not-applicable` (no SQL/migration operation or schema change).

## Outcome and exact scope

The authenticated customer home shows the source-derived hero and artwork, own booking summary and only published live packages. The booking route uses the source-derived hero, calendar and form composition with the user's accepted date-first step order, selected `PAKET PILIHAN` label/title, no internal ID explanation, aligned date/time fields, and long-content-safe package details. Scope is these customer UI compositions, scoped CSS, and direct browser/boundary tests. No new booking policy, backend command, SQL, auth, provider, public-site, admin or M4 behavior.

## Entrypoint, endpoint and handoff

Entrypoints: `/beranda` supplies `liveBookings: LiveHomeBooking[]`, `livePackages: PublicPackageDetail[]` and typed error flags from existing server reads; `/booking` validates optional `packageId` as UUID, supplies published `PublicPackageDetail[]`, and uses existing availability and prepared-booking interfaces. Inputs are server-returned display facts except customer-entered form fields; the client never decides price, promotion, owner or date authority. Missing package/booking data shows explicit empty/error UI.

Endpoint: rendered customer home and date-first booking workflow, selected date and package summary, form submission through the existing `POST /api/customer/bookings`, and existing result/Booking Saya navigation. The server retains submission validation, idempotency and state ownership. `H-M5-UI-01` hands current-revision source/live comparisons, responsive/long-content observations, and the exact code commit to later M5-W02 validation.

Expected use paths: `EUP-M5-UI-01` authenticated `/beranda` → existing owner booking and published package reads → `CustomerHome` → own counts/nearest-date, booking preview and published package cards; `EUP-M5-UI-02` authenticated `/booking?packageId=` → server selected published package → `CustomerPackageSelection` → `PreparedBookingForm` and `LiveAvailabilityCalendar` → date/package/form state and existing booking POST. GO must report both actual route-to-effect paths.

## True path, empty state and invariants

The live routes use the M3 server projections; named `/beranda/[state]` and `/booking/[state]` remain non-authoritative M1 review fixtures. Retire hard-coded home counts, dates and package cards from the live route. Zero own bookings shows `0`, `0`, `Belum ada` and an empty booking panel; zero published packages shows no selectable package. Read failures show error rather than fabricated data. The booking form sends package UUID and entered facts only, never displayed price or promotion. Date availability remains server-derived. Preserve customer authentication, ownership, safe React text rendering, and the existing CSP.

## Reuse and security readiness

Use set `RD-M5-UI-01/02/03`. `SEC-M5-UI-01` is a preserve-seam boundary, not a new security control: existing owner/publication/submit checks remain server-owned and no client-side fixture or price authority is introduced. `SRB-M5-UI-01` requires a route/boundary inspection covering those facts. No planning-review-required finding. SQL schema and migration tooling are outside this UI ticket; any new need stops for the AGENTS.md ERD proposal/confirmation.

## Acceptance criteria and Review Contract

| AC / Row | Authority and PASS condition | Required proof | Forbidden substitute / direct regression |
| --- | --- | --- | --- |
| `AC-01` / `RC-01` | T09/home reference and user annotations: home hero/art hierarchy matches source at current 826px view and mobile; own booking counts/nearest date and package cards reflect live records, including zero/one-package case. | Current-revision desktop/mobile route captures, source comparison, own-booking/zero observation, and route/boundary test. | Static fixture screenshot or hard-coded summary; customer shell and package visibility regression. |
| `AC-02` / `RC-02` | T10/booking reference and user annotations: hero, calendar-first form, date-first steps, selected package label/title, no implementation-detail sentence, aligned date/time controls, summary and submit states render correctly. | Current-revision 826px/mobile captures, source comparison, selected-date interaction and field alignment observation. | Build-only visual claim; availability/booking interaction regression. |
| `AC-03` / `RC-03` | User long-content annotation and accepted admin field limits: 120-character names/titles/items, 600-character description, maximum price and multiple items remain readable without horizontal overflow; all items remain accessible via the expandable list. | Browser layout stress at 826px/390px using actual CSS and maximum-length representative data, inspect screenshots and overflow; inspect expansion behavior. | Short-record screenshot alone or silent truncation; form/mobile containment regression. |
| `AC-04` / `RC-04` | M3-T03/T05/T07 and `SEC-M5-UI-01`: live pages use published packages, own bookings, server availability and server booking submission; named review scenarios stay separate. | Inspect actual route/component chain, updated boundary assertions, focused build/lint/typecheck/test results. | Client price/promotion authority or scenario fallback; M3 server boundary regression. |

## UI and validation plan

Frontend-awareness State 2 / Mode A: source-derived Soft Rose Atelier; compare rendered source and implementation for hierarchy, wrapping, calendar/form geometry and responsive reflow. The user's explicit date-first step order and selected-package presentation supersede only those two source details. Use HTML/CSS/DOM guidance for labels, native controls, disclosure and wrapping; no unsafe HTML sink or new browser API. Capture the changed current surface anew; older M1 images are comparison baselines only.

Run local `npm run lint`, `npm run typecheck`, `npm test`, `npm run build`, `git diff --check`, and focused browser observations on the local Docker app. Reuse approved M3 backend integration evidence; do not rerun migrations or remote Vercel/Neon probes because neither provider path nor SQL changes. GO checkpoint must record exact commands/results, evidence paths, actual use paths, row closure and code commit. CK reviews independently; GO does not issue PASS.
