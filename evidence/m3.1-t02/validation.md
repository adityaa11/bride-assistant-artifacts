# M3.1-T02 current browser and schema evidence

Code commit: `cdb370cb86964725bd871f34f65f24f277e7f2e2` in `https://github.com/adityaa11/bride-assistant.git`.

Run `node scripts/m3.1-t02-browser.mjs` after `npm run build`: PASS, 1 Playwright browser test. The harness creates a uniquely named local Docker PostgreSQL project, applies existing migrations 0001–0006, verifies the fresh schema and renders `actual-erd.svg`/`.png`, starts the production build, creates two disposable customer accounts and bookings, then stops PostgreSQL to inspect the list error. Its `finally` block removes the container and volume. No test seed SQL, migration file, production data, or provider path was changed.

## Source to live map

| M1-T11 visible source region | Live implementation | Decision |
| --- | --- | --- |
| Customer chrome and footer | `CustomerFrame` in `shared/customer-home.tsx` | Reuse accepted M3.1-T01 shared shell. |
| Breadcrumb, eyebrow, heading, description, primary booking action | `CustomerPageIntro` used by `CustomerBookingRecords`; same component also used by `CustomerPackageSelection` | Shared `/booking` geometry, distinct Booking Saya background and text. |
| Overview total/waiting/confirmed tiles and icons | `CustomerBookingRecords` summary from `records` | Zero and multiple owner records; icons converted from the source SVG roles. |
| Search, status filter, result count and no-match state | `CustomerBookingRecords` local query/filter state | Filters only server-provided own records; status options come from present canonical statuses. |
| Selectable list and detail hero | `CustomerBookingRecords` with protected detail GET | Keyboard button selection, loading/retry, and stale response rejection. |
| Status message and timeline | Canonical status message and persisted `booking_status_history` | No client status transition or future milestone is implied. |
| Event, package, customer and notes sections | Selected own booking's durable snapshots | Includes estimated finish, immutable included items/description/base/final price/promotion and absent optional values. |
| Copy/new booking action area | Clipboard result and `/booking` link | Proof, cancellation and reschedule commands remain unavailable pending M4. |
| Empty/loading/error states | Explicit state panels | No default booking or fixture record. |

The source `booking_saya.html` was captured independently at 1280, 1051/1050, 821/820, 641/640 and 390px. The current live route was captured at the same widths. The source's empty state and the live empty state retain the same overview-then-panel order. Live populated captures use durable test records, while the source capture uses its own reference state. The user-directed shared-intro alignment intentionally follows the approved `/booking` geometry, replacing the source's earlier intro spacing. The named M4 action areas are represented by truthful unavailable copy. The accepted shared customer frame replaces the source's separate chrome. No material source-region omission remains in this bounded live presentation.

## Observations

`observations.json` records 11px breadcrumbs, aligned left edges and equal top coordinates across live `/booking` and `/booking-saya` at 1280, 820 and 390px. The `history-*.png` and `booking-*.png` files show the paired current views. At every named width, document scroll width equals viewport width. `history-200-percent.png` captures the 640 CSS-pixel reflow equivalent of a 1280px viewport at 200% scaling (device pixel ratio 2); scroll width equals 640. The stress fixtures include a 120-character package and customer name, 120-character item, 600-character description, 408-character location, 1000-character note, two included items, long UUID, and maximum numeric(14,2) base price. Expanded detail remains readable without horizontal page overflow.

The browser test covers zero and two own records, both present canonical statuses, combined search/filter and zero matches, keyboard selection, rapid A-to-B detail requests with delayed A response, detail network failure and retry, clipboard success with the selected ID, promotion/no-promotion and note/no-note representation, catalogue edit after submission, two-customer/anonymous API denial, `/booking` date selection after intro extraction, and a forced PostgreSQL outage rendered as a route alert. The first durable bookings appear after reload with the same IDs and snapshots. The local browser test and `npm test` source-boundary scan found no fixture fallback or M4 mutation path on the live route.

The actual ERD is the current schema after migrations 0001–0006. `schema.json` records the fresh database constraints: 13 public table PKs and 16 FKs, including booking → auth.user, package, optional promotion; history → booking; reservation → booking; and closure → auth.user. No structural before/after change is proposed for M3.1-T02.
