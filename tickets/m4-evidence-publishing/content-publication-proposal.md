# M4 content and public publication proposal

- Source code: `https://github.com/adityaa11/bride-assistant.git` at `41f59e58c7bd4cb2a2f03259f6a172cc5f593ec5`.
- Authority: [Project publication boundary](../../contexts/project.md#domain-rules-and-invariants), [M4 W05/W06](../../contexts/implementation/milestones/M4-evidence-publishing.md), [route inventory](../../contexts/implementation/m4-route-control-inventory.md), M2 `DocumentStore` handoff, and [M4-SQL-03](migration-proposal.md#m4-sql-03--durable-governed-content).
- State: proposal for review. The rendered [before/after content ERD](proposed-content-erd.png) and exact SQL proposal require explicit confirmation before migration-dependent work.

## Proposed boundary

W05 owns authenticated admin CRUD for portfolio, testimonial and event records, draft/published state, one current `DocumentStore` image association and per-item publication authorization. W06 consumes only authorized published records and media for public portfolio, testimonials and dated event filtering. W05 replaces ordinary `/admin/content` and `/admin/events` fixture commands/media; W06 replaces permanently empty public collections and inert All/Upcoming/Past controls. Named fixture review routes remain test references only. `/admin/promotions` and existing `promotion` tables are M3's live boundary; no M4 promotion migration is proposed.

Admin create/edit/delete uses server role checks and durable IDs, not fixture IDs. Uploaded image validation preserves the accepted JPEG/PNG/WebP, 5 MiB, signature, alt-text and one-byte-store boundary. Replacement must leave at most one readable current association and retry orphan cleanup. A storage key alone does not authorize public read. Public projection distinguishes zero authorized published records from storage/read failure.

## Publication-permission decision required

The accepted context requires a valid per-item basis for customer images and testimonials; it has not selected the proof format or authority to attest it. The proposed `content_publication_authorization` table records `basis_code`, an internal evidence pointer, admin approver and withdrawal history. A published flag alone is insufficient. Approval must answer:

1. Which content kinds and images require customer permission, including event media with identifiable people?
2. Which basis codes are allowed, who may attest each basis, and what evidence must be retained outside public output?
3. What makes a permission valid for an edited quote, attribution or replacement image?
4. Who can withdraw permission, and how quickly must public text, cached images and signed access become unavailable?
5. Which administrator can publish/unpublish/delete, and what audit/retention record survives removal?

**Proposed safe default:** all new items begin as draft; public queries require both published state and active authorization; missing or withdrawn authorization hides the item and media. Customer images/testimonials stay unpublished until the accountable permission decision is recorded. This default does not claim that any specific legal basis has been approved.

## Evidence and handoff

Use disposable Docker and local `DocumentStore` for new database, create/edit/reload, role denial, draft, missing permission, withdrawal, media replacement/delete failure, public read error and authorized published result. Current ordinary admin/public desktop/mobile and keyboard captures must show admin publish → public item/media by the same ID, plus date-boundary All/Upcoming/Past filtering. W05 hands a governed projection to W06; W06 hands route evidence to M5-W01/W02. The changed Neon byte adapter's narrow provider check belongs to W01; do not repeat it for every content ticket.
