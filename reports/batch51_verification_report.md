# Batch 51 structural verification report

- Batch: `batch51-20261230`
- Verification branch: `batch51-verification-20261230`
- Scope: read-only structural verification; source cards were not modified.
- Important: all chapter verification records in the inspected branches are `pending`; this is not independent semantic verification.
- `training_eligible=false` for all five books. Semantic independent verified: 0. Human approved: 0.

## Summary

| Metric | Value |
|---|---:|
| Books in batch | 5 |
| Expected chapters | 868 |
| Manifest/processed chapters present | 706 |
| Chapter cards present | 706 |
| Chapter verification records present | 706 |
| Overall artifact coverage | 706/868 = 0.812 |
| Missing target-book artifacts | 1 |
| Schema-review books | 2 |
| Semantic independent verified chapters | 0 |
| Human approved chapters | 0 |
| Training-eligible books | 0 |

## Per-book results

| # | Book | Expected | Manifest | Cards | Verifications | Coverage | Source SHA | Status |
|---|---|---:|---:|---:|---:|---:|---|---|
| 1 | 港综：每日结算，从太极拳开始 | 147 | 147 | 147 | 147 pending | 1.0 | match | structural_pass_needs_semantic_review |
| 2 | 开局公司出事，我升职加薪 | 243 | 243 | 243 | 243 pending | 1.0 | match | structural_pass_needs_semantic_review |
| 3 | 恋综摆烂，却被京圈大小姐赖上了 | 162 | 0 | 0 | 0 | 0 | unavailable | failed_missing_artifacts |
| 4 | 出狱即战神我带十三死囚横扫边境 | 123 | 123 | 123 per-chapter files | 123 per-chapter files pending | 1.0 | match | needs_review_artifact_schema |
| 5 | 穿越李元霸：大唐最强皇叔 | 193 | 193 | 193 per-chapter files | 193 pending | 1.0 | match | needs_review_artifact_schema |

## Detailed issues

### Book 01: FQ_7693031409086123032

- Branch HEAD matches supplied commit: `e12c2e6a3284d44d918284bba484868632779b45`.
- Source SHA matches: `e9bc5a459d741dc70675791ad188727baf3ae0cb`.
- Root schema has all 15 standard files.
- Chapter numbers are 1..147, with no missing or duplicate numbers.
- Metadata conflict: `character_count_method_conflict`.
- All 147 verification records are `pending`.

### Book 02: FQ_7693095249815538750

- Actual branch HEAD is `6d8bacd8ecc9d306c3dcf1e1f4c2565799636c0e`. The supplied expected HEAD was 39 characters (`...c0`), so it cannot match a full Git SHA.
- Source SHA matches: `24502cca80816315b2d86ec2aa4be7d5a66f39c7`.
- Root schema has all 15 standard files.
- Chapter numbers are 1..243, with no missing or duplicate numbers.
- Metadata conflicts: `title_conflict`, `catalog_chapter_count_outdated`, `character_count_method_conflict`.
- All 243 verification records are `pending`.

### Book 03: FQ_7693938460234632216

- Target directory `books/FQ_7693938460234632216/` is absent on `batch51-book03-20261230`.
- Actual branch HEAD is `d1d7ce0d0e99429feeb778f5ce64590600750eeb`, not the supplied `3ddd300d5d7d127df0b89253468589f2e966e448`.
- The branch `books/` listing contains other book IDs but not the target.
- No manifest, chapter manifest, chapter cards, verifications, metadata audit, or book-level artifacts can be verified.
- This book must remain failed/blocked and must not be counted as distilled.

### Book 04: FQ_7693955238708923417

- Branch HEAD matches: `ce72e55fb2550ab6230bbd08064942004962a7e3`.
- Source SHA matches: `ca7792ad36abcb09b27045cc721fcdecfef964c7`.
- Root has 15 standard conceptual files. Chapter cards and verifications are directories containing 123 files each; root `chapter_cards.jsonl` and `chapter_verifications.jsonl` are absent.
- Arc directory contains 7 arc files.
- Chapter numbers are 1..123, no missing or duplicates.
- Metadata conflicts: `catalog_chapter_count_outdated`, `character_count_method_conflict`.
- All 123 verification records are `pending`.

### Book 05: FQ_7694476687941061694

- Branch HEAD matches: `9fc843e0ea52881b7e8aea8ad945245817dd00dd`.
- Source SHA matches: `ae9e356994c0668ba12fb6793db1ccd61b3521e1`.
- Root has 16 files, including `source_index.json`. Chapter cards are a 193-file directory; chapter verifications are a 193-line root JSONL; arc directory contains a 10-line `arc_manifest.jsonl`. This is a mixed schema rather than the standard root JSONL layout.
- Chapter numbers are 1..193, no missing or duplicates.
- All 193 verification records are `pending`.

## Decision

No book is independently semantically verified or human approved. Do not promote any of these records to the training library. Book 03 requires branch/artifact recovery. Books 04 and 05 require schema normalization or an explicit acceptance of the per-chapter directory schema before backup indexing.
