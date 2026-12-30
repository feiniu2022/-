# Batch45 独立结构核验

- 核验分配：5 本
- 已提交：3 本
- 待提交：2 本
- 物理章节卡：1095/1095，覆盖率 1.0
- 源文件 SHA 匹配：3/3
- training_eligible：0

## 书01：FQ_7636445564585921598《神雕：全真出了个记仇真人！》
- 分支 HEAD：1e7316a0bf3ff8916582a0c4f365e200bfb30bff
- 源 SHA：f641d1fdbfda5da8443fe9d7521b775a83d63355，已回读匹配
- 509/509 章节卡，509/509 核验记录均 verified，17 ARC，覆盖率 1.0
- 章节异常：416 重复，419 缺失；目录标题与 TXT 头标题不同，保留别名
- 15 个标准文件齐全
- 结论：verified_structural_metadata_note，语义质量尚未验证，训练资格 false

## 书02：FQ_7648089735000230937《国考上岸，什么叫我考进了哪都通》
- 分支 HEAD：448fe0a57d9c9d76e5284587f64c9b5c576efaa6
- 源 SHA：b25a68526fd3abcaf053b2d83969228c5ec7aee1，已回读匹配
- 227/227 章节卡与核验记录，8 ARC，覆盖率 1.0
- 章节号 86、186 重复；所有 227 条核验记录均 needs_revision
- 15 个标准文件齐全
- 结论：needs_revision，不得标记 completed

## 书05：FQ_7662321215717002264《魔女金词条？我反派先薅为敬！》
- 分支 HEAD：224359290fed6e3d1fb38150158f8b8fc7940a0f
- 源 SHA：b4b3a9f3dbb41c82ca79309430ff96d70166dc83，已回读匹配
- 359/359 章节卡与核验记录，12 ARC，覆盖率 1.0
- 章节号 357 重复，声明的第359章缺失；所有核验记录均 needs_review
- 15 个标准文件齐全（另有 chunk_manifest）
- 结论：needs_review，不得标记 completed

## 待提交
- 书03 FQ_7650159645603941438《高考出分前一晚，兑换北大录取书》：pending
- 书04 FQ_7659323411990055960《北平37：从抽到警局到拥兵百万》：pending

所有候选的 semantic_status 为 not_run、human_approval 为 pending、training_eligible 为 false。
## 书04：FQ_7659323411990055960《北平37：从抽到警局到拥兵百万》
- 分支 HEAD：c69d24061bdd987c7f910c8da3ea202e961ae891
- 源 SHA：85f9010902859ed663b481f454c6298b850f7bda，已回读匹配
- 414/414 章节卡与核验记录，14 ARC，覆盖率 1.0
- 书名与 TXT 头标题不同；全部 414 条核验记录均 needs_review
- 15 个标准文件齐全
- 结论：needs_review，不得标记 completed
