# Proposed DocumentStore amendment — planning only

The accepted `DocumentStore.put/read` contract remains the application byte boundary. Direct browser upload needs an additional reservation/finalization contract above it, owned by the authorized proof or content facade. This is an interface proposal, not implementation authority.

```ts
interface DirectUploadPort {
  reserve(input: { collection: DocumentCollection; ownerRecordId: string; mediaType: DocumentMediaType; maxBytes: number; expiresAt: Date }): Promise<{ reservationId: string; incomingKey: string; method: 'POST' | 'PUT'; authorization: unknown }>;
  inspectIncoming(reservationId: string): Promise<{ size: number; sha256: string; mediaType: DocumentMediaType } | null>;
  promote(input: { reservationId: string; expectedSha256: string; protectedKey: string }): Promise<{ protectedKey: string; sha256: string; size: number }>;
  removeIncoming(reservationId: string): Promise<void>;
  removeProtected(protectedKey: string): Promise<void>;
}
```

`authorization` is intentionally opaque and must never be logged or retained in evidence. The facade authorizes owner, booking state and quota before reserve; the port constrains generated incoming key, type, size and short expiry if the provider supports those constraints. If it cannot, enforce a safe server-observed size and fail closed before promoting, while preventing oversized uploads from becoming authoritative. A presigned PUT must sign required headers and receive the same provider boundary tests.

`promote` must copy to a fresh protected key that browser credentials cannot write, verify destination bytes and SHA-256, then let a database transaction select that key as authoritative. A retry uses a new key or a proven conditional destination write. Finalization must be idempotent by reservation ID and reject stale state. SQL transactions coordinate metadata, not already-issued external writes. Orphan incoming/protected objects and late uploads require a retryable reconciler. Deletion remains an injected lifecycle port and must report attempts honestly; metadata and booking history have their separate retention responsibilities.

Provider confirmation is required for POST support, exact size rejection, conditional copy/write, private reads, byte ranges, CORS and removal semantics before narrowing this proposal into an implementation contract. No SQL migration is defined here.

## Provider finding (3 December 2026)

The isolated Neon test accepted presigned POST policies and enforced the tested upload size and key constraints. It accepted two destination CopyObject writes even with a signed `If-None-Match: *` header. The implementation contract must therefore require a fresh protected destination key per attempt and transactional selection of one authoritative key; conditional CopyObject cannot be the concurrency guard. Incoming POST authorizations were replayable, so finalization must prevent replayed incoming bytes from replacing protected bytes and must reconcile late uploads after cleanup.
