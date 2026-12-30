# Batch 51 verification retry report

- Verification ID: `batch51-verification-retry-20261230`
- Scope: read-only structural/metadata retry after restoring book03 ref
- Book cards modified: **no**
- Global result: **needs_review**
- Semantic independent verification passed: **0 books**
- Human approved: **0 books**
- Training eligible: **0 books**

## Totals

| Metric | Count |
|---|---:|
| Books | 5 |
| Expected/parsed/processed chapters | 868 / 868 / 868 |
| Chapter cards | 868 |
| Chapter verifications | 868 |
| Coverage | 1.0000 |
| Failed chapters | 0 |
| Duplicate chapter numbers | 0 |
| Missing chapter numbers | 0 |
| Traceable arc cards | 33 |

All chapter numbers are contiguous from 1 through N for each book. All five source blob SHAs match the expected source SHA.

## Per-book results

| # | Book | Ch | Manifest | Cards | Verifications | Arcs | Source SHA | Schema/status |
|---:|---|---:|---:|---:|---:|---:|---|---|
| 1 | 港综：每日结算，从太极拳开始 | 147 | 147 | 147 | 147 pending | 10 | match | root JSONL; needs_review |
| 2 | 开局公司出事，我升职加薪 | 243 | 243 | 243 | 243 pending | 0 | match | **arc_cards absent**; needs_review |
| 3 | 恋综摆烂，却被京圈大小姐赖上了 | 162 | 162 | 162 | 162 pending | 6 | match | directory schema; needs_review |
| 4 | 出狱即战神我带十三死囚横扫边境 | 123 | 123 | 123 | 123 pending | 7 | match | directory schema; needs_review |
| 5 | 穿越李元霸：大唐最强皇叔 | 193 | 193 | 193 | 193 pending | 10 | match | directory schema; needs_review |

## Findings

1. Book 01 has the complete 15-file root schema. Metadata has a character-count method conflict.
2. Book 02 has 14/15 root assets: `arc_cards.jsonl` is absent and no traceable arc-card directory was found. Chapter coverage remains 1.0.
3. Book 03 has 13 root files plus traceable `chapter_cards/` (162 files) and `arc_cards/` (6 files). This is a schema difference, not a chapter loss.
4. Book 04 has 12 root files plus traceable `chapter_cards/` (123), `chapter_verifications/` (123), and `arc_cards/` (7). CSV declares 122 while parsed/header show 123.
5. Book 05 has 10 root files plus traceable directories. `arc_manifest.jsonl` contains 10 rows, and `chapter_cards/` contains 193 files. This is a schema difference, not a chapter loss.

All chapter verification records are still `pending`; they are not semantic verification. Do not promote any book to training.

## Branch and files

- Branch: `batch51-verification-retry-20261230`
- JSON: `reports/batch51_verification_retry_report.json`
- JSON commit: `c481a8deec6eea0db34e4eff373c8d981611ba43`
- Markdown commit: pending
