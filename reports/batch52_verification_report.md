# Batch 52 独立核验报告

- 仓库：`feiniu2022/-`
- 核验分支：`batch52-verification-20261230`
- 核验范围：5本书的结构/文件/章节覆盖核验，不修改书籍卡。
- 结论：**结构记录完整度较好，但独立语义核验尚未通过。**

## 总计

| 指标 | 数值 |
|---|---:|
| 书籍 | 5 |
| 章节（manifest） | 1240 |
| 章节卡 | 1240 |
| 核验记录 | 1240 |
| 章节失败 | 0 |
| 章节覆盖率 | 1 |
| 阶段覆盖最低值 | 0.7 |
| 独立语义通过 | 0 |
| 人工批准 | 0 |
| training_eligible | 0 |

**重要：**所有章节核验记录均为 `pending` 或结构占位，不能视为语义核验通过。五本书均不得进入训练库。

## 逐书结果

### FQ_7694943666858642494

- 分支/HEAD：`batch52-book01-20261230` / `dbc8f3d8d126bce4aa25b268b3e5892f372e9c4c`
- 书名：全民列车求生：开局SSS级强化 / 头部：无限电影副本：开局SSS级强化
- Schema：root-jsonl
- 源 SHA：`da383b6c0cc948d9802249d4f8c149c189da8c65`，期望 `da383b6c0cc948d9802249d4f8c149c189da8c65`，匹配：是
- 章节：manifest 175 / cards 175 / verifications 175，覆盖率 1
- 重复章节号：无；缺失章节号：无
- 阶段卡：12，阶段 source_coverage 最低 1
- 核验状态：pending=175
- 15项标准文件：15/15；metadata_audit：存在；metadata_audit source SHA字段：存在
- metadata冲突：title_conflict, character_count_method_conflict
- 独立语义通过：0；人审：0；训练资格：否
- 状态：`needs_review_structural_only`
- 问题：
  - 书名存在文件名/正文头部冲突\n  - 所有章节核验记录为 pending，占位记录不构成语义通过

### FQ_7694956449599867966

- 分支/HEAD：`batch52-book02-20261230` / `5fa33eba2b036b3792e6b22bf75634dc6af509f0`
- 书名：重生1945：我靠空间苟成大佬 / 源题：重生1945：苟在乱世发大财
- Schema：mixed-jsonl-and-directories
- 源 SHA：`58bae4a490792ec72d4d155a1991a01f144a8635`，期望 `58bae4a490792ec72d4d155a1991a01f144a8635`，匹配：是
- 章节：manifest 276 / cards 276 / verifications 276，覆盖率 1
- 重复章节号：无；缺失章节号：无
- 阶段卡：10，阶段 source_coverage 最低 1
- 核验状态：pending=276
- 15项标准文件：15/15；metadata_audit：存在；metadata_audit source SHA字段：缺失
- metadata冲突：title_conflict, character_count_method_conflict
- 独立语义通过：0；人审：0；训练资格：否
- 状态：`needs_review_structural_only`
- 问题：
  - 未发现 arc_cards.jsonl，但 arc_cards/ 目录含10个阶段文件，按目录schema可追溯；metadata_audit未写入source SHA字段\n  - 所有章节核验记录为 pending，占位记录不构成语义通过

### FQ_7695377960701791256

- 分支/HEAD：`batch52-book03-20261230` / `df9c948a4506239280c06589dab319155d4bc1b3`
- 书名：庇护村庄刚致富，村民就想换野神
- Schema：directory-cards
- 源 SHA：`2e81f818e27ec120de3fa8bd6f6ee95f572aa2de`，期望 `2e81f818e27ec120de3fa8bd6f6ee95f572aa2de`，匹配：是
- 章节：manifest 321 / cards 321 / verifications 321，覆盖率 1
- 重复章节号：无；缺失章节号：无
- 阶段卡：11，阶段 source_coverage 最低 0.7
- 核验状态：pending=321
- 15项标准文件：15/15；metadata_audit：存在；metadata_audit source SHA字段：缺失
- metadata冲突：catalog_chapters_318_vs_downloaded_321_vs_parsed_321, character_count_method_conflict
- 独立语义通过：0；人审：0；训练资格：否
- 状态：`needs_review_structural_only`
- 问题：
  - 目录结构已按最新HEAD修正并核验：df9c948a4506239280c06589dab319155d4bc1b3\n  - metadata_audit未写入source SHA字段\n  - ARC_011的source_coverage=0.7，虽引用21章但阶段覆盖字段异常\n  - 所有章节核验记录为 pending，占位记录不构成语义通过

### FQ_7695612105042447384

- 分支/HEAD：`batch52-book04-20261230` / `ef8dec0502a3c06ea2b3476800e9e7a2b8eea40d`
- 书名：大唐：我咸鱼，不代表我弱！懂？ / 源题：满级大佬在大唐和兕子的咸鱼日常
- Schema：root-jsonl
- 源 SHA：`f1d881b9b55f40e10af6434747db4d41f3d08d9a`，期望 `f1d881b9b55f40e10af6434747db4d41f3d08d9a`，匹配：是
- 章节：manifest 246 / cards 246 / verifications 246，覆盖率 1
- 重复章节号：无；缺失章节号：无
- 阶段卡：9，阶段 source_coverage 最低 1
- 核验状态：pending=246
- 15项标准文件：15/15；metadata_audit：存在；metadata_audit source SHA字段：缺失
- metadata冲突：title_conflict, character_count_method_conflict
- 独立语义通过：0；人审：0；训练资格：否
- 状态：`needs_review_structural_only`
- 问题：
  - 书名存在目录标题/正文源标题冲突\n  - metadata_audit未写入source SHA字段\n  - 所有章节核验记录为 pending，占位记录不构成语义通过

### FQ_7696706827848797209

- 分支/HEAD：`batch52-book05-20261230` / `d2a07507eb5ee267ca1c10a6f5e2ab498cc37457`
- 书名：全民自创武学，就我手搓修仙功法 / 源题：自创武功？我脑子里都是玄幻修仙
- Schema：root-jsonl
- 源 SHA：`61e3c7f6f47d2afe9c3931b2e9ed07aebeb51ed9`，期望 `61e3c7f6f47d2afe9c3931b2e9ed07aebeb51ed9`，匹配：是
- 章节：manifest 222 / cards 222 / verifications 222，覆盖率 1
- 重复章节号：无；缺失章节号：无
- 阶段卡：8，阶段 source_coverage 最低 1
- 核验状态：pending=222
- 15项标准文件：15/15；metadata_audit：存在；metadata_audit source SHA字段：存在
- metadata冲突：title_conflict, character_count_method_conflict
- 独立语义通过：0；人审：0；训练资格：否
- 状态：`needs_review_structural_only`
- 问题：
  - 书名存在目录标题/正文源标题冲突\n  - 所有章节核验记录为 pending，占位记录不构成语义通过

## 验收决定

1. 章节清单、章节卡、核验记录的数量和连续编号在五本书均匹配，章节层面 coverage=1.0。
2. 五本书的 source SHA 均与任务期望匹配。
3. 书03使用修正后的 HEAD `df9c948a4506239280c06589dab319155d4bc1b3`，目录结构已按新提交核验。
4. 书02采用 `arc_cards/` 目录schema；书03采用 `chapter_cards/`、`chapter_verifications/`、`arc_cards/` 目录schema。目录schema可追溯，但相关字段异常仍列为 needs_review。
5. 所有语义核验仍是 pending/placeholder，故独立语义通过=0、人工批准=0、training_eligible=0。

