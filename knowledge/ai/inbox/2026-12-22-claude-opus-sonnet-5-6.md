---
title: Claude Opus 5.6 与 Sonnet 5.6 上线，标价仍是 $4/$20 和 $2/$10
captured: 2026-12-22
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: Anthropic 发布稿
    url: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
    tier: 一手
  - name: Claude Platform 发布说明
    url: https://platform.claude.com/docs/en/release-notes/overview
    tier: 一手
  - name: Claude 模型总览
    url: https://platform.claude.com/docs/en/about-claude/models/overview
    tier: 一手
  - name: Claude Platform 定价页
    url: https://platform.claude.com/docs/en/about-claude/pricing
    tier: 一手
  - name: Artificial Analysis 文章
    url: https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6
    tier: 一手
  - name: Artificial Analysis changelog
    url: https://artificialanalysis.ai/changelog
    tier: 一手
  - name: OpenRouter Claude Opus 5.6
    url: https://openrouter.ai/anthropic/claude-opus-5.6
    tier: 一手
---

## 是什么

Anthropic 发布稿日期是 Dec 21, 2026。当天放出 Claude Opus 5.6 和 Claude Sonnet 5.6。调用名分别是 `claude-opus-5-6` 和 `claude-sonnet-5-6`。发布稿写两款都按前代同一 token 价：Opus 5.6 输入 $4 / 百万 token、输出 $20 / 百万 token；Sonnet 5.6 输入 $2 / 百万 token、输出 $10 / 百万 token。两款思考都一直开着，关掉会返回错误。Sonnet 5.6 成为 claude.ai 免费档的默认模型。Claude Platform 发布说明同一天列出这两款，单价与发布稿一致，并写两款都上了 Claude API、Amazon Bedrock、Claude Platform on AWS、Claude Models on Google Cloud（Anthropic managed 与 Google managed）和 Microsoft Foundry。

模型总览把 Opus 5.6 和 Sonnet 5.6 的上下文都写成 1M token，最大输出 128K，输入是文本和图像，输出是文本。思考都是 Adaptive 且 always on。默认 effort：Opus 5.6 是 `medium`，Sonnet 5.6 是 `medium`。可靠知识截止和训练数据截止都写成 Oct 2026。退役不早于 December 21, 2027。Bedrock ID 分别是 `global.anthropic.claude-opus-5-6` 和 `global.anthropic.claude-sonnet-5-6`。定价页与总览一致：Opus 5.6 输入 $4、输出 $20、5 分钟缓存写 $5、1 小时缓存写 $8、缓存命中 $0.20；Sonnet 5.6 输入 $2、输出 $10、5 分钟缓存写 $2.50、1 小时缓存写 $4、缓存命中 $0.10。同一页 Opus 5.5 和 Sonnet 5.5 的这几档与 5.6 相同。Batch 表里 Opus 5.6 是 $2 / $10，Sonnet 5.6 是 $1 / $5。Fast mode 表里 Opus 5.6 是 $8 / $40，与 Opus 5.5 相同。发布稿写 Fast mode 已在 Google Cloud 上对 Opus 5.6 开放，原生 Claude Platform 即将推出，速度最多 2.5 倍。Google Cloud 托管侧的 Fast mode 单价由 Google Cloud 定，这次没打开。

发布说明还写了迁移注意：Opus 5.6 默认要 30 天数据保留，除非组织有资格用零数据保留。从 5.5 过来的代码如果改 system prompt、tools 或更早的消息，可能在 5.6 上断开。思考摘要改到推理结束后才到。Sonnet 5.6 默认 effort 是 `medium`，若依赖 Sonnet 5.5 的 `high` 默认，要显式设定。比 Claude 5.5 更新的模型上，结构化输出或严格工具调用可能以新的 stop reason `schema_enforcement_failed` 结束。同一天还有 Claude Academy 报名只读 Admin API（`read:academy`，HIPAA readiness 组织不可用），以及 beta 的 thinking titles：流式请求把 `thinking.display` 设成 `"titles"`，并带 `thinking-display-titles-2026-12-01`。claude.com changelog 同日还有 Duet 可选模型和 effort、3D Builds beta，这些是客户端，不并进规格。发布稿写节日期间符合条件的付费计划用量上限最多到 2 倍，从 12 月 21 日到 1 月 3 日下午 4 点 PT，这是订阅额度，不是 API 标价。

Artificial Analysis 文章也是 December 21, 2026。Opus 5.6（max）在 Intelligence Index 上是 65，比上一名 Fable 5.2 高 3 分，比 Opus 5.5 高 10 分。Opus 5.6（low）是 59，高于 Opus 5.5（max）的 55。xhigh 与 Fable 5.2（max）同分，任务费用写成 $3.35 对 $32.63，大约是一成。low 的任务费用 $1.42 对 Opus 5.5（max）的 $12.22。Sonnet 5.6（xhigh）比 Opus 5.5（max）高 2 分，任务费用 $2.80 对 $12.22。文章写标价未变，节省来自每任务更少的 token。上下文 1M，输入文本和图像。effort 五档是 low、medium、high、xhigh、max，评测开了 Anthropic 的 default fallback。changelog 同日列出 Opus 5.6 max/xhigh/high/medium/low 为 65 / 62 / 61 / 59 / 59，Sonnet 5.6 max/xhigh/high/medium/low 为 59 / 57 / 54 / 49 / 46。文章写 Opus 5.6（max）Terminal-Bench 4.1 是 73%，FrontierCode-AA 2.0 是 51%，AutomationBench-AA 是 92%。Terminal-Bench-Science 是 78%，FrontierPhysics 是 34%，两项仍落后 GPT-6.3 Astra。Claude Code 里 Opus 5.6（max）的 Coding Agent Index 是 60，Sonnet 5.6（max）是 57。AA-Briefcase 上 Opus 5.6 是 1758 Elo，低于 Opus 5.5 的 1789；Sonnet 5.6 是 1732，低于 Sonnet 5.5 的 1804。GDP.pdf 上 Opus 5.6 all-pass 42% 对 Opus 5.5 的 39%，Sonnet 5.6 是 39% 对 44%。AA-Omniscience 上 Opus 5.6（max）幻觉率 31%，Opus 5.5 是 50%；准确率 76% 对 66%。Sonnet 5.6（max）幻觉率 35%，准确率 72%。

Anthropic 发布稿自己的表把 AA Intelligence Index v5.1 写成 Opus 5.6 为 65、Sonnet 5.6 为 59，与 AA 文章一致。同一张表的 AutomationBench 1.5 写成 Opus 5.6 为 63.0%、Sonnet 5.6 为 50.0%，和 AA 的 92% 不是同一套跑法，不并进 AA。发布稿 Terminal-Bench 4.1 写成 Opus 5.6 为 73.0%，与 AA 的 73% 一致。发布稿里其余自测分数不并进 AA。

OpenRouter 模型页把 Released 写成 Dec 21, 2026。调用名 `anthropic/claude-opus-5.6`。标价输入 $4 / 百万 token、输出 $20 / 百万 token，缓存读 $0.20，缓存写 $5，1 小时缓存写 $8。上下文 1,000,000，最大完成 128,000。托管方列出 Anthropic、Claude Platform on AWS、Google Vertex、Azure，以及仅 BYOK 的 Amazon Bedrock。页上的加权成交价、延迟和吞吐是监测值，不当目录价。EU 区内 Vertex 行写成 $4.40 / $22.00，那是 OpenRouter 转售行，不是 Anthropic 定价页。Sonnet 5.6 的 OpenRouter 页这次没打开。

猜测挂靠：模型身份、规格和目录价在 G。这是新模型和与前代相同的 token 价，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-22：新建，status=open。
