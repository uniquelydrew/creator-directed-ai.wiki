# Provenance and Artifacts

Each workspace is a local content-addressed store. Bytes and canonical JSON documents are addressed by SHA-256 and written under `objects/sha256/<prefix>/<digest>`. Reading validates the digest again, so altered content is rejected.

## Generation records

Each generation records its creator and authorization IDs plus the immutable authorization digest, domain, backend and registry-resolved model identity, request/specification/output hashes, policy result and reasons, seed, and parent artifact hashes. Request, specification, authorization, evaluation, approval, and revocation records are all stored as immutable JSON artifacts.

## Certified export

Export requires a matching accepted approval whose Ed25519 signature validates against the creator’s public key. The generation authorization must not appear in the local revocation index. The exported file is copied from its validated content-addressed object.

## What provenance does not prove

Hashes prove that stored bytes have not changed. Signatures prove possession of the corresponding local signing key. Neither establishes copyright ownership, confirms the legitimacy of a claimed license, or prevents a compromised computer from modifying local state.
