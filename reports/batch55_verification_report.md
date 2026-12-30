# Batch55 独立核验报告

- 核验分支：`batch55-verification-20261230`
- 核验范围：5 本书的 manifest、章节清单、章节卡、核验记录、阶段卡和 metadata audit
- 核验原则：只读核验，不修改任何书籍卡
- 时间：2026-12-30

## 汇总

| 指标 | 结果 |
|---|---:|
| 书籍 | 5 |
| 章节总数 | 824 |
| 章节清单记录 | 824 |
| 章节卡记录 | 824 |
| 核验记录 | 824 |
| 已处理章节 | 824 |
| 失败章节 | 0 |
| 章节覆盖率 | 100% |
| 缺失章节号 | 0 |
| 重复章节号 | 0 |
| 阶段卡记录 | 30（书03为6） |
| 独立语义核验通过 | 0 |
| 人工批准 | 0 |
| training_eligible | 0 |

## 书籍结果

| book_id | 书名 | 章节 | 卡/核验 | 阶段卡 | 覆盖 | 结构状态 | 主要阻塞 |
|---|---|---:|---:|---:|---:|---|---|
| FQ_7702274222105562136 | 决战朝鲜之士兵为王 | 217 | 217/217 | 8 | 100% | needs_review_structural_only | 书名别名、CSV 213 vs 解析217、字数冲突；卡片仅结构索引 |
| FQ_7702696450165050392 | 开局雪中死谏，我，世界清理师！ | 178 | 178/178 | 6 | 100% | needs_review_structural_only | 字数冲突；卡片仅结构索引 |
| FQ_7703008292557032510 | 一人：苦追八奇技？我万界抽技能 | 180 | 180/180 | 6 | 100% | needs_review_structural_only | `arc_cards.json` 有6条但每条 source_coverage=0.1667；CSV 176 vs 解析180；卡片字段为空 |
| FQ_7703517354944105496 | 西幻：禁术随便放，姐姐随便撩 | 124 | 124/124 | 5 | 100% | needs_review_structural_only | 字数冲突；source_grounded=false、confidence=0 |
| FQ_7703904174127189054 | 登录神话，从灌江口斩妖开始 | 125 | 125/125 | 5 | 100% | needs_review_structural_only | CSV 123 vs header/解析125、字数冲突；卡片仅结构索引 |

## 文件和来源核验

五本书的目录均各有 15 个文件（含 README.md）。各书的 machine artifacts 可读；书03使用 `arc_cards.json` 数组，其余使用 `arc_cards.jsonl`，source SHA 如下：

- FQ_7702274222105562136：`c39385283edddacc56269a732bb324452c28e7c7`，与任务给定 SHA 匹配。
- FQ_7702696450165050392：`5961990e4dd04248e4bcc71e5a1d6aa76c821bda`，任务未提供期望 SHA，已记录 metadata 中的 SHA。
- FQ_7703008292557032510：`f78846245bfccdea18042f8f6e97d93df29d816b`，与任务给定 SHA 匹配。
- FQ_7703517354944105496：`d9bf4b41bee39e31a13d2fa487f69920e33792c5`，与任务给定 SHA 匹配。
- FQ_7703904174127189054：`3b730de98322291c73b4edc0a2ea81dd09c9dcbf`，与任务给定 SHA 匹配。

章节号均为连续 1..N，无缺失、无重复。此结论只证明结构索引覆盖，不证明章节卡语义正确。

## 核验限制和决定

所有 824 条 `chapter_verifications` 都是 `pending`。章节卡的 `distillation_mode` 为结构索引模式，主要叙事字段为空或 null，confidence 为 0；尚未执行独立语义核验，也没有人工批准。因此：

- 不得将这 5 本书标记为 completed。
- 不得进入训练库、RAG 或 approved_user_preferences。
- 书03的6条阶段卡必须先修正/确认 `source_coverage=0.1667` 的语义，再做独立语义核验。
- 所有 metadata conflict 保留为 needs_review，不应静默覆盖声明值。

机器可读版本：`reports/batch55_verification_report.json`
