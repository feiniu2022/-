# Batch32 verification summary

- Verification branch: batch32-verification-20261230
- Mode: source / coverage / metadata / schema / book_id audit only
- Semantic model calls: 0
- Human approval: 0
- Training eligible: 0
- Candidate parsed/processed chapters: 487 / 487
- Chapter-card coverage: 487 / 487
- Books with declared/source coverage 1.0: 4/5
- Metadata conflicts: 7
- Branches containing prior-book directories: 4/5

## Results

| # | book_id | title | parsed/processed | cards | arcs | coverage | status | training |
|---|---|---|---:|---:|---:|---:|---|---|
| 1 | FQ_7461461906209917976 | 既然重生，那就摆烂吧 | 53/53 | 53 | 3 | 0.981481 | needs_review (declared 54, parsed 53) | false |
| 2 | FQ_7711245305823366168 | 穿书女频，冰山女总裁被我虐惨了 | 98/98 | 98 | 4 | 1.0 | completed_with_metadata_note_structural_only | false |
| 3 | FQ_7699697181053160473 | 穿书赘婿，协议妻子全家听我心声 | 141/141 | 141 | 5 | 1.0 | completed_with_metadata_note_structural_only | false |
| 4 | FQ_7454771512105520190 | 龙隐7号 | 111/111 | 111 | 4 | 1.0 | candidate_structural | false |
| 5 | FQ_7709772490494446616 | 龙阙暗刃：无名护山河 | 84/84 | 84 | 5 | 1.0 | completed_with_metadata_note | false |

## Findings

- All five target directories are book_id-isolated: every chapter manifest/card and arc reference stayed within its target book_id (book04 uses local ch_0001 IDs consistently within its own directory).
- b1 has an unresolved declared-count mismatch: CSV/header 54 versus strict parsed 53 (chapter numbers 0–52). It remains needs_review.
- b2 has metadata mismatches: catalog 95 versus parsed/header 98; header chars 222851 versus measured/CSV 259481.
- b3 has catalog 139 versus parsed/header 141 and is missing characters/timeline/foreshadowing/conflicts/style_profile files.
- b4 has a character-count metadata conflict and stores audit_report.json instead of the required distillation_report.json; its local chapter ID schema differs from canonical FQ-prefixed IDs.
- b5 has catalog 82 versus parsed 84; all 84 headings are contiguous and non-duplicated.
- b1, b2, b3 and b5 branches inherited six non-target book directories. Only the target directory may be merged or backed up. b4 has no branch contamination.
- No semantic claims were accepted. All five remain structural candidates only and are excluded from training, preference promotion and RAG.

## Next actions

1. Resolve or retain b1 serial-snapshot missing-count note.
2. Add b3 missing auxiliary structure files.
3. Add b4 distillation_report.json and normalize chapter IDs.
4. Run independent semantic verification and human approval before any promotion.
