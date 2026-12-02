---
title: Daybreak 的 GPT-6 Cyber、Sol 和 Luna 进入 Amazon Bedrock
captured: 2026-12-02
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: AWS What's New Daybreak on Bedrock
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/openai-daybreak-red-6-cyber-blue-6-sol-luna-on-amazon-bedrock/
    tier: 一手
---

## 是什么

AWS What's New 的发布日是 2026-12-01。符合资格的客户可以在 Amazon Bedrock 上使用 OpenAI 的 Daybreak Red: GPT-6 Cyber，以及 Daybreak Blue 的 GPT-6 Sol 和 GPT-6 Luna。Daybreak Blue 面向经授权的防御性安全工作，包括漏洞发现、安全代码评审、恶意软件分析和补丁验证。Daybreak Red: GPT-6 Cyber 被写成 GPT-6 Astra 的专用变体，面向更进一步的授权任务，例如漏洞研究、漏洞利用复现、利用链分析和缓解开发。What's New 写它在 ExploitGym 上是 48.5%，相对 GPT-5.6 Cyber 的 32.1% 是 51% 的相对提高。ExploitGym 被写成衡量模型能否利用指定漏洞。

这些模型跑在 Bedrock 的推理引擎上，推理期间在芯片上执行零操作员访问。GPT-6 Cyber 另外支持预览中的 Private Safety Processing：Bedrock 为自动安全审查保留的输入和输出放在客户自己的 S3 桶里，用客户自己的 KMS 密钥加密。审查是自动的，AWS 和 OpenAI 人员不阅读输入、输出或模型回答。

可用区域指向 Bedrock 的 Models support by AWS Region，这次没打开。使用前要先取得 OpenAI 的 Daybreak 资格，再由 AWS 客户团队在 AWS 上开通。单价没写。已记下的 GovCloud 运行时和更早的 GPT-5.6 Cyber 不并进去。

猜测挂靠：已有模型的新渠道和安全处理方式在 G。这是友商模型的云上供应，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-02：新建，status=open。
