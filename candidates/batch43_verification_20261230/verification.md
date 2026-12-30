# Batch43 独立核验最终报告

- 核验分支：`batch43-verification-20261230`
- 核验时间：2026-12-30
- 仓库：`feiniu2022/-`
- 结论：**completed_structural_audit_with_semantic_pending**
- 最终分支 HEAD：书01 `75f0102b9fb64911124713d23025b104e4792188`；书02 `628ffdd6adc9c26033e4abe01cac56104ecd249b`；书03 `b1597da022670c6096b4a55b68fc5cf634186026`；书04 `963821bb508c9a0a7ea75192881a4f489355e1a3`；书05 `7b77f31d29f125b111ce8db7b73dfd291556e140`
- 规则：源文件 SHA 必须匹配；章节 JSONL 必须可解析且 book_id 不串书；15件标准文件（含 `chapter_verifications.jsonl`）必须存在；`training_eligible` 必须为 false。

## 汇总

| 项目 | 数值 |
|---|---:|
| 书籍 | 5 |
| 分支存在 | 5 |
| 标准文件齐全 | 5/5 |
| 源 SHA 匹配 | 5/5 |
| 物理章节 | 2998 |
| 已处理章节 | 2998 |
| 失败章节 | 0 |
| 唯一章节号 | 2992 |
| 阶段卡 | 102 |
| 章节卡 | 2998 |
| 结构需要复核 | 4 |
| 结构通过待语义核验 | 1 |
| 独立语义核验通过 | 0 |
| training_eligible=true | 0 |

## 逐书结果

| book_id | 章节（物理/唯一） | 覆盖 | ARC | 源SHA | 标准文件 | 核验账本 | 最终状态 |
|---|---:|---:|---:|---|---:|---|---|
| FQ_7615608355507145753 | 629/623 | 1.0 / unique 0.990461 | 21 | 匹配 | 15/15 | 629×needs_review | needs_review：6组重复章节号 |
| FQ_7617874343200050238 | 799/799 | 1.0 | 27 | 匹配 | 15/15 | 799×needs_revision | needs_review：标题冲突 |
| FQ_7623236326292212761 | 573/573 | 1.0 | 20 | 匹配 | 15/15 | 573×needs_review | needs_review：标题冲突 |
| FQ_7623384483550465049 | 238/238 | 1.0 | 8 | 匹配 | 15/15 | 238×needs_review | needs_review：标题冲突、CSV237/header238 |
| FQ_7623581376586976281 | 759/759 | 1.0 | 26 | 匹配 | 15/15 | 759×verified_structural_index | structural_verified_pending_semantic |

## 关键核验结论

1. 五个源文件 SHA 均已从 `feiniu2022/fanqie-novel-fulltext/main` 回读，并与各自 `book_manifest.json` 一致。
2. 五个书籍目录均包含15件标准文件：`book_manifest.json`、`metadata_audit.json`、`chapter_manifest.jsonl`、`chapter_cards.jsonl`、`chapter_verifications.jsonl`、`arc_cards.json`、`story_dna.json`、`book_summary.json`、`characters.json`、`timeline.json`、`foreshadowing.json`、`conflicts.json`、`style_profile.json`、`distillation_report.json`、`README.md`。
3. 所有章节清单/章节卡/核验账本均为有效 JSONL，book_id 未发生跨书污染。
4. 书01存在章节号65、94、162、186、552、553各重复一次，物理629章、唯一章节号623；629条核验全部 needs_review。
5. 书02章节结构覆盖799/799，但799条核验全部 needs_revision。
6. 书03章节结构覆盖573/573，但573条核验全部 needs_review。
7. 书04章节结构覆盖238/238，但238条核验全部 needs_review；CSV声明237、正文解析238。
8. 书05章节结构覆盖759/759，759条为 verified_structural_index；仍 semantic_status=not_run，不能等同于独立语义验证或人工批准。
9. 五本书均 `training_eligible=false`。本批没有任何一本可以进入正式训练库。

## 结论

本批已达到**结构文件完整、源SHA可追溯、章节覆盖可核验**，但未达到“独立语义验证 + 人工批准”的训练准入标准。应保留当前分支和全部 needs_review/needs_revision 记录，不得将结构核验结果冒充写作质量提升或训练完成。
