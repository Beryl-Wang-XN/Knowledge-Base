---
title: Bedrock 在 bedrock-runtime 上把 Web Search 开放给 OpenAI 的 GPT 模型
captured: 2026-12-08
from: intel
module: D-serving
business: true
status: open
review_after:
entry:
sources:
  - name: AWS What's New
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/bedrock-web-search-runtime/
    tier: 一手
---

## 是什么

AWS What's New 的时间是 Mon, 07 Dec 2026 15:11:00 GMT。Web Search on Amazon Bedrock 现在可以在 `bedrock-runtime` 端点上用于 Bedrock 已支持的全部 OpenAI GPT frontier 模型。公告写，Web Search 原先已经可以在 `bedrock-mantle` 端点上用。现在不必换端点，也能给跑在 `bedrock-runtime` 上的应用加网页接地，并可以配合跨区域推理把请求路由到多个 AWS 区域以提高吞吐。

公告写，Web Search 是内置的服务端工具，搜索全程在 AWS 内完成，数据不出 AWS，数据驻留留在受保护的 AWS 环境里。它包含域名过滤和用户位置，支持英语、西班牙语、法语、德语、意大利语和日语。11 月 21 日那条已经记下 Bedrock Web Search 增加这些语言，这一条不把语言名单再写成一次新发布。

索引写成数十亿份持续更新的文档，外加一份已核实事实的知识图谱。返回的是语义片段，不是原始网页，以便放进模型上下文并降低延迟。在 OpenAI Responses API 请求里加上这一个工具后，Bedrock 在服务端完成搜索，并返回带引用的接地回答。公告没有列出具体模型 ID。

一般可用，经 US 和 Global 跨区域推理配置。鉴权、工具调用和 AWS CloudTrail 日志留在源区域。模型推理跑在所选推理配置允许的区域。单价这次没有打开定价页。同日的新 Bedrock 控制台是界面改版，不并进这一条。12 月 4 日的 GLM 5.4 上架不补记。

猜测挂靠：推理接入层上的检索工具在 D。这是云厂商能力，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-08：新建，status=open。
