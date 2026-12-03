# DTV-M4-D08-A evidence index

**Current verdict: FEASIBLE_WITH_REQUIRED_CHANGES.** An isolated Singapore Neon project and private bucket were tested with synthetic data. Conditional destination CopyObject ignored a signed `If-None-Match: *`; unique protected keys and transactional authoritative selection are required. The user chose to keep the empty test project for planning review.

- [Provider-backed V01–V18 result and recommendation](provider-verification.md)
- [Machine-readable provider case records](provider-results.json)
- [Provider resource cleanup state](provider-cleanup.md)
- [Exact dependency versions and npm integrity values](dependency-lock-record.json)
- [Reproduction guide](reproduction.md)
- [Proposed DocumentStore amendment](interface-amendment.md)
- Historical first pass: [scope and access-blocked verdict](scope-and-verdict.md), [machine-readable local results](execution.json), [local cleanup](cleanup.md)

This evidence is for planning review. It does not authorize GO M4, SQL migrations or production activation.

