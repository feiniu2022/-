# Batch 35 verification (2026-12-30)

- Branch: `batch35-verification-20261230`
- Scope: source SHA, chapter coverage, missing/duplicate chapter numbers, artifact schema, book_id isolation, metadata conflicts.
- Result: **5/5 structural candidates pass coverage**; 484/484 chapters indexed and processed; 22 arcs; 0 failed, 0 missing, 0 duplicate; coverage 1.0.
- Semantic verification: not run/pending. **training_eligible=false for all five.**

| # | book_id | title | chapters | arcs | metadata | status |
|---|---|---|---:|---:|---|---|
| 1 | FQ_7708110465640959000 | 西幻：被异族大姐姐宠坏的领主 | 96/96 | 4 | CSV93 vs parsed96; chars conflict | completed_with_metadata_note_structural_only |
| 2 | FQ_7715800466243718206 | 开局押送魔女，走一里涨一年修为 | 111/111 | 6 | header chars conflict | completed_with_metadata_note |
| 3 | FQ_7714046288341240856 | 西幻领主：我的预知情报每天刷新 | 74/74 | 4 | CSV72 vs parsed74; chars conflict | completed_with_metadata_note |
| 4 | FQ_7710482051140422681 | 我穿越就是来当皇帝的！！ | 128/128 | 5 | chars conflict | completed_with_metadata_note_structural_only |
| 5 | FQ_7713221071826078745 | 巫师世界：荒淫贵族熟练度无限肝 | 75/75 | 3 | header chars conflict | completed_with_metadata_note |

All required structural artifacts exist under `books/{book_id}/`; chapter cards and arc references are book_id isolated. Full machine-readable details are in `verification_summary.json`.