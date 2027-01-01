# QD_080｜内部结构候选
身份：花娇／花嬌，吱吱。仅此独立 book_id。入口：book_manifest.json；结构统计在 chapter_manifest.json；正文章与番外独立编号，physical_index 从 1 连续到 408。book_manifest.json 的 source_coverage 只指对给定正文的单元定位。

源文件在独立工作树外；候选目录不包含小说正文。block_sha256 = 对已统一 LF、去首尾空白的整单元（含标题）编码 UTF-8；body_sha256 = 非空正文逐行去除两端空白并以 LF 相连的 UTF-8。所有全文件行号从 1 开始，两端包含；所有 normalized_char_* 坐标按 Unicode 码位，从 0 起、右端不含；章内段号只数标题之后的非空行。标题仅用于索引，不在卡里引用独特对白。

chapter_cards.jsonl：每行一条局部语义候选，只有 27 行，有目标、局限下的选择、转折或新的信息、结果、知识隔离和行号锚点。next_pressure 是该时点的阅读问题，不是下一章的情节断言；证实不了的后续为空。chapter_verifications.jsonl：每行一个物理单元，有 408 行；只验源和锚点，不认证因果。无语义卡处不制造机械替身。独立审核应从指定物理位置回到获授权源，分项核对推断、遗漏与时间状态，不由蒸馏者自签通过。

只允许继续复核。未经人工审批不得进入写作记忆、偏好库、RAG或训练。
