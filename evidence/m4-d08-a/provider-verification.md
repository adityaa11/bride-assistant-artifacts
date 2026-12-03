# DTV-M4-D08-A — isolated Neon provider verification

**Overall verdict: FEASIBLE_WITH_REQUIRED_CHANGES.** This provider-backed run supersedes the earlier access-blocked [partial run](scope-and-verdict.md). On 3 December 2026, an isolated Free-plan Neon project and private bucket were created in Singapore. The original `bride-assistant` project, bucket, credentials and production deployment were untouched. Every provider case used synthetic bytes; no SQL migration or application implementation was performed. The exact source binding and file hashes remain in [execution.json](execution.json); the new [provider-results.json](provider-results.json) has one timestamped record per V01–V18 case, with expected and actual results, configuration, sanitized status/error, evidence reference and verdict.

## Provider case results

| Case | Observed result | Verdict |
| --- | --- | --- |
| V01 | Authenticated S3 list 200 and put 200 against an initially empty bucket. | PASS |
| V02 | Presigned browser POST 204; stored object Head 200. | PASS |
| V03 | Exactly 10,485,760 bytes: POST 204; Head reports 10,485,760. | PASS |
| V04 | 10,485,761 bytes: POST 400 `InvalidArgument`; Head 404. | PASS |
| V05 | 1,025 bytes against a 1,024-byte reservation: POST 400 `InvalidArgument`; Head 404. | PASS |
| V06 | Changed key: 403; changed POST policy: 400. | PASS |
| V07 | Expired POST: 403 `AccessDenied`; Head 404. | PASS |
| V08 | Unsigned private GET: 403; authenticated/signed reads returned exact bytes. | PASS |
| V09 | Head, Get and Copy returned 200; copied destination existed. | PASS |
| V10 | SHA-256 of copied protected bytes matched the synthetic input. | PASS |
| V11 | Replaying the same incoming POST succeeded and replaced incoming bytes. The previously copied protected object stayed unchanged. This characterizes a replay hazard; POST authorization is not one-time. | PASS, with required mitigation |
| V12 | Altering the incoming POST key to the protected key returned 403; protected bytes stayed unchanged. | PASS |
| V13 | Two concurrent destination CopyObject operations both returned 200 despite signed `If-None-Match: *`; sequential copy also returned 200 twice. The same header on PutObject produced 200 then 412. Distinct protected destination keys remained stable after incoming overwrite. | **FAIL: conditional CopyObject** |
| V14 | Authorized PDF range GET returned 206, `Content-Range: bytes 0-4/57`, and the exact five bytes. | PASS |
| V15 | Initial CORS rule allowed `*`. A restrictive rule was accepted (200). Real browser GET/POST succeeded from allowed `127.0.0.1` origin (200/204) and were blocked from `localhost` (TypeError). | PASS after configuration |
| V16 | First and repeated DeleteObject returned 204; Head returned 404. | PASS for observed absence, not permanent erasure |
| V17 | Multipart upload began before a two-second authorization expiry, completed after it, returned 403 `AccessDenied`; Head 404. | PASS |
| V18 | A still-valid POST succeeded after a prior DeleteObject 204; Head then returned 200. This proves late arrivals require reconciliation. | PASS as recovery characterization |

The file-size cases sent actual provider requests and bypassed frontend validation. V15 used a browser, not a simulated CORS header. V11 and V18 describe provider behavior; they do not claim an application finalization or cleanup coordinator exists yet.

## Required architectural changes

1. Use one-time *application reservations* rather than assuming a presigned POST is single-use. Finalize only after server-side status, owner, size, type and SHA-256 verification. Never make incoming keys authoritative.
2. Do **not** rely on `If-None-Match` for Neon `CopyObject` destinations. Allocate a fresh protected key for each finalization attempt. The provider probe showed two distinct copies remained stable after the source was overwritten. A future SQL transaction must select one authoritative protected key, reject stale reservations and retain retryable orphan cleanup. SQL locking alone cannot stop a browser upload already authorized against the external object store.
3. Configure CORS explicitly for approved application origins, methods and headers. Neon's initial wildcard rule permitted both tested origins. CORS is a browser control, not authorization; private bucket access and signed URLs remain required.
4. Reconcile late uploads and interrupted deletion. A 204 DeleteObject response can precede a still-valid upload that recreates the key. Repeat deletion and Head checks worked in this run, but neither proves permanent erasure or account-backed restore. M5-W03 still owns recovery evidence.

[The proposed DocumentStore amendment](interface-amendment.md) is a planning input. No migration-dependent implementation may proceed without the rendered ERD proposal and explicit confirmation required by AGENTS.md. D-03 policy, scanner, retention, hold and M5 release gates remain pending. The current run does not authorize production activation.

## Dependency and security checks

The earlier disposable dependency run installed all three AWS SDK packages at `3.1184.0` with the source lockfile and passed TypeScript, Next build, local proof lifecycle and DocumentStore tests. The baseline lockfile's existing critical `cross-spawn` advisory remains separate from this provider finding; see [dependency record](dependency-lock-record.json) and [partial-run record](scope-and-verdict.md).

## Cleanup state

All synthetic object keys were under a unique D08-A prefix. Per-case deletion found no failed Head checks. A final list found four residual browser-test objects; all four were removed. A second pass found two new browser-test objects; both were removed. The final list at `2026-12-03T14:32:12.371Z` returned **zero objects** in the entire isolated bucket. The user chose to keep the empty test project for planning review. The local credential copy and temporary workspace were removed; see [provider cleanup](provider-cleanup.md). No permanent erasure claim is made from these observations.

## Official references (retrieved 3 December 2026)

- [Neon Object Storage architecture](https://neon.com/blog/building-neon-object-storage): S3-compatible branch endpoint and Neon-managed bucket access.
- [AWS POST policy](https://docs.aws.amazon.com/AmazonS3/latest/developerguide/sigv4-HTTPPOSTConstructPolicy.html): POST conditions and expiry semantics for AWS S3; Neon behavior above was measured separately.
- [AWS conditional writes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html): expected AWS conditional-copy behavior; Neon differed in this run.
- [AWS CORS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cors.html): browser-origin control is separate from bucket permission.
