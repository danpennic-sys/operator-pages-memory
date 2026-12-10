# FILE-INDEX — Operator Pages
Append-only. Add one line per file. Never rewrite old lines.
Inventory read live from GitHub, 2026-12-09.

## operator-pages-memory — HEAD 7e43faeec48d2dd9252d515ed88265c56487652d
Date | Path | Status | Notes
2026-12-07 | AGENTS.md | APPROVED | 346 bytes, root
2026-12-07 | CONTEXT.md | APPROVED | 658 bytes, root
2026-12-07 | LICENSE | DISPUTED | Proprietary, counsel not reviewed. Gate001 proposed MIT. Do not resolve here.
2026-12-07 | MEMORY.md | APPROVED | 3,146 bytes, root
2026-12-09 | OPERATOR_PAGES_DAILY_CONTEXT.md | FROZEN / ACTIVE | 8,082 bytes. Sole working reference, append-only.
2026-12-07 | README.md | APPROVED | 1,432 bytes, root. Note: earlier README said MIT — not a decision to open repo.
2026-12-07 | SEALING.md | APPROVED | 1,093 bytes, root
2026-12-07 | daily/2026-12-07.md | APPROVED | 690 bytes. Gate001 day record.
2026-12-07 | docs/adr/20261207-memory-constitution.md | PROPOSED | 1,134 bytes. ADR-20261207, pending founder approval, NOT Accepted.

Proposed new files (this change):
2026-12-09 | FILE-ORGANIZATION.md | PROPOSED | This system, pending founder approval.
2026-12-09 | FILE-INDEX.md | PROPOSED | This index.

## quantumguard — HEAD 13afedc67f7b8b50bdc83e4e15bacf4b8bcb90f7
Date | Path | Status | Notes
2026-09-09 | CONTRACT-v1.md | FROZEN | 2,465 bytes. CONTRACT-v1 frozen 2026-09-09. Do NOT rename.
2026-11-10 | CONTRACT-PQC-1.md | PROPOSED | 3,262 bytes. PQC is opt-in only, not a product claim.
2026-11-10 | PQC-TRACK-MLDSA65.md | DRAFT | 3,247 bytes. Rust ML-DSA-65, not wired into v1.
2026-11-10 | README.md | APPROVED | 5,779 bytes.
2026-11-10 | MARKETING.md | DRAFT | 4,986 bytes. Contains post-quantum wording that conflicts with v1. Do not publish as-is.
2026-11-10 | PATCHES.md | DRAFT | 4,328 bytes.
2026-11-10 | UPGRADE-v1-to-v2.md | DRAFT | 3,247 bytes. v1 does not silently upgrade.
2026-11-10 | LICENSE-MIT | APPROVED | 1,070 bytes. QuantumGuard only, MIT OR Apache-2.0.
2026-11-10 | LICENSE-APACHE | APPROVED | 10,758 bytes. QuantumGuard only.
2026-11-10 | .goreleaser.yml | APPROVED | 1,283 bytes.
2026-11-10 | go.mod | APPROVED | 29 bytes.
2026-11-10 | vectors/ | ACTIVE | Conformance vectors, 6 listed in README.
2026-11-10 | verifier/ | ACTIVE | Single deterministic verifier.
2026-11-10 | cmd/, http/, docs/, evidence/ | ACTIVE | Code + docs, not relabeled here.
2026-11-10 | OP-PROOF-PACKAGE-001/ | PROPOSED | Generator not run, not locked.
2026-11-10 | rust/, tools/, stripe-test/, .github/ | ACTIVE | Supporting, not relabeled here.

## Other core repos — inventory only, no renames proposed here
- op-evidence-001 — Rev 0.2 on GitHub. Rev 0.3 is a Drive DRAFT, not approved, not verified.
- fieldcamseal, fieldcamseal-ios, meetingseal, waiverline — read Dec 9, 2026. No renames proposed until their root files are inventoried the same way.
- 87 repos total found for danpennic-sys, 81 public. Most are Seal-family repos, one per product. That is the product structure — do not collapse them into one repo.

## Unlabeled / unassigned — where they go
- Any file with no date/product/status goes to `00-INBOX-UNLABELED/` first.
- Drive root files, including the three code zips not unpacked, are NOT in this GitHub index. They need a separate Drive index, and explicit founder approval before unpacking.

## Approval — Dec 10, 2026
2026-12-10 | FILE-ORGANIZATION.md | APPROVED | Founder approval Dec 10, 2026. Status changed from PROPOSED.
2026-12-10 | FILE-INDEX.md | APPROVED | Founder approval Dec 10, 2026. Status changed from PROPOSED.
