---
title: Bedrock Gateway 与智能路由进入限定预览
captured: 2026-12-02
from: intel
module: D
business: true
status: open
review_after:
entry:
sources:
  - name: AWS What's New Bedrock Gateway and smart routing
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-gateway-smart-routing-gated-preview/
    tier: 一手
  - name: AWS 新闻博客 ambitious agents
    url: https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/
    tier: 一手
---

## 是什么

AWS What's New 的发布日是 2026-12-01。Amazon Bedrock Gateway 和 smart routing 对选定客户开放预览。Gateway 用来控制模型访问、执行花费上限，并观察 Amazon Bedrock 和受支持的外部模型提供方上的推理。身份可以接 Okta、Microsoft Entra ID，或用 AWS IAM。应用和编程工具指向网关后，请求转到 Bedrock 模型，或用客户自己的凭证转到外部提供方。网关把请求记到人或应用，控制用户和组能用哪些模型，并执行按日、按周或按月的美元上限。管理员可以指定模型不可用时的回退模型。每条请求记入客户自己的 S3 桶，包含调用方、模型和费用。可观察性还可以用 CloudWatch、OpenTelemetry 和 CloudTrail。基础设施由 AWS 管理。对 Bedrock 模型，提示留在 AWS 内。

smart routing 按任务把请求分到更合适的模型，What's New 写不用自己维护路由规则。早期结果写，相对始终使用同一家族里能力最强的模型，质量相当，推理成本低 40% 到 50%。可以先用客户选定的模型建一个路由器，在真实流量上跑影子模式，看它的选择和预计节省，再切换。新闻博客补充，受支持的 Anthropic 或 OpenAI 模型家族里，按复杂度和模型强弱选择。区域清单、网关本身的单价，以及 40% 到 50% 的测量设置，这两页都没有写。

猜测挂靠：访问控制、花费上限和请求路由在 D。这是云厂商的新管控和路由能力，并带有成本变化的说法，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-02：新建，status=open。
