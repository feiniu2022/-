# Batch43 独立核验报告

- 核验分支：`batch43-verification-20261230`
- 核验时间：2026-12-30
- 仓库：`feiniu2022/-`
- 结论：**completed_with_review_required**
- 规则：源文件 SHA 必须匹配；章节 JSONL 必须可解析且 book_id 不串书；标准文件（含 chapter_verifications.jsonl）缺失则 needs_review；training_eligible 必须为 false。

## 汇总

| 项目 | 数值 |
|---|---:|
| 书籍 | 5 |
| 分支存在 | 5 |
| 源 SHA 匹配 | 5 |
| 物理章节 | 2998 |
| 已处理章节 | 2998 |
| 失败章节 | 0 |
| 唯一章节号 | 2992 |
| 阶段卡 | 102 |
| 章节卡 | 2799 |
| 标准文件齐全 | 3 |
| needs_review | 5 |
| training_eligible=true | 0 |

## 逐书结果

| book_id | 章节（物理/唯一） | 覆盖 | ARC | SHA | 标准文件 | 核验状态 |
|---|---:|---:|---:|---|---:|---|
| FQ_7615608355507145753 | 629/623 | 1.0 / unique 0.990461 | 21 | 匹配 | 15/15 | needs_review：6组重复章节号；629条核验全needs_review |
| FQ_7617874343200050238 | 799/799 | 1.0 | 27 | 匹配 | 15/15 | needs_review：799条核验全为 needs_revision |
| FQ_7623236326292212761 | 573/573 | 1.0 | 20 | 匹配 | 14/15 | needs_review：缺chapter_verifications |
| FQ_7623384483550465049 | 238/238 | 1.0 | 8 | 匹配 | 15/15 | needs_review：238条核验全needs_review；CSV237/header238且标题冲突 |
| FQ_7623581376586976281 | 759/759 | 1.0 | 26 | 匹配 | 14/15 | structural pass pending semantic；缺chapter_verifications |

## 关键问题

1. 书01重复章节号：65、94、162、186、552、553。章节卡物理数量629，唯一章节号623；已补chapter_verifications.jsonl，但629条全部needs_review，不能无条件视为无冲突完成。
2. 书02的 `chapter_verifications.jsonl` 有799条，但 `verification_status=needs_revision` 全部，不得标记 verified。
3. 书03结构覆盖完整，但缺 `book_summary.json` 和 `style_profile.json`。
4. 书04结构覆盖完整，但缺 `book_manifest.json`、`book_summary.json`、`characters.json`、`timeline.json`、`foreshadowing.json`、`conflicts.json`、`style_profile.json`。
5. 书05结构文件齐全，标题别名与字数差异已记录，但尚未做语义/独立章节核验。

## 结论

五本分支均存在，五个源 SHA 均与源仓库匹配，章节 JSONL 均可解析且未发现跨书 book_id。总计2998个物理章节、2992个唯一章节号。所有书均 `training_eligible=false`。本批不可整体晋级正式训练库；应先补齐书03/04标准文件、处理书01重复章节号、修复书02章节核验，再进行独立语义核验和人工批准。

详见同目录 `verification.json`。
