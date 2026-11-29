# M3.1 live customer UI realignment — ticket set

- Set ID: `BAP-M3.1-SET-01`; state `approved`; planning revision `1.0`; selected milestone/work package: [M3.1-W01](../../contexts/implementation/milestones/M3.1-customer-ui-realignment.md).
- Code repository / review target: `https://github.com/adityaa11/bride-assistant.git` / `2a895a4d384e3f736d451bc61d19f47a219e51fd`.
- Authority: explicit user instruction to classify the customer UI repair as M3.1; [Project](../../contexts/project.md), [Stack](../../contexts/stack.md), [Implementation Context](../../contexts/implementation.md), [M3.1 milestone](../../contexts/implementation/milestones/M3.1-customer-ui-realignment.md), M1 T09/T10 rendered reference contract, approved M3-T03/T05/T07 interfaces and the user's browser annotations.
- Pre-write inventory: artifact index clean; `checkpoints/.gitkeep`, `evidence/.gitkeep`, `feedback/.gitkeep`, `tickets/.gitkeep` pre-existing untracked and excluded. Reserved new paths: this README and `M3.1-T01-live-customer-ui.md`; no collision. The earlier M5-UI records are superseded in place as history, not review targets.

| Ticket | Bounded outcome | State | Dependencies | Sequence |
| --- | --- | --- | --- | --- |
| [M3.1-T01](M3.1-T01-live-customer-ui.md) | Source-aligned live home and booking UI with authoritative data and long-content-safe form | approved ([CK PASS](../../feedback/M3.1-T01-live-customer-ui-2a895a4-ck.md)) | M1 T09/T10, M3-T03/T05/T07 CK PASS | Sole ticket; GO checkpoint at code `2a895a4`; M5-W02 successor validation |

One ticket owns the repair because both routes share the customer frame, live package projection, source visual language and browser regression boundary. The former M5-UI-T01 ticket had the same implementation and acceptance owner but the wrong milestone; it is superseded, not an independent second obligation. No M3 backend ticket is reopened.

`/beranda` and `/booking?packageId=<uuid>` → approved M3 owner/publication/availability reads → customer home and booking components → source-derived UI with live empty, selected and responsive states → M5-W02 later validation. `EUP-M3.1-01/02` in the ticket freeze those two route-to-effect paths.

Reuse decisions: `RD-M3.1-01` reuse existing `CustomerFrame` for customer chrome; `RD-M3.1-02` reuse M3 published package, own booking, date-only availability and booking POST contracts without client authority; `RD-M3.1-03` keep home and booking UI composition local because their information and interactions differ. Frontend-awareness State 2 / Mode A applies; modern web guidance covers native controls, disclosure and wrapping. `SEC-M3.1-01` preserve-seam: no fixture fallback, client price authority or private booking disclosure on live routes. `SRB-M3.1-01` binds that seam to RC-04. SQL classification is not applicable: no migration or schema changes or migration run; existing M3 ERDs and confirmations remain their own approved work. M5-W02 validates the result later; M5-W05 release authorization is unchanged.
