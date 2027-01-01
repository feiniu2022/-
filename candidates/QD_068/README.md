# QD_068 内部结构候选
先读 book_manifest.json、metadata_audit.json。chapter_manifest.json 是完整物理索引；chapter_cards.jsonl 仅实际精读样本，chapter_verifications.jsonl 只做同流程的结构检查，不是独立审核。
章卡与核验用 book_id+physical_index 联接，不能按裸章号联表。证据行号排除标题和空行，从1起，两端闭合。程序定位：规范化源文件换行，再按 normalized_char_span（全文件字符偏移，0起、左闭右开）切片；对所得块的 UTF-8 字节核对 block_sha256。
除源身份标记与人名外，产物仅保留结构性解释、指纹和定位，不含正文或对话采样。结论只适用于已读块。目录不得用作正式偏好库、RAG或训练池。
源版本：c80972623c6bdcb7bf42cb0bcb02ab90193c88c6，相对路径：qidian100/游戏竞技/QD_068_史上第一混乱.txt。
