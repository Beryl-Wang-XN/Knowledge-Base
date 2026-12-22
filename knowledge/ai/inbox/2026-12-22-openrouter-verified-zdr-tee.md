---
title: OpenRouter 推出 Verified ZDR 和 :tee 加密推理，供应商分成四档
captured: 2026-12-22
from: intel
module: D
business: true
status: open
review_after:
entry:
sources:
  - name: OpenRouter 博客总述
    url: https://openrouter.ai/blog/securing-the-inference-supply-chain
    tier: 一手
  - name: OpenRouter 公告列表
    url: https://openrouter.ai/announcements
    tier: 一手
  - name: Verified ZDR 公告
    url: https://openrouter.ai/blog/announcements/verified-zdr/
    tier: 一手
  - name: TEE 公告
    url: https://openrouter.ai/blog/announcements/tee-encrypted-inference/
    tier: 一手
  - name: OpenRouter API changelog
    url: https://openrouter.ai/docs/changelog
    tier: 一手
---

## 是什么

OpenRouter 博客日期是 12/21/2026。同一天有一组供应商安全更新：对每个端点做金丝雀探测和指纹核对，新增 Verified ZDR，并允许在模型名后加 `:tee`，把请求只送到可信执行环境。公告列表把这几篇都标成 December 21, 2026。API changelog 页顶仍是 December 3, 2026，这组能力没有出现在那一页的 OpenAPI 差分里。

总述写金丝雀覆盖 1,436 个端点、88 家供应商，其中包括公开 ZDR 名单上的 1,162 个。探测钉在单个端点，并在普通流量里放入一次性陷阱。请求结束后仍有外连，就视为提示被留下并被使用。指纹核对看模型与检查点是否相符、有没有未披露的代理或分流，以及缓存是否隔离。

Verified ZDR 在标准 ZDR 之上，要求按 OpenRouter 的 ZDR 定义做每季度独立审计。第一家完成审计的是 Modal。大型云和第一方实验室也可以走第三方风险管理审查：总述点名 Google Vertex、Amazon Bedrock 和 OpenAI。Verified ZDR 对所有套餐免费。已有 ZDR 用户继续留在 Standard ZDR，只走 Verified 是可选开关。另一篇 Verified ZDR 公告写上线当天覆盖 127 个模型。

供应商分成四档：Provisional、Safety Retention、Standard ZDR、Verified ZDR。总述写这四档在 December 24 生效。供应商页同时列出分包商区域、数据中心区域、最近一次渗透测试日期，以及 SOC 2 和 ISO 27001 状态。

`:tee` 把请求只路由到在可信执行环境里跑该模型的供应商。总述写当天有 16 个模型带 TEE 端点，来自 NEAR AI、Cohere、Tinfoil 和 Chutes。也可以把 `provider.tee` 设成 `true`。OpenRouter 先核对飞地证明，再把请求加密到飞地密钥。没有可用的 TEE 端点时请求失败，不会回落到普通端点。TEE 请求在 OpenRouter 封存之前仍是明文，这不是从用户设备开始的端到端加密。OpenRouter 写它不存储 `:tee` 请求的提示或完成内容。TEE 与 ZDR 分开，叠在 ZDR 之上。

这组更新没有新的模型目录价。

猜测挂靠：路由、供应商分层和请求落点在 D。这是供应商平台的数据保留与路由变化，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-22：新建，status=open。
