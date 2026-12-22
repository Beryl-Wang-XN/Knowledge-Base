---
title: Claude Opus 5.6 与 Sonnet 5.6 进入 Amazon Bedrock，GovCloud 同步上架
captured: 2026-12-22
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: AWS What's New Claude 5.6 on AWS
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/claude-sonnet-opus-5-6-aws/
    tier: 一手
  - name: AWS What's New Claude 5.6 GovCloud
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/claude-sonnet-opus-5-6-govcloud/
    tier: 一手
  - name: Amazon Bedrock 文档历史
    url: https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-ug-doc-history.html
    tier: 一手
  - name: Bedrock Claude Opus 5.6 模型卡
    url: https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-opus-5-6.html
    tier: 一手
  - name: Bedrock Claude Sonnet 5.6 模型卡
    url: https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-sonnet-5-6.html
    tier: 一手
  - name: AWS What's New RSS
    url: https://aws.amazon.com/about-aws/whats-new/recent/feed/
    tier: 一手
---

## 是什么

AWS What's New 的发布日是 Dec 21, 2026。商业区公告写 Claude Sonnet 5.6 和 Claude Opus 5.6 已在 AWS 上提供，入口有 Amazon Bedrock 和 Claude Platform on AWS。GovCloud 公告写两款已在 AWS GovCloud（US-West）和 AWS GovCloud（US-East）的 Amazon Bedrock 上提供；Sonnet 5.6 一般可用，Opus 5.6 面向符合条件的客户。RSS 里商业区条目和 GovCloud 条目的时间分别落在 12 月 21 日。What's New 没有写单价。

Bedrock 用户指南文档历史把日期写成 December 21, 2026。两款都在 `bedrock-runtime` 上，经 US、AWS GovCloud（US）和 Global 跨区推理提供。Sonnet 5.6 另外有 India 地理跨区推理。Opus 5.6 要求 `aws_review` 数据保留模式，并由 Enterprise Frontier Safeguards 覆盖；Sonnet 5.6 在走 Cyber Verification Program 时被覆盖。

Opus 5.6 模型卡的上线日是 December 21, 2026，EOL 不早于 December 21, 2027。上下文 1M token，最大输出 128K。输入是文本和图像，输出是文本。自适应思考一直开着，effort 为 low、medium、high、xhigh、max，默认 medium。知识截止 October 2026。模型 ID `anthropic.claude-opus-5-6`，US 跨区 `us.anthropic.claude-opus-5-6`，全球 `global.anthropic.claude-opus-5-6`。区内推理不支持。服务档只有 Standard。输出 token 的配额消耗按 10 倍计。GovCloud 上 Opus 5.6 只对符合 Enterprise Frontier Safeguards 的客户以 ZDR 提供。

Sonnet 5.6 模型卡同样是 December 21, 2026 上线，EOL 不早于 December 21, 2027。上下文 1M，最大输出 128K，思考一直开着，默认 effort medium，知识截止 October 2026。模型 ID `anthropic.claude-sonnet-5-6`，跨区 ID 有 `us.anthropic.claude-sonnet-5-6`、`in.anthropic.claude-sonnet-5-6` 和 `global.anthropic.claude-sonnet-5-6`。India 地理推理的源区是 Mumbai 和 Hyderabad。输出配额同样按 10 倍计。

Bedrock 定价页这次打开后没有抽出 Opus 5.6 和 Sonnet 5.6 的单价，Bedrock 侧标价待核实。Anthropic 自己的目录价见同日另一条 inbox。

猜测挂靠：供应商上架和模型 ID 在 G。这是云厂商上架，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-22：新建，status=open。
