# Batch 62 Verification Report

- Batch: batch62-20261230
- Policy: structural artifacts only; no semantic or human approval
- Books: 5
- Physical chapters: 491
- Failed chapters: 0
- Required artifact sets: 5/5
- Source SHA matches: 5/5
- All chapter verification records pending: yes
- Semantic/independent verification: 0
- Human approval: 0
- Training eligible: 0

## Results

| Book | Parsed/processed | Cards | Verifications | Arcs | Coverage | Metadata | Result |
|---|---:|---:|---:|---:|---:|---|---|
| FQ_7697876616944290878 逆徒！我才不要成为你的小娇妻 | 93/93 | 93 | 93 | 4 | 1.0 | CSV91 vs parsed93; char-count conflict | verified_artifact |
| FQ_7648467671373057048 妖狐书生：从进京赶考开始 | 134/134 | 134 | 134 | 5 | 1.0 | CSV133 vs parsed134; char-count conflict | verified_artifact |
| FQ_7712801782883175448 入赘第一天，混沌种青莲 | 114/114 | 114 | 114 | 4 | 1.0 | none | needs_review_artifact (partial) |
| FQ_7714353665435241497 年代：一秒钟一美元，美利坚神豪 | 84/84 | 84 | 84 | 3 | 1.0 | char-count conflict | needs_review_artifact |
| FQ_7713615269578427416 年代：刚穿越，知青媳妇就回了城 | 66/66 | 66 | 66 | 3 | 1.0 physical | duplicate 62/63; missing 65/66; CSV63 vs parsed66 | needs_review_artifact |

## Blocking notes

- Book05's physical chapter artifacts are complete, but the chapter-number sequence is not: 62 and 63 each occur twice, while 65 and 66 are absent. Do not infer or synthesize missing content.
- Book01, Book02, and Book04 have character-count metadata conflicts; preserve declared, measured, and non-whitespace counts separately.
- Book03 remains a structural partial pending semantic verification.
- No book is eligible for training.