# Batch 60 verification report

- Branch: `batch60-verification-20261230`
- Method: read-only verification of five source branches; book cards were not modified.
- Total chapters expected: **1066**; manifest/card/verification records: **1066/1066/1066**.
- Coverage by manifest count: **100.00%**.
- Failed chapters reported: **0**.
- Verification statuses: pending=1066.
- Independent semantic verification: **0**; human approved: **0**; training eligible: **0**.

| book_id | chapters | records M/C/V | arcs | source SHA | duplicate/missing | path | result |
|---|---:|---:|---:|---|---|---|---|
| FQ_7670379661888588825 | 319 | 319/319/319 | 11 | match | none | standard | needs_review |
| FQ_7690984351009360920 | 177 | 177/177/177 | 6 | match | dup 140 / miss 141 | standard | needs_review |
| FQ_7646451234378877976 | 355 | 355/355/355 | 12 | match | none | standard | needs_review |
| FQ_7682352528746368025 | 81 | 81/81/81 | 3 | match | none | needs_review | needs_review |
| FQ_7696750065125182526 | 134 | 134/134/134 | 5 | match | none | needs_review | needs_review |

## Blockers
- **FQ_7670379661888588825**: verification_pending_or_placeholder
- **FQ_7690984351009360920**: duplicate_chapter_numbers, missing_chapter_numbers, verification_pending_or_placeholder
- **FQ_7646451234378877976**: verification_pending_or_placeholder
- **FQ_7682352528746368025**: verification_pending_or_placeholder, nonstandard_output_path
- **FQ_7696750065125182526**: verification_pending_or_placeholder, nonstandard_output_path

## Notes
- `chapter_coverage` is based on manifest/card/verification record counts against the declared batch expectations.
- `arc_cards.source_coverage` is treated as a per-arc share when it is fractional; it is not used as a completeness failure by itself.

## Policy
- All chapter verification records are `pending`; this report does not promote any book.
- All five books remain `training_eligible=false`.
- Book 04 and Book 05 use nonstandard roots and remain `needs_review`.
- This report records structural integrity only; it is not a claim about writing quality.