# Batch27 Verification Summary (2026-12-30)

- Mode: independent structural audit
- Books: 5
- Parsed/processed: **523/523**
- Chapter failures: **0**
- Missing/duplicate chapter numbers: **0/0**
- Arc cards: 24; total arc refs: 523
- Semantic independent verification: **0**
- Human approval: **0**
- Training eligible: **0**
- **All training_eligible remain false**

## Results

| Book | Chapters | Arcs | Coverage | Standard artifacts | Status | Key issue |
|---|---:|---:|---:|---|---|---|
| FQ_7504433474799946776 末日首长：开局接管一座县城 | 134/134 | 5 | 1.0 (arc values malformed) | complete | needs_review_arc_coverage_denominator | all chapter refs continuous; each arc coverage incorrectly 0.2239/0.1045 |
| FQ_7706064711053216830 列车求生：等级无上限我选被动技 | 105/105 | 4 | 1.0 | complete | verified_structural_candidate_with_metadata_note | CSV 102 vs parsed 105; measured chars differ; card-level refs omit SHA but manifest has it |
| FQ_7710909481600699417 穿书公路：开局截胡男主正宫美人 | 114/114 | 4 | 1.0 | complete | verified_structural_candidate_with_metadata_note | CSV 108 vs parsed 114 |
| FQ_7716785982929914904 星际领主：开局签到一艘护卫舰 | 68/68 | 3 | 1.0 | INCOMPLETE | needs_review_missing_standard_files | missing book_manifest, characters, timeline, foreshadowing, conflicts |
| FQ_7715432224988154942 末日车队，开局复制四个序列超凡 | 102/102 | 6 | 1.0 (arc values malformed) | complete | needs_review_arc_coverage_denominator | ARC_006 coverage=0.1 despite all 12 refs present |

## Structural checks

- Every chapter manifest is contiguous from 1 through the parsed count.
- Every chapter-card count equals processed count.
- All chapter cards carry the correct book_id; no cross-book contamination was observed.
- Source paths and source blob references match the batch source identity. Book02 embeds the blob SHA in its book manifest rather than each chapter card.
- Structural candidates contain placeholders/null semantic fields by design. This is **not** semantic distillation.
- No candidate was promoted to training/RAG.

## Source branches

- batch27-book01-20261230 @ 9f68dededd8a292d74ed490471effffc7d85f982
- batch27-book02-20261230 @ ba4c57382d1f56c2afcb23e20596fbfc69c388af
- batch27-book03-20261230 @ 58314a5326df9321a33d90b68c4bef293f8e1723
- batch27-book04-20261230 @ 87300c71fb26d293f916967491ccccea8899bc1a
- batch27-book05-20261230 @ 7814c46ea4e51ede87ca837f82c98104d5c2a4e3

## Next actions

1. Fix arc coverage denominator in books 01 and 05; do not alter chapter cards.
2. Add missing book-level artifacts for book 04.
3. Keep all five training_eligible=false until semantic source-grounded review and human approval.
