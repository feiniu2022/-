# Batch57 独立结构核验报告

- 批次：batch57-20261230
- 核验分支：batch57-verification-20261230
- 结论：结构文件与来源覆盖审计通过，语义核验仍待执行；禁止进入训练库。

## 总计

| 指标 | 数量 |
|---|---:|
| 书籍 | 5 |
| 章节（预期/manifest/cards/verifications） | 1276 / 1276 / 1276 / 1276 |
| 阶段卡 | 55 |
| 标准文件 | 15/本 |
| 来源 SHA 匹配 | 5/5 |
| 章节覆盖率 | 1 |
| 来源覆盖率 | 1 |
| 缺失章节号书籍 | 0 |
| 重复章节号书籍 | 0 |
| pending 核验记录 | 1276 |
| semantic independent | 0 |
| human approved | 0 |
| training eligible | 0 |

## 分书结果

### 不是道友？你又悟了？！（FQ_7713177277550316568）

- 章节：127；manifest/cards/verifications：127/127/undefined
- 阶段卡：5
- 标准文件：15/15，全部存在
- source SHA：匹配（663b2a118fdcc1130b1d3e028088da1bf373fb53）
- 覆盖率：章节 1，来源 1
- 缺失章节号：无；重复章节号：无
- verification：全部 pending（undefined 条）
- 元数据冲突：["TXT header chars 590085 vs CSV declared chars 664839; measured UTF-8 text length 664839"]
- 状态：structural_verified_pending_semantic

### 大明：进京赶考，朱元璋竟是我哥（FQ_7714532845057756222）

- 章节：114；manifest/cards/verifications：114/114/undefined
- 阶段卡：4
- 标准文件：15/15，全部存在
- source SHA：匹配（aa51c3add2a6a08c0911d6e41a0d1a8043d441fb）
- 覆盖率：章节 1，来源 1
- 缺失章节号：无；重复章节号：无
- verification：全部 pending（undefined 条）
- 元数据冲突：[{"type":"character_count_method_conflict","declared_chars":497085,"measured_chars":592446,"non_whitespace_chars":503525}]
- 状态：structural_verified_pending_semantic

### 综武：我是江湖乐子人（FQ_7328254987752983614）

- 章节：493；manifest/cards/verifications：493/493/undefined
- 阶段卡：17
- 标准文件：15/15，全部存在
- source SHA：匹配（ea8c603cf3998a9fc393a9606a0694ee63b9de71）
- 覆盖率：章节 1，来源 1
- 缺失章节号：无；重复章节号：无
- verification：全部 pending（undefined 条）
- 元数据冲突：[{"type":"character_count_method_conflict","declared_chars":1132024,"measured_chars":1132025,"non_whitespace_chars":1105821}]
- 状态：structural_verified_pending_semantic

### 贵女她只想躺平（FQ_7657068699194510398）

- 章节：271；manifest/cards/verifications：271/271/undefined
- 阶段卡：10
- 标准文件：15/15，全部存在
- source SHA：匹配（4ecd765100d0b8cdfb0e18749e659e9ad2362332）
- 覆盖率：章节 1，来源 1
- 缺失章节号：无；重复章节号：无
- verification：全部 pending（undefined 条）
- 元数据冲突：无
- 状态：structural_verified_pending_semantic

### 农女谋春（FQ_7691489913023237182）

- 章节：271；manifest/cards/verifications：271/271/undefined
- 阶段卡：19
- 标准文件：15/15，全部存在
- source SHA：匹配（dbe704145616b848f46c8fdfbc5ae00c273b4620）
- 覆盖率：章节 1，来源 1
- 缺失章节号：无；重复章节号：无
- verification：全部 pending（undefined 条）
- 元数据冲突：无
- 状态：structural_verified_pending_semantic

## 阻塞项

1. 全部核验记录仍是 pending，本轮未执行语义独立核验。
2. 三本书有字符统计口径冲突，但未影响章节覆盖，保留原值并标记备注。
3. 训练资格保持 0，必须经独立语义核验与人工批准后再考虑晋级。
4. 书05显式字段是 source_read_coverage=1，已在本报告规范化为来源覆盖率 1。

## 结论

结构候选可进入下一步核验队列；不可称为“语义蒸馏完成”，不可写入训练/偏好库。