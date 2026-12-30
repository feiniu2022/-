# Batch 25 verification summary (2026-12-30)

- Verification branch: `batch25-verification-20261230`
- Source repository: `feiniu2022/fanqie-novel-fulltext`
- Candidate mutation: none
- Scope: structural/source audit only; semantic review, independent approval, and human approval were not run.
- Training eligible: **0/5** (all `training_eligible=false`)

## Totals

| metric | value |
|---|---:|
| books | 5 |
| parsed chapters | 456 |
| processed chapters | 456 |
| failed chapters | 0 |
| chapter cards | 456 |
| arc cards | 23 |
| source coverage | 1 |
| metadata-conflict books | 5 |
| complete required artifact sets | 3 |
| incomplete required artifact sets | 2 |
| independent verified chapters | 0 |
| human-approved books | 0 |

## Per-book audit

| book_id | title | parsed/processed | manifest/cards | arcs | missing/duplicate | artifact audit | status |
|---|---|---:|---:|---:|---|---|---|
| FQ_7710929813799701529 | 白眉大侠后传之徐麟出世 | 92/92 | 92/92 | 5 | 0/0 | pass | completed_with_metadata_note_structural_only |
| FQ_7704929910019591192 | 我在病娇重女修仙界杀出重围 | 124/124 | 124/124 | 7 | 0/0 | incomplete (missing characters.json, timeline.json, foreshadowing.json, conflicts.json) | needs_review_artifacts_structural_only |
| FQ_7712014296347069464 | 洪荒：截教首徒，先天紫霄雷体 | 80/80 | 80/80 | 4 | 0/0 | incomplete (missing characters.json, timeline.json, foreshadowing.json, conflicts.json) | needs_review_artifacts_structural_only |
| FQ_7693444730318752792 | 抢我青梅？我，第一世家少主 | 84/84 | 84/84 | 3 | 0/0 | pass | completed_with_metadata_note_structural_only |
| FQ_7710735295376804926 | 靖哥哥对不起襄阳不能没有吕大人 | 76/76 | 76/76 | 4 | 0/0 | pass | completed_with_metadata_note_structural_only |

## Findings

- All five books have matching manifest/card counts, continuous unique chapter numbers, no failed chapters, no cross-book `book_id`, and no source SHA mismatch.
- Every book has metadata conflicts (CSV/header chapter totals and/or character-count methods); these are preserved, not normalized away.
- Books 02 and 03 lack `characters.json`, `timeline.json`, `foreshadowing.json`, and `conflicts.json`; they remain `needs_review_artifacts_structural_only`.
- No semantic model review was run. Structural cards are not training data. No final ending is inferred for serial snapshots.
