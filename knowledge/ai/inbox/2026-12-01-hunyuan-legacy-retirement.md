---
title: 腾讯云预告 12 月 30 日下线多款旧混元模型
captured: 2026-12-01
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: 腾讯云公告
    url: https://cloud.tencent.com/announce/detail/2602
    tier: 一手
  - name: 智能体开发平台产品公告
    url: https://cloud.tencent.com/document/product/1759/126235
    tier: 一手
---

## 是什么

腾讯云产品公告列表的发布日期是 2026-11-30，公告页最近更新时间是 2026-11-30 14:42:01。公告写，大模型服务平台 TokenHub、智能体开发平台 ADP 和云开发 CloudBase 将下线多款混元旧版本模型，下线后不再提供接入。下线时间是北京时间 2026-12-30 00:00:00。

TokenHub 一节的模型表是：`hy3` 建议迁到 `hy4-flash`，并自动切换；`hunyuan-t1-vision-20250916` 建议迁到 `hy4`，不自动切换；`hy-vision-2.0-instruct` 建议迁到 `hy4`，不自动切换；`hy-role` 和 `hunyuan-role-latest` 建议迁到 `hy4-flash`，都不自动切换。公告发布时，混元系列最新模型写成 Hy4 flash 和 Hy4。

自动切换只覆盖还在调用 Hy3、尚未迁走、并且符合条件的用户。后付费 API 用户要已经打开新模型的按量付费。Token Plan 个人版用户要用 Token Plan API Key 调用这次下线的模型。不符合条件的，平台不自动切换，下线后继续请求 Hy3 会报错。符合条件并切换的调用，按新模型的计费规则收费，费用可能和原模型不同。切换期间可能有数秒级超时。到点仍未迁移时，`hy3` 会自动升到 `hy4-flash` 并按 `hy4-flash` 计费，其他下线模型的调用会报错。公告没有写新旧单价，单价 **待核实**。

ADP 一节的表只有三行：`hy3` 到 `hy4-flash`，`hy-vision-2.0-instruct` 到 `hy4`，`hunyuan-role-latest` 到 `hy4-flash`。套餐用户如果到 2026-12-30 00:00 还没自己切换，系统按这张表自动切换。非套餐用户要在 2026-12-09 之后到控制台的后付费设置里打开替换模型，否则不能继续调用替换模型。云开发 CloudBase 写在涉及平台里，正文没有再给一张单独的模型表。

猜测挂靠：旧模型下线和迁移目标在 G。这是供应商的模型下线，并且写明切换后按新模型计费，`business: true`。11 月 9 日那份 Hy4 preview 下线通知是另一份公告，不并进来。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-01：新建，status=open。
