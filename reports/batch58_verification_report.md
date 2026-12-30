# Batch58 独立结构核验报告

- **核验分支**: `batch58-verification-20261230`
- **基线分支**: `distill-backup-20261229`
- **范围**: 只读核验；未修改任何书籍卡、章节卡或源分支。

## 总结

- 书籍：5
- 章节记录（manifest/cards/verifications）：984/984/984（目标 984）
- 阶段卡：36
- 章节覆盖率（cards / manifest）：100.00%
- 加权 source coverage：99.80%
- 失败章节：0
- 独立语义核验：0；人工确认：0；training_eligible：0
- 所有核验状态均为 pending：是

**结论：本批只能保持 needs_review/structural candidate，不能标记 completed，也不能进入正式训练库。**

## 逐书结果

|书籍|章数 M/C/V|阶段|source覆盖|source SHA|状态/阻塞|
|---|---:|---:|---:|---|---|
|装纯，每晚都有人发狠想她|157/157/157|6|98.74%|match|needs_review; metadata_conflicts, independent_verification_pending|
|火影：从成为辉夜大儿子开始|132/132/132|5|100.00%|match|needs_review; chapter_number_anomaly, metadata_conflicts, independent_verification_pending|
|海贼：百兽海贼团的大日金乌|235/235/235|8|100.00%|match|needs_review; metadata_conflicts, independent_verification_pending|
|探花郎，她是女儿身！|246/246/246|9|100.00%|match|needs_review; manifest_processed_count_mismatch, metadata_conflicts, independent_verification_pending|
|伪人作者穿古代，满朝文武皆素材|214/214/214|8|100.00%|match|needs_review; metadata_conflicts, independent_verification_pending|

## 核验要点

#
#
#
 
F
Q
_
7
6
9
4
8
6
9
9
4
5
7
1
2
1
3
5
1
9
3
 
装
纯
，
每
晚
都
有
人
发
狠
想
她


-
 
分
支
：
`
b
a
t
c
h
5
8
-
b
o
o
k
0
1
-
2
0
2
6
1
2
3
0
`
 
@
 
`
b
2
a
5
f
2
8
1
2
a
3
f
7
4
6
b
e
1
c
6
f
6
f
a
2
f
e
d
c
a
e
b
2
b
5
4
b
2
2
d
`


-
 
标
准
文
件
：
1
5
/
1
5
；
缺
失
：
无


-
 
记
录
数
：
m
a
n
i
f
e
s
t
 
1
5
7
，
c
a
r
d
s
 
1
5
7
，
v
e
r
i
f
i
c
a
t
i
o
n
s
 
1
5
7
，
a
r
c
 
6


-
 
c
h
a
p
t
e
r
 
I
D
 
对
齐
：
通
过


-
 
编
号
：
未
标
号
 
0
；
重
复
 
无
；
缺
口
 
无


-
 
s
o
u
r
c
e
 
S
H
A
：
期
望
 
`
f
6
9
5
8
9
a
8
6
f
9
f
d
2
f
0
5
5
7
d
0
b
6
f
0
5
4
d
b
0
3
1
1
e
0
5
9
6
3
a
`
，
观
测
 
`
f
6
9
5
8
9
a
8
6
f
9
f
d
2
f
0
5
5
7
d
0
b
6
f
0
5
4
d
b
0
3
1
1
e
0
5
9
6
3
a
`
，
匹
配


-
 
元
数
据
冲
突
：
2


-
 
v
e
r
i
f
i
c
a
t
i
o
n
：
{
"
p
e
n
d
i
n
g
"
:
1
5
7
}
；
所
有
仍
为
 
p
e
n
d
i
n
g
，
未
做
独
立
语
义
判
断
。


-
 
训
练
资
格
：
f
a
l
s
e
（
s
e
m
a
n
t
i
c
 
i
n
d
e
p
e
n
d
e
n
t
=
0
,
 
h
u
m
a
n
 
a
p
p
r
o
v
e
d
=
0
）


-
 
阻
塞
：
m
e
t
a
d
a
t
a
_
c
o
n
f
l
i
c
t
s
;
 
i
n
d
e
p
e
n
d
e
n
t
_
v
e
r
i
f
i
c
a
t
i
o
n
_
p
e
n
d
i
n
g




#
#
#
 
F
Q
_
7
7
0
2
5
0
9
6
4
4
6
9
3
9
1
6
6
9
6
 
火
影
：
从
成
为
辉
夜
大
儿
子
开
始


-
 
分
支
：
`
b
a
t
c
h
5
8
-
b
o
o
k
0
2
-
2
0
2
6
1
2
3
0
`
 
@
 
`
b
f
3
3
1
b
9
2
1
7
e
2
f
6
7
9
a
d
4
8
c
0
8
9
5
9
6
f
f
1
5
e
7
1
0
7
6
e
2
5
`


-
 
标
准
文
件
：
1
5
/
1
5
；
缺
失
：
无


-
 
记
录
数
：
m
a
n
i
f
e
s
t
 
1
3
2
，
c
a
r
d
s
 
1
3
2
，
v
e
r
i
f
i
c
a
t
i
o
n
s
 
1
3
2
，
a
r
c
 
5


-
 
c
h
a
p
t
e
r
 
I
D
 
对
齐
：
通
过


-
 
编
号
：
未
标
号
 
1
；
重
复
 
无
；
缺
口
 
8
1
,
 
8
2
,
 
8
3
,
 
8
4
,
 
8
5
,
 
8
6
,
 
8
7
,
 
8
8
,
 
8
9
,
 
1
0
9


-
 
s
o
u
r
c
e
 
S
H
A
：
期
望
 
`
3
d
c
c
0
8
b
b
1
2
e
5
1
6
a
0
e
3
1
c
2
a
5
b
a
1
9
2
f
0
7
2
a
c
a
1
1
8
2
0
`
，
观
测
 
`
3
d
c
c
0
8
b
b
1
2
e
5
1
6
a
0
e
3
1
c
2
a
5
b
a
1
9
2
f
0
7
2
a
c
a
1
1
8
2
0
`
，
匹
配


-
 
元
数
据
冲
突
：
4


-
 
v
e
r
i
f
i
c
a
t
i
o
n
：
{
"
p
e
n
d
i
n
g
"
:
1
3
2
}
；
所
有
仍
为
 
p
e
n
d
i
n
g
，
未
做
独
立
语
义
判
断
。


-
 
训
练
资
格
：
f
a
l
s
e
（
s
e
m
a
n
t
i
c
 
i
n
d
e
p
e
n
d
e
n
t
=
0
,
 
h
u
m
a
n
 
a
p
p
r
o
v
e
d
=
0
）


-
 
阻
塞
：
c
h
a
p
t
e
r
_
n
u
m
b
e
r
_
a
n
o
m
a
l
y
;
 
m
e
t
a
d
a
t
a
_
c
o
n
f
l
i
c
t
s
;
 
i
n
d
e
p
e
n
d
e
n
t
_
v
e
r
i
f
i
c
a
t
i
o
n
_
p
e
n
d
i
n
g




#
#
#
 
F
Q
_
7
6
9
2
8
3
4
3
5
4
8
4
5
7
1
5
5
1
8
 
海
贼
：
百
兽
海
贼
团
的
大
日
金
乌


-
 
分
支
：
`
b
a
t
c
h
5
8
-
b
o
o
k
0
3
-
2
0
2
6
1
2
3
0
`
 
@
 
`
e
1
2
d
c
2
7
0
8
9
6
4
4
d
8
c
2
1
3
b
b
2
b
5
e
1
a
9
5
1
1
1
0
3
4
b
5
5
2
8
`


-
 
标
准
文
件
：
1
5
/
1
5
；
缺
失
：
无


-
 
记
录
数
：
m
a
n
i
f
e
s
t
 
2
3
5
，
c
a
r
d
s
 
2
3
5
，
v
e
r
i
f
i
c
a
t
i
o
n
s
 
2
3
5
，
a
r
c
 
8


-
 
c
h
a
p
t
e
r
 
I
D
 
对
齐
：
通
过


-
 
编
号
：
未
标
号
 
0
；
重
复
 
无
；
缺
口
 
无


-
 
s
o
u
r
c
e
 
S
H
A
：
期
望
 
`
1
a
3
4
d
e
4
3
d
b
c
f
3
2
5
6
5
0
4
f
3
f
c
3
7
4
f
6
4
5
9
7
1
5
7
9
2
2
b
0
`
，
观
测
 
`
1
a
3
4
d
e
4
3
d
b
c
f
3
2
5
6
5
0
4
f
3
f
c
3
7
4
f
6
4
5
9
7
1
5
7
9
2
2
b
0
`
，
匹
配


-
 
元
数
据
冲
突
：
2


-
 
v
e
r
i
f
i
c
a
t
i
o
n
：
{
"
p
e
n
d
i
n
g
"
:
2
3
5
}
；
所
有
仍
为
 
p
e
n
d
i
n
g
，
未
做
独
立
语
义
判
断
。


-
 
训
练
资
格
：
f
a
l
s
e
（
s
e
m
a
n
t
i
c
 
i
n
d
e
p
e
n
d
e
n
t
=
0
,
 
h
u
m
a
n
 
a
p
p
r
o
v
e
d
=
0
）


-
 
阻
塞
：
m
e
t
a
d
a
t
a
_
c
o
n
f
l
i
c
t
s
;
 
i
n
d
e
p
e
n
d
e
n
t
_
v
e
r
i
f
i
c
a
t
i
o
n
_
p
e
n
d
i
n
g




#
#
#
 
F
Q
_
7
6
8
2
8
3
6
6
3
7
6
2
5
0
9
3
1
8
2
 
探
花
郎
，
她
是
女
儿
身
！


-
 
分
支
：
`
b
a
t
c
h
5
8
-
b
o
o
k
0
4
-
2
0
2
6
1
2
3
0
`
 
@
 
`
d
5
0
1
8
9
9
d
b
0
7
a
0
9
5
6
2
0
5
9
c
1
b
d
2
d
f
f
5
9
8
9
5
1
4
c
5
7
a
6
`


-
 
标
准
文
件
：
1
5
/
1
5
；
缺
失
：
无


-
 
记
录
数
：
m
a
n
i
f
e
s
t
 
2
4
6
，
c
a
r
d
s
 
2
4
6
，
v
e
r
i
f
i
c
a
t
i
o
n
s
 
2
4
6
，
a
r
c
 
9


-
 
c
h
a
p
t
e
r
 
I
D
 
对
齐
：
通
过


-
 
编
号
：
未
标
号
 
0
；
重
复
 
无
；
缺
口
 
无


-
 
s
o
u
r
c
e
 
S
H
A
：
期
望
 
`
0
c
7
8
b
6
6
e
a
0
e
0
5
2
2
0
e
5
7
f
7
0
4
b
9
7
e
a
f
6
4
5
8
8
e
5
2
5
e
8
`
，
观
测
 
`
0
c
7
8
b
6
6
e
a
0
e
0
5
2
2
0
e
5
7
f
7
0
4
b
9
7
e
a
f
6
4
5
8
8
e
5
2
5
e
8
`
，
匹
配


-
 
元
数
据
冲
突
：
3


-
 
v
e
r
i
f
i
c
a
t
i
o
n
：
{
"
p
e
n
d
i
n
g
"
:
2
4
6
}
；
所
有
仍
为
 
p
e
n
d
i
n
g
，
未
做
独
立
语
义
判
断
。


-
 
训
练
资
格
：
f
a
l
s
e
（
s
e
m
a
n
t
i
c
 
i
n
d
e
p
e
n
d
e
n
t
=
0
,
 
h
u
m
a
n
 
a
p
p
r
o
v
e
d
=
0
）


-
 
阻
塞
：
m
a
n
i
f
e
s
t
_
p
r
o
c
e
s
s
e
d
_
c
o
u
n
t
_
m
i
s
m
a
t
c
h
;
 
m
e
t
a
d
a
t
a
_
c
o
n
f
l
i
c
t
s
;
 
i
n
d
e
p
e
n
d
e
n
t
_
v
e
r
i
f
i
c
a
t
i
o
n
_
p
e
n
d
i
n
g




#
#
#
 
F
Q
_
7
6
7
6
4
8
6
2
2
0
4
5
2
4
8
2
0
7
2
 
伪
人
作
者
穿
古
代
，
满
朝
文
武
皆
素
材


-
 
分
支
：
`
b
a
t
c
h
5
8
-
b
o
o
k
0
5
-
2
0
2
6
1
2
3
0
`
 
@
 
`
4
6
f
8
5
8
b
a
7
e
4
8
3
2
8
7
0
3
9
e
b
4
7
1
8
f
2
3
a
b
a
b
3
c
8
4
8
9
f
2
`


-
 
标
准
文
件
：
1
5
/
1
5
；
缺
失
：
无


-
 
记
录
数
：
m
a
n
i
f
e
s
t
 
2
1
4
，
c
a
r
d
s
 
2
1
4
，
v
e
r
i
f
i
c
a
t
i
o
n
s
 
2
1
4
，
a
r
c
 
8


-
 
c
h
a
p
t
e
r
 
I
D
 
对
齐
：
通
过


-
 
编
号
：
未
标
号
 
0
；
重
复
 
无
；
缺
口
 
无


-
 
s
o
u
r
c
e
 
S
H
A
：
期
望
 
`
3
d
4
9
0
9
4
e
9
6
5
a
d
6
b
4
e
e
5
f
2
4
9
b
1
f
f
c
3
0
0
3
d
6
8
c
c
8
3
5
`
，
观
测
 
`
3
d
4
9
0
9
4
e
9
6
5
a
d
6
b
4
e
e
5
f
2
4
9
b
1
f
f
c
3
0
0
3
d
6
8
c
c
8
3
5
`
，
匹
配


-
 
元
数
据
冲
突
：
2


-
 
v
e
r
i
f
i
c
a
t
i
o
n
：
{
"
p
e
n
d
i
n
g
"
:
2
1
4
}
；
所
有
仍
为
 
p
e
n
d
i
n
g
，
未
做
独
立
语
义
判
断
。


-
 
训
练
资
格
：
f
a
l
s
e
（
s
e
m
a
n
t
i
c
 
i
n
d
e
p
e
n
d
e
n
t
=
0
,
 
h
u
m
a
n
 
a
p
p
r
o
v
e
d
=
0
）


-
 
阻
塞
：
m
e
t
a
d
a
t
a
_
c
o
n
f
l
i
c
t
s
;
 
i
n
d
e
p
e
n
d
e
n
t
_
v
e
r
i
f
i
c
a
t
i
o
n
_
p
e
n
d
i
n
g

## 证据边界

本报告只验证 GitHub 文件是否存在、JSON/JSONL 是否可解析、记录数、chapter_id 对齐、章节编号异常、源 SHA 和状态字段。它没有把结构索引当成语义蒸馏，也没有把 pending 记录当成已通过。
