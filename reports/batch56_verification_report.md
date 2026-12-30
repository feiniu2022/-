# Batch 56 independent verification report
- Batch: `batch56-20261230`
- Verification branch: `batch56-verification-20261230`
- Status: **needs_review_structural_only**
- Scope: read-only artifact/count/source-SHA verification; no book cards modified.
## Totals
- Books: 5
- Expected chapters: 789
- Processed chapters: 789
- Processing coverage: 1
- Manifest/card/verification records: 789/789/789
- Failed chapters: 0
- Unique chapter-number coverage: 0.9987325728770595
- Source SHA matches: 5/5
- Verification records pending: 789
- Semantic independent passed: 0
- Human approved: 0
- Training eligible: 0
## Per-book
### FQ_7704292393465433150
- Branch/HEAD: `batch56-book01-20261230` / `d0a67a7b212ebdc9d3f65b2d251218ce437f28f3`
- Artifact root: `books/FQ_7704292393465433150` (standard)
- Standard files: 15/15; arc cards: 8
- Chapters: expected 231; processed 231; manifest/cards/verifications 231/231/231
- Coverage: processing 1; unique chapter numbers 1
- Failed: 0; source SHA match: true
- Verification: pending 231; semantic independent 0; human approved 0; training eligible false
- Status: **needs_review**
- Issues: metadata_conflicts_present
### FQ_7706470348379655230
- Branch/HEAD: `batch56-book02-20261230` / `3048107a73f04f5728aebca0892b6d9293d36704`
- Artifact root: `books/FQ_7706470348379655230` (standard)
- Standard files: 15/15; arc cards: 5
- Chapters: expected 128; processed 128; manifest/cards/verifications 128/128/128
- Coverage: processing 1; unique chapter numbers 1
- Failed: 0; source SHA match: true
- Verification: pending 128; semantic independent 0; human approved 0; training eligible false
- Status: **needs_review**
- Issues: metadata_conflicts_present
### FQ_7710284129199213630
- Branch/HEAD: `batch56-book03-20261230` / `f3b1e4193a28e4b3d4288c6a7a9af9b9ba996a52`
- Artifact root: `distillation_workspace/books/FQ_7710284129199213630` (path_schema_mismatch)
- Standard files: 15/15; arc cards: 5
- Chapters: expected 133; processed 133; manifest/cards/verifications 133/133/133
- Coverage: processing 1; unique chapter numbers 1
- Failed: 0; source SHA match: true
- Verification: pending 133; semantic independent 0; human approved 0; training eligible false
- Status: **needs_review**
- Issues: artifact_root_path_mismatch
### FQ_7710825694372039704
- Branch/HEAD: `batch56-book04-20261230` / `8d884bd013c3d3408c79804c9b0154d4edfb9539`
- Artifact root: `books/FQ_7710825694372039704` (standard)
- Standard files: 15/15; arc cards: 7
- Chapters: expected 194; processed 194; manifest/cards/verifications 194/194/194
- Coverage: processing 1; unique chapter numbers 1
- Failed: 0; source SHA match: true
- Verification: pending 194; semantic independent 0; human approved 0; training eligible false
- Status: **structural_complete_pending_semantic**
- Issues: none
### FQ_7712018985520204825
- Branch/HEAD: `batch56-book05-20261230` / `43dd05108273e9f4e5e676080085520874bdcb54`
- Artifact root: `books/FQ_7712018985520204825` (standard)
- Standard files: 15/15; arc cards: 6
- Chapters: expected 103; processed 103; manifest/cards/verifications 103/103/103
- Coverage: processing 1; unique chapter numbers 0.9902912621359223
- Failed: 0; source SHA match: true
- Verification: pending 103; semantic independent 0; human approved 0; training eligible false
- Status: **needs_review_chapter_numbering**
- Issues: chapter_manifest_coverage_issue; chapter_cards_coverage_issue; manifest_duplicate_or_gap; cards_duplicate_or_gap; metadata_conflicts_present
- Missing chapter numbers: 5
- Duplicate chapter numbers: 80
## Blocking items
1. All 789 chapter verification records are `pending`; no semantic verification or human approval has occurred.
2. Book05 has missing chapter 5 and duplicate chapter 80; retained as `needs_review` without synthesis.
3. Book03 uses `distillation_workspace/books/...` instead of standard `books/...` artifact root; content is present but schema path needs review.
4. Book01 and Book02 carry metadata conflicts; not eligible for training promotion.
