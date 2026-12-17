---
title: Claude 的 OpenTelemetry 导出退出 beta，追踪覆盖 advisor 和压缩
captured: 2026-12-17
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

Claude Platform 发布说明的 December 16, 2026 里，和追踪有关的四节。上一轮看到页顶这两天的日期，当时不在那次的 24 小时里。12 月 15 日已经记下的 Google Cloud、兼容端点和 MCP span 不并进。

OpenTelemetry 导出退出 beta。telemetry destinations API 不再需要 `telemetry-destinations-2026-08-11` 这个 beta header。

Compliance API Activity Feed 里，`platform_telemetry_destination_created` 和 `platform_telemetry_destination_updated` 现在只记录每个目的地 URL 的 scheme、host 和端口，例如 `https://collector.example.com`。这次改动之前记下的活动仍保留完整 URL。

API 追踪覆盖 advisor 工具对自己模型的调用。每次调用有一个 `anthropic.model_request` span，带 advisor 的模型和 token 用量。

API 追踪覆盖 Managed Agents 会话里的压缩。压缩用的模型和 token 用量改记在它的模型请求 span 上。原先从压缩 span 上读这些字段的查询要改。发布说明指向 `anthropic.compaction`。字段表没打开。没有单价。同日的 Rust SDK 不并进这一条。

猜测挂靠：请求经过接入层时的追踪，在 D。没有标价，`business: false`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-17：新建，status=open。
