---
title: Claude Messages API 一般可用异步工具，Managed Agents 同步推出 beta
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
  - name: Claude 产品更新
    url: https://claude.com/changelog/async-tools-keep-claude-working
    tier: 一手
  - name: Messages API 异步工具
    url: https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools
    tier: 一手
  - name: Claude Managed Agents 异步工具
    url: https://platform.claude.com/docs/en/managed-agents/async-tools
    tier: 一手
---

## 是什么

Claude Platform 发布说明和产品更新都是 December 9, 2026。慢的自定义工具可以先回一个 `tool_result`，`status` 为 `"running"`，结果准备好再另发。产品更新写 Messages API 一般可用，Claude Managed Agents 是公开 beta，模型写成 Claude Opus 4.8 及更新的型号；批量请求不可用，部分组织和平台也不可用。两份可用性表比这句更细，没有完全对齐。

Messages API 文档：在 `tools` 里声明 wait 工具，类型是 `wait_20261101`。文档示例里的 `max_wait_seconds` 是 600，并写 API 把这个值告诉模型、自己不执行这个上限。晚到的结果通常要再付一次请求和响应，没有单独的工具单价。零数据保留合格，但不含 Covered Models；没有 message thread 时，异步工具自己不另存一份。HIPAA 不合格。Claude API 上可以用 Models API 的 `capabilities.async_tools.supported` 看单个模型。

Messages API 表：

- Claude API、Google Cloud（Anthropic 托管）、Google Cloud（Google 托管）、Microsoft Foundry（Anthropic 托管）：Fable 5.2、Mythos 5.2、Fable 5.1、Mythos 5.1、Fable 5、Mythos 5、Opus 5.5、Opus 5、Sonnet 5.5、Sonnet 5、Haiku 5.5、Opus 4.8。
- Amazon Bedrock：上面这份去掉 Fable 5.2 和 Mythos 5.2。
- Claude Platform on AWS：有 Fable 5.2、Fable 5.1、Fable 5，以及 Opus 5.5、Opus 5、Sonnet 5.5、Sonnet 5、Haiku 5.5、Opus 4.8，没有 Mythos。
- Microsoft Foundry（Azure 托管）：Opus 5.5、Opus 5、Sonnet 5.5、Sonnet 5、Haiku 5.5、Opus 4.8。

Managed Agents 文档写 beta。创建会话时把 `async_tools` 设成 `{"type": "enabled"}`。beta header 是 `managed-agents-2026-04-01`。打开后，智能体不直接调用内置、MCP 和自定义工具，而是写短脚本，由 Anthropic 的服务器跑这些脚本。零数据保留不合格，自托管且走 Legacy ZDR 的除外。HIPAA 不合格。表里 Claude API 和 Google Cloud（Anthropic 托管）的型号与 Messages API 第一行相同；Claude Platform on AWS 与上面 AWS 那行相同。这张表没有 Bedrock，也没有 Azure 托管的 Foundry。

猜测挂靠：工具调用在请求进行中的调度方式在 D。这是友商接口变化，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-10：新建，status=open。
