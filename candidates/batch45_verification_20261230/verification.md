# Batch45 独立结构核验

- 核验时间：2026-12-30
- 分配：5 本；已提交 1 本；待提交 4 本
- 结论：当前没有可标记 completed 的书；training_eligible=0。

## 已提交

### FQ_7636445564585921598《神雕：全真出了个记仇真人！》
- 分支：batch45-book01-20261230
- branch head：17e49230a30f3cda42d2cddb4c6d8fa66e0e6a2d
- source_blob_sha：f641d1fdbfda5da8443fe9d7521b775a83d63355，已与授权源文件 SHA 回读匹配
- 章节：509 parsed / 509 processed / 0 failed，manifest 与 cards 均 509，覆盖率 1.0
- 阶段卡：17
- 元数据：章节号 416 重复、419 缺失；目录标题与 TXT 头标题不同，但源 SHA 一致，保留为 metadata note
- 缺失标准文件：book_manifest.json、chapter_verifications.jsonl、book_summary.json、style_profile.json
- 状态：**needs_revision**，不能进入正式训练库

## 未提交

- FQ_7648089735000230937《国考上岸，什么叫我考进了哪都通》：pending，分支/产物尚不可见
- FQ_7650159645603941438《高考出分前一晚，兑换北大录取书》：pending，分支/产物尚不可见
- FQ_7659323411990055960《北平37：从抽到警局到拥兵百万》：pending，分支尚不可见
- FQ_7662321215717002264《魔女金词条？我反派先薅为敬！》：pending，分支尚不可见

## 结论

本核验只读分支和授权源，不改蒸馏卡；等其余分支出现后再补核验。所有候选仍保持 semantic_status=not_run、human_approval=pending、training_eligible=false。