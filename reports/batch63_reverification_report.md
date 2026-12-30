# Batch 63 Reverification Report

- Run date: 2026-12-30
- Source: `feiniu2022/fanqie-novel-fulltext`
- Output branch: `batch63-reverification-20261230`
- Mode: read-only verification; book cards modified: 0
- Semantic verification: not performed; human approval: false; training eligible: 0

## Totals

| Metric | Value |
|---|---:|
| Books | 5 |
| Artifact-complete books | 4 |
| Artifact-incomplete books | 1 |
| Parsed chapters | 435 |
| Processed chapters | 435 |
| Failed chapters | 0 |
| Chapter cards | 435 |
| Chapter manifest lines | 435 |
| Verification lines | 328 |
| Verification pending | 235 |
| Verification needs_revision | 93 |
| Verification absent | 107 |
| Arc cards | 24 |
| Source coverage range | 1.0–1.0 |

## Per-book results

| Book | Head | Ch | Cards | Verifications | Arcs | Artifacts | Coverage | Status | Blocker |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| FQ_7711963386774309912 | `33c5c112` | 107 | 107 | 0 | 6 | 11/15 | 1.0 | needs_review | Missing 4 artifacts and all chapter verifications; missing chapter numbers 21,47; duplicate 45 |
| FQ_7708581715547016254 | `da3c416a` | 92 | 92 | 92 pending | 4 | 15/15 | 1.0 | completed_with_metadata_note | No independent semantic verification |
| FQ_7712743620821928984 | `995f665f` | 88 | 88 | 88 pending | 3 | 15/15 | 1.0 | needs_review | Repaired artifacts present; chapter 82 missing; no semantic verification |
| FQ_7695401568027298878 | `f2ec675b` | 93 | 93 | 93 needs_revision | 4 | 15/15 | 1.0 | completed_with_metadata_note | All verifications require revision |
| FQ_7715086787089026073 | `8591a451` | 55 | 55 | 55 pending | 7 | 15/15 | 1.0 | completed_with_metadata_note_pending_verification | No independent semantic verification |

All checked chapter-card source hashes match each book's declared source SHA. The 15-file schema accepts `arc_cards.json` or `arc_cards.jsonl` as the arc artifact variant.

## Decision

Batch 63 is **not verified complete**. No book is promoted to semantic, human-approved, or training-ready. The repaired book 03 is structurally restored and passes file/line/source checks, but remains `needs_review`.

## Next actions

1. Repair book 01's four missing artifacts and rerun verification.
2. Independently semantically verify pending/needs_revision chapter records without editing chapter cards.
3. Keep all `training_eligible=false` until independent verification and human approval.
4. Update central manifest/dedupe only after parent-agent acceptance of this report.
