# Sealing Memory Snapshots

QuantumGuard v1 (CONTRACT-v1) **verifies** evidence bundles. It does **not** sign them.

## To produce a sealed v0.1 snapshot

1. Canonicalize the memory files you want to seal. The working reference is `OPERATOR_PAGES_DAILY_CONTEXT.md`. A file under `daily/` is a dated record, not the live reference.
2. Produce a CONTRACT-v1 bundle externally:
   - payload = raw bytes of the canonical snapshot
   - payload_hash = SHA-256 of those bytes
   - signature = Ed25519 signature over the 32-byte hash (external signer)
   - public_key = corresponding 32-byte raw key
   - alg = "ed25519", version = "1"
3. Verify with the pinned QuantumGuard v1 binary:
   ```bash
   qg verify sealed-memory-v0.1.json
   ```
4. Expected verdict: PASS (if well-formed and signature matches) or FAIL / INDETERMINATE otherwise.

This repository does not contain a signed bundle. Any claim of a sealed artifact requires a verified PASS from qg.

## Non-claims

- No post-quantum.
- No built-in signing in this repo.
- No claim that a v0.1 seal exists until a verified bundle is committed.
