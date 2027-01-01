# QD_077 | 辞金枝
隔离候选，不可训练。查看 distillation_report.md 的三组分母：CSV 439、文件436、语义卡23。book_manifest.json 和 metadata_audit.json 记录身份、哈希和异常。章内凭据为从1起计数的标题之后非空行，区间包含端点；chapter_manifest.json 的字节区间起点包含、终点不含，对应原始UTF-8文件，正文不随提交。通过块范围验证 SHA-256 后定位证据。

chapter_manifest.json 是机械索引，chapter_cards.jsonl 只有实际语义分析；chapter_verifications.jsonl 为436项结构核验，不是独立语义结论。arc_cards.json 区分连续开场弧和离散比较，story_dna.json 提供待审核的抽象规则，book_summary.md 为带范围的摘要。人物、时间线、伏笔、冲突和结构风格分别见五个专题表。任何标注的推断不可换成定论。

状态 needs_review；没有独立语义通过，没有人工批准，training_eligible=false。不补原书缺章、不做权重训练、不写入生产记忆。
