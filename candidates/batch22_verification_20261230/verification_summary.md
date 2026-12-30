# Batch 22 Verification (2026-12-30)

- Verifier: single independent structural/metadata verifier
- Result: partial; 4 outputs verified, book05 blocked with no final artifact
- Assigned: 5 books
- Parsed/processed received: 277/277
- Chapter failures: 0 among received outputs
- Arcs: 14
- Semantic verification: 0
- Human approval: 0
- training_eligible: false for every book

## Verified outputs

| book_id | title | chapters | arcs | coverage | status | metadata |
|---|---|---:|---:|---:|---|---|
| FQ_7710084069681269822 | 大唐：开局诬告长孙无忌谋杀我！ | 75/75 | 5 | 1.0 | verified_structural_only | character-count conflict |
| FQ_7579435685845666841 | 大乾：开局按住女帝强行手术 | 57/57 | 2 | 1.0 | verified_structural_only | CSV55 vs header/parsed57; char-count conflict |
| FQ_7696710325696990233 | 大明，怪力皇孙只想好好种地 | 90/90 | 3 | 1.0 | verified_metadata_report_only | CSV89 vs header/parsed90; char-count conflict |
| FQ_7713899683478768665 | 盛唐：母后，我要做天策上将！ | 55/55 | 4 | 1.0 | verified_structural_only | CSV53 vs header/parsed55 |
| FQ_7713217071084997656 | 让你写温馨故事，你开局皮嫁骨？ | pending | pending | pending | blocked_no_output | agent produced no final artifact |

For books 01, 02 and 04, chapter manifests and chapter cards were fetched and checked: line counts match, all book_id values match, chapter IDs are unique and chapter ranges are continuous. Book03 metadata and distillation report were fetched and internally consistent (90/90, coverage 1.0); chapter-card files were not exposed at the expected path, so it is not promoted beyond metadata/report verification.

No candidate was modified. No semantic result was promoted. All training flags remain false.
