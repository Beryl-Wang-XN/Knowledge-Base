---
title: OpenAI Admin API 可以列出 webhook 事件、创建端点并发送测试
captured: 2026-12-17
from: intel
module: D
business: false
status: open
review_after:
entry:
sources:
  - name: OpenAI API changelog
    url: https://developers.openai.com/api/docs/changelog
    tier: 一手
---

## 是什么

OpenAI API changelog 现在有另一节 Dec 15。上一轮打开时没有这一节，更新日志最新仍是已记的 Dec 11。用 Admin API key 可以列出组织可用的 webhook 事件类型，创建端点，并发送测试事件。用 `status_code` 看自己的服务器如何响应。changelog 写测试可以在服务器返回 HTTP 500 时仍给出 `success: true`。参考页这次没打开。没有单价。同日的自助微调关闭不并进这一条。

猜测挂靠：接入层向外发送事件，在 D。没有标价，`business: false`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-17：新建，status=open。
