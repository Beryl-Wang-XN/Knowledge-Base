---
title: OpenSearch 单域支持万亿级向量检索
captured: 2026-11-30
from: intel
module: D-serving
business: true
status: open
review_after:
entry:
sources:
  - name: AWS What's New
    url: https://aws.amazon.com/about-aws/whats-new/2026/11/opensearch-trillion-scale-vectors/
    tier: 一手
---

## 是什么

AWS What's New 在 2026-11-29 写，Amazon OpenSearch Service 可以在单个域里存储并检索万亿级向量。OpenSearch 3.9 及以上，热数据的 p90 延迟低于 25 毫秒，召回率高于 90%。公告写，成本优化的向量存储让万亿级向量负载的每条向量成本比默认设置低 40 倍以上。常查的数据留在热层，其余放在更低成本的存储上，仍然可搜、可写。

公告列出的组合是：`half_float` 把高精度向量的空间比 32 位 float 少占 50%；每个可写的 warm（OI2）节点能寻址本地缓存 5 倍的数据；紧凑的 1-bit 编码加重打分来保持召回；内存优化的搜索只加载查询用到的索引部分；索引用 GPU 加速构建。起步方式是创建 OpenSearch 3.9 域，并用 OI2 实例。

开放区域：美国东部（弗吉尼亚北部、俄亥俄）、美国西部（俄勒冈）、加拿大（中部）、欧洲（法兰克福、爱尔兰、伦敦、西班牙）、亚太（孟买、新加坡、悉尼、东京）。公告没有写 OI2 的小时单价，定价页这次没有打开，单价 **待核实**。11 月 18 日记下的 OpenSearch Memory 是智能体记忆库，不并进这一条。

猜测挂靠：向量检索的延迟和存储分层在 D。这是供应商的检索能力和相对成本变化，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-11-30：新建，status=open。
