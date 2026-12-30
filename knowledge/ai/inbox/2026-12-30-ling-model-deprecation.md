---
title: 百灵预告 12 月 31 日下线 Ling-3.0-flash 等三款模型
captured: 2026-12-30
from: intel
module: F
business: true
status: open
review_after:
entry:
sources:
  - name: 百灵下架说明
    url: https://developer.ant-ling.com/zh-CN/docs/models/deprecation/
    tier: 一手
  - name: Ant Ling Deprecation
    url: https://developer.ant-ling.com/en/docs/models/deprecation/
    tier: 一手
  - name: 百灵更新日志
    url: https://developer.ant-ling.com/zh-CN/docs/getting-started/changelog/
    tier: 一手
---

## 是什么

百灵中英文下架页都写 Last updated on December 29, 2026。即将下架一节写三款模型将于 2026 年 12 月 31 日 00:00:00（UTC+08:00）下线：`Ling-3.0-flash` 迁到 `Ling-3.3-flash`，`Ling-3.0-flash-VL` 迁到 `Ling-3.2-flash`，`Ming-Image-0.1-Design` 迁到 `Ming-Image-0.2-Design`。页上写到达下架日期后，这些 Model ID 的 API 调用将返回错误。迁移说明还写 `Ling-3.3-flash` 支持文本和图片，不支持视频理解；需要视频理解时，从 `Ling-3.0-flash-VL` 迁到支持视频的 `Ling-3.2-flash`。图层解耦模型 `Ming-Image-0.1-Design-Layer` 写成不受本次下架影响。

百灵更新日志最新一节仍是 2026 年 12 月 26 日的 Ling-3.3-flash，没有单独的下架公告日。下架页没有写新单价。12 月 26 日和 27 日 inbox 已记 Ling-3.3-flash 的开源和 API。这一条只记 12 月 29 日下架页上的三款预告。

猜测挂靠：供应商模型下线和迁移，在 F。这是供应商公开供给变化，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-30：新建，status=open。
