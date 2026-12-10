---
title: Claude Managed Agents 的自定义工具可以设置权限策略
captured: 2026-12-10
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
  - name: Permission policies
    url: https://platform.claude.com/docs/en/managed-agents/permission-policies
    tier: 一手
---

## 是什么

Claude Platform 发布说明的 December 9, 2026 另一句。Claude Managed Agents 的自定义工具可以加权限策略。`auto` 由服务器检查每次调用，`always_ask` 每次都要自己批准。应用只执行被允许的调用。没有策略的自定义工具，API 响应现在显示 `always_allow`，所以下次 `ant apply` 之前要先更新 `ant`。同日的异步工具不并进这一条。

权限策略文档写三种结果：`auto`、`always_ask`、`always_allow`。API 里，智能体工具集和自定义工具默认 `always_allow`，MCP 工具集默认 `always_ask`。Anthropic 托管的 Claude Managed Agents 上，`auto` 的检查不计费。Bedrock 和自托管上，`agent.custom_tool_use` 只有在某个自定义工具设置了 `permission_policy` 时才带 `evaluated_permission`。应用侧：`allow` 才执行，`ask` 要先批准，`deny` 不执行。没有另一档 token 单价。

猜测挂靠：工具调用在服务侧的放行规则在 D。这是友商产品变化，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-10：新建，status=open。
