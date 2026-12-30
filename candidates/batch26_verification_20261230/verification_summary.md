# Batch 26 独立结构核验摘要（2026-12-30）

- verification branch: `batch26-verification-20261230`
- verification commit (JSON): `7b8f101d31d5af65b36f4cf504f50b7409e1ecc2`
- mode: independent structural artifact audit
- candidate files were not modified
- all `training_eligible=false`; semantic verification and human approval both 0

## Totals

| metric | value |
|---|---:|
| books | 5 |
| parsed chapters | 520 |
| processed chapters | 520 |
| failed chapters | 0 |
| missing chapter numbers | 0 |
| duplicate chapter IDs | 0 |
| source coverage (chapter level) | 1.0 for all |
| semantic verified chapters | 0 |
| independently verified books | 0 |
| human approved books | 0 |
| training eligible books | 0 |

## Per-book audit

| book_id | title | chapters | arcs | coverage | key result |
|---|---|---:|---:|---:|---|
| FQ_7706821572236938302 | 有丧尸请保持安静 | 136/136 | 7 | 1.0 | Structural only; metadata note; missing full standard artifacts |
| FQ_7706859894795668504 | 每秒全属性加一，这求生不烧心 | 77/77 | 4 | 1.0 chapter-level | **Needs review:** arc coverage fields are 0.259740... / 0.220779..., although refs cover all chapters |
| FQ_7704737371111033918 | 公寓求生：开局一只萝莉少女 | 96/96 | 5 | 1.0 | Structural only; metadata note |
| FQ_7709801853604613144 | 全民求生，怎么才开局我就无敌了 | 125/125 | 5 | 1.0 chapter-level | Needs review: each arc coverage is 0.2; missing character/timeline/foreshadowing/conflict/style artifacts |
| FQ_7690571688550861849 | 合成诡异后，我成了序列之主 | 86/86 | 5 | 1.0 | Needs review: nonstandard `chapter_cards_structural.jsonl` and `phase_cards.json`; no book_manifest/full auxiliary artifacts |

## Metadata conflicts retained

- Book01: CSV chapters 133 vs parsed/header 136; CSV/header/measured character counts differ.
- Book02: CSV chapters 75 vs header/parsed 77; CSV/header/measured/non-whitespace counts differ.
- Book03: TXT header character count differs from CSV/measured source.
- Book04: CSV chapters 122 vs header/parsed 125; character counts differ; serial snapshot.
- Book05: CSV chapters 84 vs parsed 86; character counts differ; serial snapshot.

## Decision

All five remain structural candidates only. No book is `completed` for training, preference promotion, or RAG ingestion. Repair arc coverage and normalize missing/nonstandard artifacts before any later promotion. No candidate cards were overwritten.
