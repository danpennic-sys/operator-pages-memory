# Operator Pages Memory Constitution (MEMORY.md)

**Last updated:** 2026-12-09  
**Pinned to:** QuantumGuard CONTRACT-v1 (frozen 2026-09-09)

Invariants live in this file. The sole persistent working reference is OPERATOR PAGES DAILY CONTEXT: `OPERATOR_PAGES_DAILY_CONTEXT.md`. This file does not replace it.

## Core Invariants (non-negotiable)

These are taken directly from QuantumGuard CONTRACT-v1 and the Operator Pages stack. Do not weaken them.

1. **Single deterministic verifier.** Exactly one verifier implementation. CLI and HTTP call the identical function.
2. **Classical Ed25519 only for production claims.** No post-quantum claims. ML-DSA-65 is reserved, not productized.
3. **Offline / air-gap capable.** No network, DNS, registry, revocation, or wall-clock dependency inside verification.
4. **Three verdicts only:** `PASS` | `FAIL` | `INDETERMINATE`.
5. **Verification is a pure function of the evidence bytes.**
6. **IDENTITY IS EVERYTHING** for any visual or identity work. No fabricated faces or de-aging.
7. **Append-only history.** Decisions and daily deltas are never rewritten. Supersede with a new record.

## Project Overview

- **Name:** Operator Pages / Operator Evidence Gate (OEG) / QuantumGuard Ecosystem
- **Objective:** Local-first, deterministic evidence-sealing tools for construction trades and field operators.
- **Current phase:** Development + early commercialization (open-core + commercial packs)
- **Commercial model:** One-time or annual Operator Packs; direct fulfillment; no complex funnels initially.

## Architecture

- Core verifier: Go (QuantumGuard) + optional Rust ML-DSA-65 (unwired for product claims)
- Evidence format: CONTRACT-v1 JSON bundle (Ed25519)
- Formal: Coq where used
- UI: React where present
- Distribution: GitHub open core + Stripe/Gumroad/direct for packs

## Cross-Model Rules

- Paste or attach `OPERATOR_PAGES_DAILY_CONTEXT.md` and this file (or the short CONTEXT.md) at the start of every new model session.
- Update this file only when an invariant, product boundary, or architectural decision changes.
- Distinguish facts from proposals. Never invent progress, test results, or status.
- Daily Delta protocol: at session end, append a dated entry to `OPERATOR_PAGES_DAILY_CONTEXT.md`. Sections, in order: Decision, Evidence, Blockers, Not verified, Next three actions. Do not append to `daily/`. Do not rewrite prior entries.

## Bootstrap

```markdown
Read OPERATOR_PAGES_DAILY_CONTEXT.md and MEMORY.md.
Working reference name: OPERATOR PAGES DAILY CONTEXT.
Core invariants: classical Ed25519 only, single verifier, offline, three verdicts, IDENTITY IS EVERYTHING.
Current focus: Seal-family productization + repeatable revenue + this memory system.
Always update MEMORY.md on architectural or milestone changes.
Append daily deltas only to OPERATOR_PAGES_DAILY_CONTEXT.md.
Do not claim post-quantum. Do not invent progress.
```

---
*Invariants in this file are cross-model. The sole persistent working reference is OPERATOR PAGES DAILY CONTEXT (`OPERATOR_PAGES_DAILY_CONTEXT.md`). It is append-only.*
*AGENTS.md points here and at that file for tool compatibility.*
