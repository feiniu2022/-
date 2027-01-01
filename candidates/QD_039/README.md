# QD_039：《晚明》内部候选
本目录只含标题、结构元数据与原创短分析。source.txt和source.json在单书工作区外层只读，未纳入Git。仅限已经批准的内部分析，未经确认不转入训练、检索或偏好库。状态 needs_review；training_eligible=false。
- **book_manifest.json**：来源、数量与不同分母的覆盖率。**chapter_manifest.json**为全部616个物理单元的机械索引，不是语义卡。
- **chapter_cards.jsonl**是27个可用源位置追溯的阅读候选。**chapter_verifications.jsonl**是同一工作者检查卡与源位置、哈希的一行一条记录，不是独立语义评分。
- 查证：physical_index 从1起，source_lines 包括单元题行；卡中段号从去除标题后的首个非空正文行计为1，区间两端均包含。哈希为LF归一并剥去单元正文两端空白后的UTF‑8字节，不同于整个源的Git blob SHA。
- **arc_cards.json、story_dna.json、book_summary.md、characters.json、timeline.json、foreshadowing.json、conflicts.json、style_profile.json**只覆盖明确引用的样本。尚未连接的远距状态不能顺势补为整段历史。
- **metadata_audit.json**列出章号运行段、重号、缺号、错别字、非正文分类和重复证据；**distillation_report.md**列明分母、限制和待办。
