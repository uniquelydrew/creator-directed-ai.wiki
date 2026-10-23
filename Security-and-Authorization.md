# Security and Authorization

Creator authority is represented by local, signed records. It is technical evidence of an asserted permission; it is not legal proof of identity, ownership, or copyright.

## Keys

Workflow mode stores an Ed25519 private key as encrypted PKCS#8 PEM. The passphrase is required to unlock it. Do not commit the key file, a workspace directory, private assets, or passphrases to source control.

## Authorization

An `AuthorizationRecord` binds a creator ID to allowed domains, operations, optional asset hashes, issue time, optional expiry, and a signature. Generation checks the signature, requested domain, requested operation, expiry, and locally recorded revocations before a backend is prepared.

## Approval and revocation

An approval is signed by the creator key and must match the generation record before certified export. Revocation creates a signed record and updates the local revocation index. Subsequent generation and export using that authorization are denied.

The framework does not communicate with external identity providers, upload creative material, or attempt to recall already distributed files.
