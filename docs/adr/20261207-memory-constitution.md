# ADR-20261207: Cross-Model Memory Constitution

**Status:** Accepted  
**Date:** 2026-12-07  
**Supersedes:** none

## Context

Operator Pages needs persistent memory that works across Gemini, Grok, Claude, and future models without relying on any vendor's chat history. The source of truth must match existing invariants from QuantumGuard CONTRACT-v1 rather than inventing a parallel system.

## Decision

Use a version-controlled Markdown constitution (`AGENTS.md`) plus short bootstrap (`CONTEXT.md`) and immutable ADRs. All models bootstrap from the same files. Decisions are append-only. The constitution is pinned to QuantumGuard CONTRACT-v1 (classical Ed25519, single verifier, offline, three verdicts).

## Consequences

- Cold starts eliminated by pasting CONTEXT.md or AGENTS.md.
- History is auditable via Git.
- No post-quantum claims.
- QuantumGuard v1 verifies evidence bundles but does not sign them; signing remains an external step if sealing is required.

## Options considered

- Vendor-native memory only (rejected: siloed, non-portable).
- Parallel custom schema (rejected: diverges from existing constitution).
