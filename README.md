# Operator Pages Memory

Cross-model persistent memory for the Operator Pages / QuantumGuard ecosystem.

**Pinned to QuantumGuard CONTRACT-v1** (frozen 2026-09-09).  
Classical Ed25519. Single verifier. Offline. Three verdicts only.  
**No post-quantum claims.**

## Files

| File | Role |
|------|------|
| `MEMORY.md` | **Canonical constitution** (always-loaded source of truth) |
| `CONTEXT.md` | Short bootstrap block for new model sessions |
| `AGENTS.md` | Thin pointer to MEMORY.md (tool compatibility) |
| `docs/adr/` | Immutable architectural decision records |
| `daily/` | Append-only daily deltas (OPERATOR PAGES DAILY CONTEXT protocol) |

## Bootstrap

At the start of any new session (Grok, Claude, Gemini, etc.), paste or attach `CONTEXT.md` or the full `MEMORY.md`.

## Sealing note

QuantumGuard v1 **verifies** evidence bundles. It does **not** sign them.  
To seal a memory snapshot: produce a CONTRACT-v1 bundle externally, then verify with `qg verify`.  
This repository does not claim a sealed artifact until a verified bundle is present.

## License

MIT.

---
Operator Pages LLC
