# QD_079 使用说明
只读快照的子目录候选包。不含源书文本，不与其他书合并；禁止接入训练、正式偏好库或 RAG。核验时先检查 book_manifest 的来源 commit/blob，然后按 chapter_manifest 的 physical_index 定位。原标号会按卷重启，不能作为全局键。统一逻辑主键为 book_id + physical_index。

正文从唯一的正文标志后分割；三个以上换行分块；每块首行为标题，段号从标题后的第1个非空行起。body_sha256 使用去首尾空白的非空正文行、LF连接、UTF-8（无终止换行）；保留正文内页脚与广告以复现坐标。JSONL 每行一个对象，核验行的 card_sha256 是对应卡这一整行 UTF-8 去行尾后的 SHA256。本地自查非独立验证。章节指标不能算作情节卡。参见 metadata_audit 的三卷记号、重复比对和口径差异。
