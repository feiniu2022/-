# Batch36 verification (2026-12-30)

- Verification branch: `batch36-verification-20261230`
- Overall status: **partial**
- Training eligible: **0**
- Rule: structural candidates are not promoted; no book is marked `completed`.

## Per-book result

| book_id | title | evidence | coverage | status | training |
|---|---|---|---:|---|---|
| FQ_7697241324147199038 | 转生兔子：我能无限复制自己 | branch has 13 chapter cards, latest commit is chapter 13; no manifest | unknown | partial | false |
| FQ_7704302442103458878 | 年代：和老爹进城，结果他入赘了 | 82/82 manifest and cards; source coverage 1; metadata char conflict | 1.0 | needs_review | false |
| FQ_7716096291180121113 | 一亿到账，我在滇西古镇包茶山 | 70/70 manifest and cards; serial snapshot; missing arc/story/report/auxiliary artifacts | 1.0 | needs_review | false |
| FQ_7712380241708059673 | 年代：每日盲盒，下乡前的一把火 | no batch36-book04 branch/output observed | 0 | partial | false |
| FQ_7712425285085301784 | 重生76，带着四个前妻发家致富 | no batch36-book05 branch/output observed | 0 | partial | false |

## Blocking findings

1. Book01 is still mid-run. Thirteen parser-only cards do not prove full coverage.
2. Book02 has full structural coverage, but semantic review is not run. Cards have null goal/choice/obstacle and confidence 0.
3. Book03 has 70 structural candidate cards but lacks arc/story/metadata/auxiliary artifacts and independent verification.
4. Book04 and book05 have no branches or files, so no claims can be made about parsing or completion.
5. All five remain `training_eligible=false`.

## Next action

Wait for book01/book04/book05 outputs, then rerun this verification. Only after all five have evidence-backed artifacts and independent review can the batch be considered complete.
