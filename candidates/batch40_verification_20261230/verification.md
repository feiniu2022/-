# Batch40 独立核验报告

- 核验分支：`batch40-verification-20261230`
- 基线：`distill-backup-20261229` @ `771be6860278ea695a657a9e7d135ae01a2e543b`
- 核验时间：2026-12-30
- 源仓库：`feiniu2022/fanqie-novel-fulltext`
- 备份仓库：`feiniu2022/-`
- 范围：5个 batch40 书籍分支，独立只读核验
- 结论：源文件 blob SHA 全部匹配；5本均保留 `training_eligible=false`；4本 `needs_review`，1本 `completed_with_metadata_note`，0本可标 plain `completed`。

## 汇总

| book_id | 书名 | branch commit | 章节（声明/解析/处理） | coverage | 重复/缺失 | 标准件 | 状态 | training |
|---|---|---|---:|---:|---|---:|---|---|
| FQ_7367259250789190681 | 我不过作作妖，怎么就成了白月光 | `eb538c2` | 1135/1129/1129 | 0.994714 | 0 / 6 unresolved | 13/13 | needs_review | false |
| FQ_7650314635018521625 | 狐狸精下山，顶级万人迷训狗守则 | `afbd967` | 381/381/381 | 1.000000（unique 0.992126） | 72,293,350 / 74,294,349 | 13/13 | needs_review | false |
| FQ_7663152833243401278 | 我在韩国贵族高中假装财阀二代 | `2d7c2c9` | 183/179/179 | 0.978142 | 0 / 4 unresolved | 13/13 | needs_review | false |
| FQ_6795361988357655565 | 战神奶爸（正文：战神出狱） | `1592cbe` | CSV1237/header30/1236 | 1.000000 | 0 / 0 | 13/13 | completed_with_metadata_note | false |
| FQ_7261923126689139766 | 百鬼末世：我成了最强御鬼师（正文：让你契约鬼，你契约钟馗？） | `7f27d5d` | 1242/1125/1125（unique1111） | 0.905797 | 14 groups / 131 | 13/13（章节卡分4片） | needs_review | false |

## 逐书核验

### 1. FQ_7367259250789190681

- 输出：`books/FQ_7367259250789190681/`
- commit：`eb538c298b8f4896deb6008d353608083229c679`
- source SHA：`3234c8c6bbb855af6c763c0efecf55b9d2b46bf7`，与源仓库回读一致
- 章节清单/卡片：1129/1129，book_id 全部一致
- 阶段卡：38；标准输出 13 项齐全
- 问题：目录/文件头声明1135，解析1129，6个章节标记未决
- 判定：`needs_review`，不可标 `completed`

### 2. FQ_7650314635018521625

- 输出：`books/FQ_7650314635018521625/`
- commit：`afbd9676552cf7926f82a74e4c19b64b7263cc62`
- source SHA：`363dd15629b2350a456b3de3d3afb4199c31bd4c`，与源仓库回读一致
- 章节清单/卡片：381/381，book_id 全部一致；阶段卡13；标准输出13项齐全
- 问题：重复章节号72、293、350；缺失章节号74、294、349；字数声明存在 header/CSV/measured 冲突
- 判定：`needs_review`，不可标 `completed`

### 3. FQ_7663152833243401278

- 输出：`books/FQ_7663152833243401278/`
- commit：`2d7c2c974b4385474ce530f00dce036baf1a3e44`
- source SHA：`e10e5b4021e8533b7b38be2e2ac7493cee49190d`，与源仓库回读一致
- 章节清单/卡片：179/179，book_id 全部一致；阶段卡8；标准输出13项齐全
- 问题：声明183但解析179，缺4个未决章节标记；CSV/header字数与 measured/non-whitespace 不一致；arc记录缺显式book_id字段，但 arc_id 和 chapter_refs 均以本书ID命名空间开头
- 判定：`needs_review`，不可标 `completed`

### 4. FQ_6795361988357655565

- 输出：`books/FQ_6795361988357655565/`
- commit：`1592cbea289a134fb488b7ef7d29eb9541c877bf`
- source SHA：`83d7fe6306e8ec8487f31fb5c461264dd48615be`，与源仓库回读一致
- 章节清单/卡片：1236/1236，book_id 全部一致；阶段卡42；标准输出13项齐全
- 问题：目录书名“战神奶爸”与正文书名“战神出狱”冲突；CSV声明1237、文件头声明30、正文解析1236
- 判定：`completed_with_metadata_note`。按用户允许的书名改名策略继续蒸馏，但保留冲突，不得标 plain `completed` 或进入训练库

### 5. FQ_7261923126689139766

- 输出：`books/FQ_7261923126689139766/`
- commit：`7f27d5de450e6eb4f35158937e52af64e2ec1c35`
- source SHA：`f90f4a5b78360252e98e6db54e0bf34162cc463c`，与源仓库回读一致
- 输出：章节清单1125行，章节卡分4个 JSONL 分片合计1125行；book_id全部一致；阶段卡38；标准输出13项齐全
- 问题：目录书名“百鬼末世：我成了最强御鬼师”与正文“让你契约鬼，你契约钟馗？”冲突；声明1242、解析1125、unique1111；14个重复章节号组；缺失章节号共131个；arc记录缺显式book_id，但ID引用保持本书命名空间
- 判定：`needs_review`，不可标 `completed`

## 独立核验结论

1. 五个分支均真实存在并已读回指定 commit。
2. 五个源文件 SHA 均与 `feiniu2022/fanqie-novel-fulltext` 当前源文件 SHA 匹配。
3. 没有发现跨书 chapter card 引用；所有章节清单/章节卡均通过 book_id 隔离检查。
4. 书03与书05的 arc 记录缺显式 `book_id` 字段，虽 arc_id/chapter_refs 已命名空间隔离，仍作为 schema 问题记录。
5. 无一书满足“无未决元数据/无缺失/无重复/全标准件/已独立语义核验”的正式完成条件。
6. 五本全部保持 `training_eligible=false`、`semantic_verified=false`、`human_approved=false`。

机器可核验明细见同目录 `verification.json`。
