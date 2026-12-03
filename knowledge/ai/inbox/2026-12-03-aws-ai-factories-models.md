---
title: Claude 与 OpenAI 模型经 Bedrock 进入客户机房的 AWS AI Factories
captured: 2026-12-03
from: intel
module: D
business: true
status: open
review_after:
entry:
sources:
  - name: AWS What's New AI Factories
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/
    tier: 一手
  - name: AWS AI Factories 常见问题
    url: https://aws.amazon.com/about-aws/global-infrastructure/ai-factories/faqs/
    tier: 一手
  - name: Anthropic 产品更新
    url: https://claude.com/resources/product-updates
    tier: 一手
  - name: Anthropic 在 AWS 上构建 Claude
    url: https://claude.com/resources/articles/new-ways-to-build-with-claude-on-aws
    tier: 一手
---

## 是什么

AWS What's New 的日期是 2026-12-02。AWS AI Factories 现在通过 Amazon Bedrock 提供 Anthropic 的 Claude 和 OpenAI 的模型，推理跑在客户自己的数据中心。工厂是 AWS 在客户机房里部署并全托管的 AI 基础设施。客户用熟悉的 Bedrock API 做推理、智能体、编程和企业应用，推理留在客户机房。What's New 写，Nitro System 对 AWS Trainium 和 NVIDIA GPU 提供零操作员访问，设计上避免包括 AWS 操作员和模型提供方在内的人访问客户敏感数据。模型是否提供随地区变化。具体模型 ID 没写。

常见问题写，Claude 和 OpenAI 模型的价格按所选模型和用量单独谈，商业条款找 Anthropic、OpenAI 或 AWS 客户团队。没有目录价。客户数据不用于训练，AWS 和第三方模型提供方都不用。可用的具体模型随地区变化，要向 Anthropic、OpenAI 或客户团队确认。常见问题页没有发布日期，加速器清单这次不记成 12 月 2 日的新品。

Anthropic 产品更新把「Run Claude on premises via AWS AI Factories」标成 2026-12-02。文章页本身没有单独的日期。文章写，这是 Claude 第一次进客户自己的数据中心：客户可以用 Opus、Sonnet 和 Haiku，Fable 是否提供随地区变化。推理整个在客户机房里跑，提示和输出默认留在本地。同一篇写，Enterprise Frontier Safeguards 也会出现在 AWS AI Factories；在 Bedrock 上由 AWS 运营这些防护，客户接上自己的 S3 桶之后，提示和响应留在客户控制的存储里，Anthropic 和 AWS 都不保留客户数据。文章写 EFS 目前不覆盖 Claude Managed Agents 的会话。11 月 23 日那条已经记下 Bedrock 上的 EFS beta，12 月 1 日那条已经记下 Bedrock 上的 Managed Agents，这两件不并进来。

OpenAI 新闻室把模型进客户机房写在日期为 2026-12-01 的合作帖里。那一帖的额度、Bedrock Managed Agents 和联合工程落在上一窗口，不另开。

猜测挂靠：推理跑在客户机房、仍走 Bedrock，在 D。这是云厂商和模型厂商的新供应方式，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-03：新建，status=open。
