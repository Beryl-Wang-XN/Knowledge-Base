---
title: Anthropic 与 GSA 扩大合作，政府客户 Claude 产品与 API 打 6 折
captured: 2026-10-28
from: intel
module: E-economics
business: true
status: merged
review_after:
entry: entries/E-economics/token-billing.md
sources:
  - name: Anthropic 新闻稿 Expanding our partnership with GSA
    url: https://www.anthropic.com/news/expanding-partnership-gsa
    tier: 一手
---

## 是什么

2026-10-27，Anthropic 宣布扩大与美国总务署（GSA）的合作。新协议给政府客户的 Claude Enterprise、Claude for Government 和 Claude API **40% 折扣**。官方写明：折扣第一次覆盖全部产品面，包括现在向 Anthropic 直接采购，以及未来几个月通过云厂商采购；并延伸到州、地方、部落和领地政府。机构没有最低消费承诺，按实际用量付费。官方估计这些折扣可为政府节省 10 亿美元。

同一篇还写了用量口径：约 500 家美国联邦、州和地方机构在用 Claude；Claude for Government 周活自 2 月起大约增长到 8 倍；联邦文职机构用量一年大约增长到 20 倍。Claude for Government 于 9 月 30 日一般可用，授权级别为 FedRAMP High。机构自建工具可通过 Amazon Bedrock 或 Google Cloud Vertex AI 使用 Claude；Bedrock 上为 FedRAMP High，部分模型在 AWS GovCloud 有 DoD IL4 / IL5 授权；Vertex AI 上为 FedRAMP High。Claude Enterprise 正在走 FedRAMP 20x 的 Moderate 授权。

这是政府渠道的价格，不是公开 API 标价。公开价有没有跟着变，这次没打开定价页，标 **待核实**。

猜测挂靠：E（成本与定价）。对标友商的政府折扣，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成定价条目，也不改模型档案。

## 处置记录

- 2026-10-28：新建，status=open。
- 2026-11-24：并入 `entries/E-economics/token-billing.md`。
