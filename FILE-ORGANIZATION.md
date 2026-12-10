# File Organization — Operator Pages
Date: 2026-12-09. Status: APPROVED by founder, Dec 10, 2026.
Owner: danpennic-sys. Repo: operator-pages-memory.

## Problem
Files end up in places unassigned, unlabeled. Gate001 zip sat in Drive root
as PROPOSED but not named that way. OP-EVIDENCE Rev 0.3 was a draft that
did not say DRAFT clearly enough. Tracker dates conflicted.

## Rule
No file lives without a date, a product, and a status.
If you cannot label it in 10 seconds, it goes in the Inbox — never in the
root, never in a random folder.

## Naming
`YYYY-MM-DD_product_what_STATUS.ext`

Examples:
- `2026-12-07_operator-pages-memory_gate001_PROPOSED.zip`
- `2026-12-09_op-evidence-001_rev03_DRAFT.docx`
- `2026-12-01_meetingseal_sales-playbook_APPROVED.docx`

Status words — use only these:
- `DRAFT` — working, not decided
- `PROPOSED` — waiting for founder approval
- `APPROVED` — decided, use this one
- `FROZEN` — do not change, ever
- `ACTIVE` — live tracker / live sheet
- `ARCHIVE` — old, keep for history only

No "final", "final2", "new", "updated". Status replaces all of that.

## Folders — same in Drive, GitHub, and laptop
```
00-INBOX-UNLABELED/
01-OPERATOR-PAGES-MEMORY/
02-QUANTUMGUARD/
03-SEALS/
04-SALES-FUNNEL/
05-PROOF/
99-ARCHIVE/
```

## Frozen files — do NOT rename
Do not rename a frozen file to add a date/status. That breaks links and
breaks the freeze. For frozen files, status lives in FILE-INDEX.md, not in
the filename. Examples in this repo:
- `OPERATOR_PAGES_DAILY_CONTEXT.md` — sole working reference, append-only
- `CONTEXT.md`, `MEMORY.md` — working reference, append-only in spirit
- In quantumguard: `CONTRACT-v1.md` — FROZEN 2026-09-09

New, non-frozen files follow the naming rule from the day they are created.

## Intake — 10 seconds, on phone
1. Date it — today, unless the file says otherwise.
2. Product — which Seal / QuantumGuard / Memory / Funnel?
3. Status — DRAFT, PROPOSED, APPROVED, FROZEN, ACTIVE, ARCHIVE?
4. Rename it with that pattern, put it in its folder.
5. If you cannot answer 2 or 3, put it in `00-INBOX-UNLABELED` and move on.

## Weekly sweep — 10 minutes, Friday
1. Open `00-INBOX-UNLABELED`.
2. For each file, answer product + status, rename, move it out.
3. If a file has been in the Inbox 2 weeks, decide: label it, archive it,
   or delete it.
4. Inbox must be empty at the end of the sweep.

## Index
`FILE-INDEX.md` in this repo is append-only. Add one line per new file,
never rewrite old lines:
`2026-12-09 | quantumguard | qg verify PASS | 05-PROOF/2026-12-09_quantumguard_verify_PASS.txt`

## Approval
APPROVED by founder Dec 10, 2026. It is now authority, same standing as
other approved files in this repo. Previously PROPOSED Dec 9, 2026.
