---
title: Claude 的 MCP 连接器可以接收工具返回的图像，beta
captured: 2026-12-19
from: intel
module: D
business: false
status: open
review_after:
entry:
sources:
  - name: Claude Platform 发布说明
    url: https://platform.claude.com/docs/en/release-notes/overview
    tier: 一手
---

## 是什么

Claude Platform 发布说明的 December 18, 2026 有一节写，MCP 连接器推出工具图像的 beta。带上 beta 头 `mcp-client-2026-11-21` 后，Claude 会收到工具返回的图像，响应里放在 `mcp_tool_result` 块中。发布说明指向「Get images from MCP tools」，那一页这次没打开。没有单价。

同日另外两节是 TLS 证书改成 P-384，以及组织插件的 Git 同步可以等内容扫描。那两件分开记，不并进这一条。

猜测挂靠：请求里多出来的工具结果在 D。没有新标价，`business: false`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-19：新建，status=open。
