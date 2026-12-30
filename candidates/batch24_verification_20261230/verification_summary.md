# Batch24 verification summary (2026-12-30)

- Verification mode: independent source/artifact audit
- Candidate branches audited: 5
- Semantic verification: not run
- Human approval: none
- training_eligible: **false for all books**

| book_id | title | chapters | cards | arcs | missing/duplicate | source coverage | metadata | status |
|---|---|---:|---:|---:|---|---:|---|---|
| FQ_7710319907816082494 | 开局地摊卖灵偶，女长老绷不住了 | 108/108 | 108 | 4 | 0/0 | 0.998298 (chapter body 1.0) | CSV106 vs parsed108; chars mismatch | verified structural candidate |
| FQ_7701970238081879064 | 洪荒：底层小巫？证大宇宙之主 | 70/70 | 70 | 4 | 0/0 | 1.0 | CSV68 vs parsed70; chars methods differ | verified structural candidate |
| FQ_7701375755824942105 | 开局最弱大帝，但我能每世保送！ | 108/108 | 108 | 6 | 0/0 | 1.0 | CSV106 vs parsed108; chars mismatch | verified structural candidate |
| FQ_7711372107904470078 | 鹊起，豹变，三尺天！ | 73/73 | 73 | 2 | 0/0 | 1.0 | CSV71 vs parsed73; chars mismatch; serial snapshot | verified structural candidate |
| FQ_7706181882047630398 | 洪荒：三清法则证道，鸿钧他慌了 | 124/124 | 124 | 13 | 0/0 | 1.0 | CSV121 vs parsed124; chars mismatch | verified structural candidate |

## Totals

- Physical/unique/processed chapters: **483/483/483**
- Failed chapters: **0**
- Missing/duplicate chapters: **0/0**
- Arc cards: **29**
- Artifact audits passed: **5/5**
- Semantic verified: **0**
- Human approved: **0**
- Training eligible: **0**

All chapter cards were checked for contiguous numbering, matching book_id, consistent source blob SHA, and valid offsets. Candidate cards are structural indexes only; semantic fields remain unverified. Rights remain source_license_requires_review. book_manifest.json is absent on candidate branches book01–book04 and is recorded in JSON notes for a later compliance pass.
