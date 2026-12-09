# Operator Pages Memory

Cross-model persistent memory for the Operator Pages / QuantumGuard ecosystem.

**Pinned to QuantumGuard CONTRACT-v1** (frozen 2026-09-09).  
Classical Ed25519. Single verifier. Offline. Three verdicts only.  
**No post-quantum claims.**

## Files

| File | Role |
|------|------|
| `OPERATOR_PAGES_DAILY_CONTEXT.md` | **OPERATOR PAGES DAILY CONTEXT** — sole persistent working reference. Append later deltas here. |
| `MEMORY.md` | Invariants. Not the working reference. |
| `CONTEXT.md` | Short bootstrap block for new model sessions |
| `AGENTS.md` | Thin pointer for tool compatibility |
| `docs/adr/` | Immutable architectural decision records |
| `daily/` | Dated records already written. Not the live working name. Do not rewrite them. |

Historical revision labels (`OP-CONTEXT-001 Rev 0.2` and the same class) stay inside dated records only.

## Bootstrap

At the start of any new session (Grok, Claude, Gemini, etc.), read `OPERATOR_PAGES_DAILY_CONTEXT.md` and `CONTEXT.md`.

## Sealing note

QuantumGuard v1 **verifies** evidence bundles. It does **not** sign them.  
To seal a memory snapshot: produce a CONTRACT-v1 bundle externally, then verify with `qg verify`.  
This repository does not claim a sealed artifact until a verified bundle is present.

## License

Not settled in this repository.

No `LICENSE` file is on `main`. An earlier README line said MIT. `OPERATOR_PAGES_DAILY_CONTEXT.md` has a proprietary header. This section does not add a license and does not decide which text controls.

---
Operator Pages LLC
