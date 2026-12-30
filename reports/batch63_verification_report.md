# Batch 63 独立核验报告

- 批次：batch63-20261230
- 分支：batch63-verification-20261230
- 结论：**partial_blocked**
- 模式：只读文件、元数据、章节覆盖核验；未运行语义蒸馏。

## 总计

| 指标 | 数值 |
|---|---:|
| 申报章节总数 | 435 |
| 实际章节清单条目 | 347 |
| 实际章节卡条目 | 347 |
| 缺失产物对应章节 | 88 |
| 报告失败章节 | 0 |
| 独立语义核验 | 0 |
| 人工批准 | 0 |
| training_eligible | 0 |

关键阻塞：book03 只有 reports/FQ_7712743620821928984_distillation_report.md，没有书目录、章节清单、章节卡或核验文件。因此不能按 88 章计入实际覆盖，实际产物覆盖率为 347/435 = 79.77%。

## 分书结果

| book_id | 申报/实际卡 | 覆盖 | 状态 | 阻塞/冲突 |
|---|---:|---:|---|---|
| FQ_7711963386774309912 | 107/107 | 1.0 | needs_review | 重复45；缺21、47；无独立核验文件 |
| FQ_7708581715547016254 | 92/92 | 1.0 | completed_with_metadata_note | CSV 88 vs 实际92；92条核验仍pending |
| FQ_7712743620821928984 | 88/0 | — | blocked_no_book_artifacts | 仅外部报告；缺编号82；CSV85 vs 申报88 |
| FQ_7695401568027298878 | 93/93 | 1.0 | completed_with_metadata_note | CSV90 vs 实际93；93条核验均needs_revision |
| FQ_7715086787089026073 | 55/55 | 1.0 | pending_verification | CSV53 vs 实际55；55条核验仍pending；连载快照 |

## 结论

这五本均保持 semantic_independent=false、human_approved=false、training_eligible=false。本报告不把结构占位卡当作训练数据，也不把模型调用或章节计数当作语义质量证明。

## 下一步

1. 补齐 book03 的 14 个标准文件和 88 个章节卡后重新核验。
2. 为 book01 补 chapter_verifications.jsonl、style_profile.json、README.md。
3. 对 book02/book04/book05 运行独立语义核验，保持源 SHA 与 book_id 绑定。
4. 在以上问题解决前，不将 batch63 标记为 fully verified 或 training-ready。
