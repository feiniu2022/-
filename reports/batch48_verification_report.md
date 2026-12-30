# Batch 48 独立核验报告

- 仓库：feiniu2022/-
- 核验分支：batch48-verification-20261230
- 核验类型：只读结构核验；不修改章节卡，不提升训练资格
- 结论：5本均有结构候选且章节覆盖率为1.0，但5本语义核验均未运行完成，training_eligible全部为false。

## 汇总

| book_id | 解析/处理 | manifest/cards/verifications | 标准件 | 状态 | 阻塞 |
|---|---:|---:|---:|---|---|
| FQ_7681181706686041150 | 319/319 | 319/319/319 | 15/15 | completed_with_metadata_note_structural_only | declared_chars 675188 differs from measured_chars 803994 |
| FQ_7682538972249066521 | 151/151 | 151/151/151 | 15/15 | needs_review | title alias conflict；duplicate chapter numbers 62×2,108×3,145×2；missing chapter numbers 64,105,109,147 |
| FQ_7683431170494712857 | 423/423 | 423/423/423 | 15/15 | completed_with_metadata_note | header declares 424 while parser found 423 |
| FQ_7683726538491087897 | 320/320 | 320/320/320 | 14/15 | needs_review | catalog title differs from TXT title；declared/measured/non-whitespace character counts differ；README.md missing |
| FQ_7684250318292388889 | 539/539 | 539/539/539 | 15/15 | completed_with_metadata_note | catalog title differs from TXT title；declared/measured character counts differ |


## 验收结论

- 章节总数：1752
- 已处理：1752
- 失败：0
- 章节覆盖率：1.0
- 语义独立核验通过：0本（现有 chapter_verifications 全部是 pending/needs_review 占位或未运行核验）
- 人工批准：0本
- 可进入训练库：0本
- 不得把结构候选、模型调用或占位核验当作完成。

## 逐本说明

### FQ_7681181706686041150《末日觉醒，每天一次超级四选一》
- 分支：batch48-book01-20261230
- HEAD：1f154515a5e0f58862cb2c6ea8107874f09edf9d
- source_sha：5bdae6637ed8e775b59eeb9d90b1344ba954ad64
- 状态：**completed_with_metadata_note_structural_only**
- 阻塞：declared_chars 675188 differs from measured_chars 803994
- 训练资格：false

### FQ_7682538972249066521《别装了，你就是修仙者》
- 分支：batch48-book02-20261230
- HEAD：3c907d24c1bb26ed98d8477d8156e637a2215037
- source_sha：3c2708ca22fdbf1d6263824975c92afb4b0088b7
- 状态：**needs_review**
- 阻塞：title alias conflict；duplicate chapter numbers 62×2,108×3,145×2；missing chapter numbers 64,105,109,147
- 训练资格：false

### FQ_7683431170494712857《抗战：四合院，长征到人民的名义》
- 分支：batch48-book03-20261230
- HEAD：b464f4ab8e0e62012965bcfef7b5af0a29d504cc
- source_sha：0d8c318bc756680e9b6ff7290146bdfc20d88130
- 状态：**completed_with_metadata_note**
- 阻塞：header declares 424 while parser found 423
- 训练资格：false

### FQ_7683726538491087897《火影：从九尾之夜开始开挂》
- 分支：batch48-book04-20261230
- HEAD：c5c1817e72306e1393c5bd2051641e98f4b04d0d
- source_sha：202eaa3dac2af6bac7de6a32644b1d8cd77316fc
- 状态：**needs_review**
- 阻塞：catalog title differs from TXT title；declared/measured/non-whitespace character counts differ；README.md missing
- 训练资格：false

### FQ_7684250318292388889《末世死考：开局天使魅魔三选一》
- 分支：batch48-book05-20261230
- HEAD：da06e7f95a4887de6892aa4e0ca65b31f4ae9e27
- source_sha：8af8e7086b8d2e2ef4b1be4c935d16a2d86631ab
- 状态：**completed_with_metadata_note**
- 阻塞：catalog title differs from TXT title；declared/measured character counts differ
- 训练资格：false
