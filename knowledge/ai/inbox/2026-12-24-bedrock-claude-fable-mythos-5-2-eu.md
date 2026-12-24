---
title: Bedrock 为 Claude Fable 5.2 和 Mythos 5.2 加上 EU 地理跨区推理
captured: 2026-12-24
from: intel
module: F
business: true
status: open
review_after:
entry:
sources:
  - name: AWS What's New
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/claude-fable-mythos-bedrock-eu/
    tier: 一手
  - name: AWS What's New RSS
    url: https://aws.amazon.com/about-aws/whats-new/recent/feed/
    tier: 一手
  - name: Bedrock Claude Fable 5.2 模型卡
    url: https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-fable-5-2.html
    tier: 一手
  - name: Bedrock Claude Mythos 5.2 模型卡
    url: https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-mythos-5-2.html
    tier: 一手
  - name: Amazon Bedrock 定价页
    url: https://aws.amazon.com/bedrock/pricing/
    tier: 一手
---

## 是什么

AWS What's New 的日期是 Dec 23, 2026。RSS 的 `pubDate` 是 Wed, 23 Dec 2026 16:00:00 GMT。公告写 Anthropic 的 Claude Fable 5.2 和 Claude Mythos 5.2 现在可以在 Amazon Bedrock 上用 Europe（EU）地理跨区推理。有欧洲数据驻留要求的客户，推理可以留在欧洲。发到 EU inference profile 的请求只路由到 EU 区域；没有驻留要求的工作负载仍可用全球跨区推理。Mythos 5.2 写成与 Fable 5.2 同一底层模型，只提供给通过 Anthropic Cyber 和 Life Sciences Verification Programs 的组织。公告没有写单价。

Fable 5.2 模型卡的上线日仍是 November 9, 2026。上下文 1M token，最大输出 128K。输入文本和图像，输出文本。自适应思考一直开着，effort 为 low、medium、high、xhigh、max，默认 high。模型 ID `anthropic.claude-fable-5-2`，区内端点 URL 为 N/A。地理跨区 ID 有 `us.anthropic.claude-fable-5-2` 和 `eu.anthropic.claude-fable-5-2`，全球是 `global.anthropic.claude-fable-5-2`。EU 源区包括 Frankfurt、Zurich、Stockholm、Milan、Spain、Ireland、London、Paris。London 的目标区含 London 自己。要用这款模型，数据保留模式要设成 `aws_review`。输出 token 的配额消耗按 10 倍计。服务档只有 Standard。不支持 batch inference。

Mythos 5.2 模型卡同样是 November 9, 2026 上线，标成 Preview / Beta Service。上下文 1M，最大输出 128K，默认 effort high。模型 ID `anthropic.claude-mythos-5-2`，地理跨区 ID 有 `us.anthropic.claude-mythos-5-2` 和 `eu.anthropic.claude-mythos-5-2`，全球是 `global.anthropic.claude-mythos-5-2`。EU 源区与 Fable 相同。数据保留模式要设成 `aws_review` 或 `provider_data_share`。输出配额按 2.5 倍计。

Bedrock 定价页这次打开后没有抽出 Fable 5.2 和 Mythos 5.2 的单价，Bedrock 侧标价待核实。区域对照页的勾选这次没有抽出来，可用区域以两张模型卡的 EU 表为准。11 月 10 日 inbox 已记过 Fable 5.2 与 Mythos 5.2 发布，以及当时 AWS 机器学习博客写的 Bedrock 上架，这一条只记 12 月 23 日的 EU 地理跨区。

猜测挂靠：Bedrock 这个供应渠道在 F。这是供应商的区域上架，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-24：新建，status=open。
