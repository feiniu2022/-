# Batch46 独立结构核验报告

- 核验分支：`batch46-verification-20261230`
- 核验范围：结构/文件/来源引用/隔离；未调用语义模型，未进行人工审批
- 训练晋级：**0本**
- 重要限制：结构索引不等于语义蒸馏，不代表写作质量提升

## 汇总

| 指标 | 数值 |
|---|---:|
| 提交书籍 | 5 |
| 物理章节记录 | 1,428 |
| 唯一章节号 | 1,426 |
| 已处理章节 | 1,428 |
| 失败章节 | 0 |
| 章节覆盖率 | 100% |
| 阶段卡 | 50 |
| 元数据备注 | 5本 |
| 源引用不完整 | 3本（01/02/03） |
| 缺少标准文件 | 1本（03缺book_summary.json） |
| training_eligible | 0 |

## 书籍结果

| book_id | 章节 | 覆盖 | 文件 | 源SHA章级引用 | 状态 | 关键问题 |
|---|---:|---:|---:|---|---|---|
| FQ_7663827077837098008 | 297/297 | 1.0 | 15/15 | 不完整：chapter_manifest 297行均缺SHA | source_linkage_incomplete | 书名别名；字数声明747150/实测864444 |
| FQ_7671579218727160857 | 288/288 | 1.0 | 15/15 | 不完整：chapter_manifest 288行均缺SHA | source_linkage_incomplete | 书名别名；字数声明605415/实测705983 |
| FQ_7672668545297157144 | 206/206 | 1.0 | 14/15 | 不完整：三类章节文件均缺SHA | source_linkage_incomplete | 缺book_summary.json；仅结构索引 |
| FQ_7673521851523419198 | 275/275 | 1.0 | 15/15 | 完整 | verified_structural_metadata_note | 书名别名待确认；275章均needs_review（语义未跑） |
| FQ_7674539206546312254 | 362/362 | 1.0 | 16/15（含chunk） | 完整 | verified_structural_metadata_note | 物理362/唯一360；重复48、252；缺211；不修补 |

## 逐项结论

1. 所有5本的 book_id 均保持隔离，未发现跨书混入。
2. 所有已提交书籍均为 `training_eligible=false`，不得进入正式训练或偏好库。
3. 01/02 的 chapter_manifest 没有逐章 source_blob_sha；虽然 chapter_cards/verifications带有SHA，仍不能声称全文件源SHA已核验。
4. 03 的 chapter_manifest、chapter_cards、chapter_verifications均缺source_blob_sha，且缺少book_summary.json，需补件。
5. 04 的章节边界、卡片和核验文件均有匹配的源SHA，但核验仍是needs_review，不能当语义通过。
6. 05 的重复/缺失章节号被保留，未自动补写；362条物理记录、360个唯一编号，符合“不篡改原始结构”的要求。
7. 这批结果只能称为结构候选/结构核验，不能称为模型训练完成或语义蒸馏完成。

## 后续唯一动作

补齐01/02/03章级源SHA与03的book_summary.json，重新运行本报告；之后才考虑语义核验。不得把本批候选直接升级为训练数据。

详细机器可读结果：`candidates/batch46_verification_20261230/verification.json`
