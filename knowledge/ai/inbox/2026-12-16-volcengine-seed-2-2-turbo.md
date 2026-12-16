---
title: 方舟上架 Doubao-Seed-2.2-turbo，常规输入 3 元、输出 15 元
captured: 2026-12-16
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: 火山方舟模型发布公告
    url: https://docs.volcengine.com/docs/ark/model-release-announcement
    tier: 一手
  - name: 火山方舟模型价格
    url: https://ark.volcengine.com/region:cn-beijing/docs/model-pricing
    tier: 一手
---

## 是什么

火山方舟模型发布公告的 202612 节把 `doubao-seed-2-2-turbo-261215` 写成新发布。说明是 Seed 系列的新一代，方向包括通用 Agent、办公与知识工作、多模态理解。思考强度的默认档和图片 `detail` 的规则指向别的文档，这次没打开。公告页最近更新时间是 2026.12.16 00:22:37，没有时区。同一节里已记过的 GLM-5.4 和写成「更新」的 Seed-Evolving 不并进这一条。

价格页更新时间写成 2026-12-15。在线推理（常规）里，Doubao-Seed-2.2-turbo 的条件是输入长度 [0, 1024]，单位是 K token。非音频输入 3.00 元/百万 token，音频输入 45.00，非音频缓存命中 0.15，音频缓存命中 2.25，输出 15.00，缓存存储 0.017 元/百万 token/小时。在线推理（低优）和批量推理同一条件是非音频输入 1.50、音频输入 22.50、缓存命中 0.15 / 2.25、输出 7.50，这两张表没有缓存存储列。低延迟表没有这一行。低优的补充说明写输入和输出大约是常规的 50%，缓存命中与常规相同，且只支持隐式缓存、没有额外缓存存储费。没有看到更长上下文的另一档。

猜测挂靠：模型 ID 和目录价在 G。这是供应商上架和标价，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-16：新建，status=open。
