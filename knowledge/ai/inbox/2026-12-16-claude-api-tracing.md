---
title: Claude API 追踪扩到 Google Cloud、兼容聊天端点和 MCP
captured: 2026-12-16
from: intel
module: D
business: false
status: open
review_after:
entry:
sources:
  - name: Claude Platform release notes
    url: https://platform.claude.com/docs/en/release-notes/overview
    tier: 一手
---

## 是什么

Claude Platform 发布说明的 December 15, 2026 另外三节，都是 API 追踪。

Claude Models on Google Cloud（Anthropic 托管）现在可以做 API 追踪。持有 `roles/claude.admin` 的人在 Claude Console 或用 Admin API 加上 OpenTelemetry 目的地后，API 把请求的 span 送到那里。

对 OpenAI 兼容端点 `POST /v1/chat/completions` 的请求现在有 `anthropic.chat.completions.create` span。目的地设成 Full content 时，这些请求的提示和回复也会送去。

API 发给客户 MCP 服务器的请求和通知，例如 `initialize`、`tools/list` 和 `tools/call`，在 Messages API 和 Managed Agents 会话里各有一个 MCP client span。服务器收到的 `traceparent` 指向这个 span。

追踪指南的字段表没打开。没有单价。同日的沙箱拒绝和 Terraform provider 不并进这一条。发布说明页顶另有 December 16, 2026 两节，不在这次的 24 小时里。

猜测挂靠：请求经过接入层时多出来的追踪，在 D。没有标价，`business: false`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-16：新建，status=open。
