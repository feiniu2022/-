# Batch 53 独立结构核验报告

- 批次：batch53
- 核验分支：`batch53-verification-20261230`
- 核验模式：只读独立结构审计，未修改书籍卡
- 结论：**needs_review_structural_only**

## 汇总

| 指标 | 数值 |
|---|---:|
| 书籍数 | 5 |
| 预期章节 | 1006 |
| manifest章节 | 1006 |
| 章节卡 | 1006 |
| 核验记录 | 1006 |
| 阶段卡 | 78 |
| 章节覆盖率 | 1 |
| 失败章节 | 0 |
| 缺失章节号 | 0 |
| 重复章节号 | 0 |
| 源SHA匹配 | 5/5 |
| 标准文件 | 75/75 |
| 独立语义核验通过 | 0 |
| 人工批准 | 0 |
| 可进入训练 | 0 |

## 分书结果

| book_id | 书名 | 章节 | cards | verifications | arcs | coverage | SHA | 状态 |
|---|---|---:|---:|---:|---:|---:|---|---|
| FQ_7697291286692252697 | 中奖一个亿，我回县城享受人生！ | 180 | 180 | 180 | 18 | 1.0 | match | needs_review_structural_only |
| FQ_7697566047599086654 | 崩铁：寰宇最坚定命途行者 | 211 | 211 | 211 | 22 | 1.0 | match | needs_review_structural_only |
| FQ_7697667630110362686 | 穿越乱世，每天刷新十精兵！ | 196 | 196 | 196 | 7 | 1.0 | match | needs_review_structural_only |
| FQ_7697833578637298712 | 全民求生：我，虫母？生崽崽？ | 188 | 188 | 188 | 7 | 1.0 | match | needs_review_structural_only |
| FQ_7698098514349280280 | 法医开局，验尸发现女明星男儿身 | 231 | 231 | 231 | 24 | 1.0 | match | needs_review_structural_only |

## 元数据冲突与阻塞

### FQ_7697291286692252697 中奖一个亿，我回县城享受人生！
- catalog_chapter_count_outdated: CSV 179 vs header/parsed 180
- character_count_method_conflict: declared 373253 vs measured 459622
- 阻塞：chapter_verifications all pending
- 阻塞：metadata count/character conflict

### FQ_7697566047599086654 崩铁：寰宇最坚定命途行者
- catalog_chapter_count_outdated: CSV 208 vs downloaded/header/parsed 211
- 阻塞：chapter_verifications all pending
- 阻塞：metadata count conflict

### FQ_7697667630110362686 穿越乱世，每天刷新十精兵！
- title_conflict: catalog 《穿越乱世，每天刷新十精兵！》 vs source 《乱世？跟我的十万背嵬军说去吧》
- 阻塞：chapter_verifications all pending
- 阻塞：title identity conflict

### FQ_7697833578637298712 全民求生：我，虫母？生崽崽？
- catalog_chapter_count_outdated: CSV 186 vs header/parsed 188
- character_count_method_conflict: declared 417558 vs measured 508014
- 阻塞：chapter_verifications all pending
- 阻塞：metadata count/character conflict

### FQ_7698098514349280280 法医开局，验尸发现女明星男儿身
- title_conflict: catalog 《法医开局，验尸发现女明星男儿身》 vs source 《病理学博士，开局验出惊天大案》
- catalog_chapter_count_outdated: CSV 228 vs header/parsed 231
- 阻塞：chapter_verifications all pending
- 阻塞：title identity conflict
- 阻塞：metadata count conflict
- 阻塞：source license requires review

## 核验结论

- All 1006 chapter_verifications are pending; no independent semantic verification was executed in this read-only audit.
- Every book has at least one metadata conflict; book03 and book05 have catalog/source title conflicts.
- No book is eligible for training or promotion; semantic independent verification and human approval remain zero.
- Book05 metadata audit additionally marks source license as requiring review.

Structural artifacts are traceable and complete for all five books: 1006/1006 manifests, cards, and verification records; all chapter numbers are unique and contiguous; all source SHA values match expected. This does not constitute semantic verification or training readiness.

所有书籍均保留结构候选状态；在独立语义核验与人工批准完成前，不得进入 WritingOS-Agent 正式训练/偏好库。
