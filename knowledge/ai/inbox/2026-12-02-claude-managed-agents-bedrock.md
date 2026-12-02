---
title: Claude Managed Agents 在 Amazon Bedrock 进入 beta
captured: 2026-12-02
from: intel
module: D
business: true
status: open
review_after:
entry:
sources:
  - name: Claude Platform 发布说明
    url: https://platform.claude.com/docs/en/release-notes/overview
    tier: 一手
  - name: AWS What's New Claude Managed Agents
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/
    tier: 一手
---

## 是什么

Claude Platform 发布说明在 2026-12-01 写下：Claude Managed Agents 在 Amazon Bedrock 进入 beta。AWS 运营并计费，访问由 AWS IAM 控制。AWS What's New 同日写，这是 AWS 运营的托管服务，Anthropic 构建并按 Claude 的行为调整工具调用、上下文和重试。智能体可以做长时间的自主任务，输入和输出留在 AWS 内。数据静态加密。工具和代码在客户自己的 AWS 账户里运行。每个智能体和会话的访问用 IAM 控制，审计和追踪用 CloudTrail 和 CloudWatch。

What's New 写覆盖北美、南美、欧洲和亚太的 14 个 AWS 区域，区域名单指向文档，这次没打开。不另收 Claude Managed Agents 的费用，只为所用的 Claude 模型和 AWS 资源付费。它在 Bedrock 上属于 Anthropic 提供的第三方内容，条款与在 Bedrock 上使用 Anthropic 模型相同。入口是 Bedrock 控制台或 Anthropic SDK。11 月 12 日那条自托管是客户自己跑整套服务，这一条是 Bedrock 上的托管 beta，不并进去。

猜测挂靠：托管智能体的运行和计费渠道在 D。这是云上的新供应方式和计费口径，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-02：新建，status=open。
