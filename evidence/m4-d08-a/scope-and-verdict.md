# DTV-M4-D08-A — verification record

**Overall verdict: BLOCKED.** This is a partial disposable technical run, not a provider-backed verification or planning approval. Source: `bride-assistant` commit `41f59e58c7bd4cb2a2f03259f6a172cc5f593ec5`; context artifact commit `75086c1cb800e7b0596968a21b381dda764de7b3`. Full file hashes and each case record are in [execution.json](execution.json).

## Scope and method

The source repository was read only. A unique checkout was made from `git archive HEAD` under the system temp directory. All installations, local scripts, compilation and build outputs stayed there. The exact source lockfile was installed using Node 24.22.3, then the three AWS SDK v3 packages were added only to the disposable copy. No SQL migration, production adapter, application route or provider object was created.

Inspected: AGENTS.md, package manifest and lockfile, Next config, `DocumentStore`, local adapter, proof policy, database configuration/transaction code; Stack Context, architecture, D-02/D-03/D-06, approved PA-M2-T07-01, H-M2-06, H-M2-07-TECH v2.0 and M4 proof controls. The source manifest requires Node `>=24.22.3 <25`; the host's default Node was 24.19.0, so the required release was installed only in temp.

## Dependency compatibility

| Package | Tested version | Result |
| --- | --- | --- |
| `@aws-sdk/client-s3` | 3.1184.0 | Installed with baseline; Node engine `>=20.0.0` |
| `@aws-sdk/s3-request-presigner` | 3.1184.0 | Installed with baseline; Node engine `>=20.0.0` |
| `@aws-sdk/s3-presigned-post` | 3.1184.0 | Installed with baseline; Node engine `>=20.0.0` |

The lockfile records npm registry tarball URLs and SHA-512 integrity values for these versions (see [dependency-lock-record.json](dependency-lock-record.json)). `npm ci`, `tsc --noEmit`, and the final Next build passed. The first build failed because the Windows sandbox denied Turbopack junction creation; a rerun with junction permission passed. The local proof lifecycle and in-memory DocumentStore contract scripts passed. A synthetic offline signing probe produced an exact-key POST policy with `content-length-range` 1–10,485,760 and a 300-second expiry. It signed `content-length` on a sample PUT URL. These are SDK behavior, not Neon enforcement.

`npm audit --package-lock-only` found one critical advisory, [GHSA-ghv9-86vm-4v8m](https://github.com/advisories/GHSA-ghv9-86vm-4v8m), for transitive `cross-spawn` 7.0.6. The original lockfile's baseline audit showed the same advisory. It is an existing dependency risk to resolve before relying on build tooling, not an AWS SDK conflict.

## Provider access

The first-pass inspection checked process variables and local env-file key names, but missed the ignored `.local-storage/m2-local/` operator directory. A follow-up inspection found the original M2-T01 production-branch endpoint and branch-scoped read/write credential files there, matching [H-M2-01](../m2-t01/H-M2-01-topology-v1.md). Those production resources are excluded by the DTV brief. No separate isolated Neon endpoint, bucket or test credential was identified, and no provider request was made. V01–V18 are all **BLOCKED**; [execution.json](execution.json) records each expected result, absence of an actual result, configuration, timestamp of assessment, null response status and evidence reference. No file-size boundary, POST policy enforcement, replay behavior, protected-key isolation, CORS, range, conditional write or deletion claim is established. In particular, the synthetic signing probe cannot show that Neon accepts or enforces POST conditions.

## Capability and security assessment

Neon documents an S3-compatible endpoint for the AWS SDK, with bucket visibility controlled through Neon rather than S3 ACL or bucket-policy mutation. AWS documents POST policy conditions, conditional writes, presigned URLs and CORS, but those AWS behaviors are only hypotheses for Neon's implementation until V01–V18 are run against isolated Neon resources. A presigned PUT with signed `content-length` is an alternative to investigate if Neon rejects POST policies; its actual size enforcement must be tested at 10,485,760/10,485,761 bytes and each reserved size. If conditional destination writes fail, use a fresh protected destination key per finalization attempt and transactionally select the authoritative key. SQL locks alone cannot stop an already-issued browser authorization from writing external storage. Never grant browser writes to protected prefixes. Compare protected bytes with an independently computed SHA-256 after copy/finalization, and keep retryable cleanup for late arrivals. A successful DeleteObject response alone is not an erasure guarantee.

## Decision recommendation and gates

Do not freeze SQL-01.D08-A or approve M4-W01 from this run. Obtain isolated, synthetic Neon resources and execute V01–V18 with sanitized response evidence. Review provider-specific semantics and the proposed [DocumentStore amendment](interface-amendment.md), then revise the M4 proposal if needed. Any migration-dependent implementation still requires the separate rendered ERD preview, definition/purpose/responsibilities and explicit user confirmation under AGENTS.md. Production policy, recovery and activation remain separate M4/M5 gates.

## Official references (retrieved 3 December 2026)

- [Neon Object Storage architecture](https://neon.com/blog/building-neon-object-storage): S3 wire protocol, branch endpoint and Neon-controlled bucket access.
- [AWS POST policy](https://docs.aws.amazon.com/AmazonS3/latest/developerguide/sigv4-HTTPPOSTConstructPolicy.html): expiration and condition structure.
- [AWS SDK v3 S3 examples](https://docs.aws.amazon.com/sdk-for-javascript/v3/developer-guide/javascript_s3_code_examples.html): presigned PUT, range reads and SDK usage.
- [AWS conditional writes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html): If-None-Match and concurrent behavior for AWS S3.
- [AWS CORS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cors.html): browser checks are separate from bucket ACLs and policies.

