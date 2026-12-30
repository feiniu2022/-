# Batch36 verification (2026-12-30)

- Verification branch: `batch36-verification-20261230`
- Overall status: **partial**
- Training eligible books: **0**
- Successful structural chapter cards: **351**
- Physical chapter-card lines: **359**
- Failed chapter placeholders: **8**
- Rule: structural candidates are not promoted; no book is marked `completed`.

## Per-book result

| book_id | title | evidence | successful cards | physical lines | coverage | status | training |
|---|---|---|---:|---:|---:|---|---|
| FQ_7697241324147199038 | 转生兔子：我能无限复制自己 | only 13 parser-only cards; no manifest or full-coverage proof | 13 | 13 | unknown | needs_review | false |
| FQ_7704302442103458878 | 年代：和老爹进城，结果他入赘了 | 82/82 manifests and cards; metadata char conflict; semantic review absent | 82 | 82 | 1.0 | needs_review | false |
| FQ_7716096291180121113 | 一亿到账，我在滇西古镇包茶山 | 70/70 structural cards; auxiliary/story artifacts and independent verification absent | 70 | 70 | 1.0 | needs_review | false |
| FQ_7712380241708059673 | 年代：每日盲盒，下乡前的一把火 | 70/70 cards and 3 stages; CSV says 68 vs parsed/header 70; semantic review absent | 70 | 70 | 1.0 | needs_review | false |
| FQ_7712425285085301784 | 重生76，带着四个前妻发家致富 | 124 physical lines: 116 successful cards + 8 failed placeholders for chapters 1–8 | 116 | 124 | 0.93548 | needs_review | false |

## Blocking findings

1. Book01 has only 13 parser-only cards, so full source coverage is unproven.
2. Book02 has full structural coverage, but semantic review is not run; cards have null goal/choice/obstacle and confidence 0.
3. Book03 has 70 structural candidate cards but lacks auxiliary artifacts and independent verification.
4. Book04 has 70/70 structural cards, but metadata conflicts (CSV chapter count and character-count method) remain and semantic verification is absent.
5. Book05 has eight source-failed chapters. Failed placeholders do not count as successful structural cards; source coverage is 116/124.
6. All five remain `training_eligible=false`; no structural candidate is a promoted training sample.

## Next action

Keep all five in `needs_review`. Repair or review book01's incomplete run and book05 chapters 1–8, then run independent semantic verification. Do not promote any book to training without human approval.
