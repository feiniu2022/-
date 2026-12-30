# Batch 47 独立结构回读核验

- 总体状态：needs_review
- 书籍：5
- 源覆盖率字段为1：5（不等同于章节编号完整）
- 章节失败：0（结构候选处理统计）
- 标准文件完整：3/5（书02、书05已补齐；书03仍缺失）
- 需要复核：5/5
- training_eligible：0
- 语义核验/人工批准：未执行

## 书籍结果

| book_id | 章节 | ARC | 结构结果 | 主要问题 | 训练资格 |
|---|---:|---:|---|---|---|
| FQ_7675435935353293848 | 178/178 | 6 | metadata_note | 声明字数410264 vs 实测506262；未做语义核验 | false |
| FQ_7678270580621052953 | 109/109 | 4 | needs_review | 已补齐 metadata_audit/schema；109条核验仍 pending | false |
| FQ_7678301274537724990 | 287/287 | 10 | artifact_incomplete | 仅提交 chapter/arc/book cards，缺 manifest、verifications、辅助表和 style | false |
| FQ_7679903132029029401 | 302物理/300唯一 | 11 | partial | 重复263/264；缺208/302；全部核验 needs_review | false |
| FQ_7680574158022904857 | 350/350 | 12 | partial | 350条核验均 needs_review，尚未语义核验 | false |

## 验收结论

本批没有一本达到 completed。当前产物只能作为结构候选备份，不能作为训练数据、偏好数据或跨书规则。修复后必须重新回读，且仍需独立语义核验与人工批准。

## 关键修复

1. 补齐缺失标准文件，manifest不得虚列文件。
2. 修复书04的章节号重复/缺失，并记录 metadata_audit。
3. 统一各书 JSON/JSONL 的 book_id、source_blob_sha、training_eligible 字段。
4. 保持 training_eligible=false，直到独立语义核验和人工批准完成。