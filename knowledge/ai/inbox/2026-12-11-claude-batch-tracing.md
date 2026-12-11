---
title: Claude Message Batch 会发出请求级追踪 span
captured: 2026-12-11
from: intel
module: D-serving
business: true
status: open
review_after:
entry:
sources:
  - name: Claude Platform 发布说明
    url: https://platform.claude.com/docs/en/release-notes/overview
    tier: 一手
---

## 是什么

Claude Platform 发布说明的 December 10, 2026 写：Message Batch 在处理其中的请求时，会为这些请求发出 `anthropic.messages.create` span。大批量可能发出很多 span。打开 Full content 时，这些 span 包含请求的提示和回复。要给一个批次关掉这些 span，创建该批次时带上 `traceparent` 头，并把采样标志关掉。

同日发布说明里的项目标签 Admin API，11 月 6 日的 inbox 已经记下 Admin API beta，不并进去。单价没写。追踪文档这次没有另开。

猜测挂靠：批量请求的追踪和提示是否进入 span，在 D。这是友商接口行为，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-11：新建，status=open。
