# Security and Authorization

Creator authority is represented by local, signed records. It is technical evidence of an asserted permission; it is not legal proof of identity, ownership, or copyright.

## Keys

Workflow mode stores an Ed25519 private key as encrypted PKCS#8 PEM. The passphrase is required to unlock it. Do not commit the key file, a workspace directory, private assets, or passphrases to source control.

## Authorization

An `AuthorizationRecord` binds a creator ID to allowed domains, operations, optional asset hashes, issue time, optional expiry, and a signature. Generation checks the signature, requested domain, requested operation, expiry, and locally recorded revocations before a backend is prepared.

## Approval and revocation

An approval is signed by the creator key and binds the immutable generation-record digest and output hash before certified export. Workflow operations load those artifacts by digest rather than trusting caller-supplied record objects. Revocation creates a signed, hash-linked state record. Subsequent generation and export using that authorization are denied, and malformed or missing referenced revocation state fails closed.

The framework does not communicate with external identity providers, upload creative material, or attempt to recall already distributed files. A local-only workspace cannot detect an attacker restoring an older, internally valid filesystem snapshot; deployments that need rollback detection require an external timestamp or witness.
