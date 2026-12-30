# Batch30 Verification 2026-12-30

- Verification branch: `batch30-verification-20261230`
- Mode: metadata/source/coverage/schema-only
- Books: 5
- Parsed/processed: 609/609
- Failed: 0
- Physical chapter-number uniques: 606 (Book01 has 3 duplicate extras; missing 37, 38, 69)
- Structural source coverage: 1.0 for all five
- Arc cards: 36
- Metadata conflict records: 10
- Semantic review: 0
- Independent verification: 0
- Human approval: 0
- Training eligible: 0

## Results

| Book | Parsed | Unique nos. | Arcs | Status | Main blocker |
|---|---:|---:|---:|---|---|
| FQ_7708114408697777177 | 105 | 102 | 11 | needs_review | missing 37/38/69, duplicate 33/34/68, missing style_profile |
| FQ_7702049232160558142 | 127 | 127 | 7 | needs_review | missing characters/timeline/foreshadowing/conflicts/style_profile |
| FQ_7698643158439054360 | 142 | 142 | 5 | structural candidate | metadata chapter/char notes; semantic not run |
| FQ_7709214862550764569 | 124 | 124 | 7 | needs_review | card-level source blob SHA absent; missing style_profile |
| FQ_7695873475407268889 | 111 | 111 | 6 | needs_review | title alias; missing auxiliary artifacts |

All outputs remain structural candidates and `training_eligible=false`. See `verification_summary.json` for source blob SHAs, artifact checks, and next actions.
