---
title: 蚂蚁百灵上线 Ling-3.3-flash API，刊例 ¥2.20 / ¥8.80 / 缓存 ¥0.22
captured: 2026-12-27
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: 蚂蚁百灵更新日志
    url: https://developer.ant-ling.com/zh-CN/docs/getting-started/changelog
    tier: 一手
  - name: Ant Ling Changelog
    url: https://developer.ant-ling.com/en/docs/getting-started/changelog
    tier: 一手
  - name: 蚂蚁百灵定价
    url: https://developer.ant-ling.com/zh-CN/docs/models/price/
    tier: 一手
  - name: Ant Ling Pricing
    url: https://developer.ant-ling.com/en/docs/models/price
    tier: 一手
  - name: 蚂蚁百灵 Ling 模型页
    url: https://developer.ant-ling.com/zh-CN/docs/models/ling
    tier: 一手
  - name: Ant Ling API Overview
    url: https://developer.ant-ling.com/en/docs/api-reference/
    tier: 一手
  - name: Ant Ling OpenAI Compatible API
    url: https://developer.ant-ling.com/en/docs/api-reference/chat/openai
    tier: 一手
  - name: Ant Ling Anthropic Compatible API
    url: https://developer.ant-ling.com/en/docs/api-reference/chat/anthropic
    tier: 一手
  - name: Ant Ling Multimodal Understanding
    url: https://developer.ant-ling.com/en/docs/tutorials/multimodal-understanding
    tier: 一手
  - name: Ant Ling Rate Limits
    url: https://developer.ant-ling.com/en/docs/api-reference/api-guide/queries-per-second/
    tier: 一手
  - name: Ant Group 新闻稿
    url: https://www.antgroup.com/en/news-media/press-releases/1798263000000
    tier: 一手
  - name: OpenRouter inclusionAI
    url: https://openrouter.ai/inclusionai
    tier: 一手
  - name: OpenRouter Models API
    url: https://openrouter.ai/api/v1/models
    tier: 一手
  - name: Artificial Analysis Ling 3.3 Flash 模型页
    url: https://artificialanalysis.ai/models/ling-3-3-flash
    tier: 一手
---

## 是什么

蚂蚁百灵中文更新日志在 2026 年 12 月 26 日新增一节：开源并上线 Ling-3.3-flash。同一节写模型拥有 560B 总参数，每个 Token 激活 25B，原生支持 1M 上下文，可通过 Chat Completions 或 Messages 传入文本和图片。英文 changelog 同日写 Released Ling-3.3-flash，并写 Send text and images through Chat Completions or Messages。中英文页的 Last updated 都是 December 26, 2026。上一节仍是 2026 年 11 月 27 日的 Ming-Image-0.2-Design。

中英文定价页都把 Ling-3.3-flash 标成最新一代原生多模态版。刊例是输入 ¥2.20、输出 ¥8.80、缓存读取 ¥0.22，单位都是每百万 token。同一张表里 Ling-3.2-flash 仍是 ¥2.00 / ¥6.00 / 缓存 ¥0.40。定价页 Last updated 是 December 26, 2026。页上另列 OpenRouter 与 ZenMux 的美元价，Ling-3.3-flash 写成 $0.35 / $1.40 / 缓存 $0.035，并注明以各平台官方价格为准。这次打开 OpenRouter 的 inclusionAI 供应商页，最新可见仍是 Ling 3.2 系列；Models API 在 2026-12-25 之后没有新模型，列表里没有 Ling-3.3-flash；`https://openrouter.ai/inclusionai/ling-3.3-flash` 返回 404。ZenMux 的 inclusionAI 页这次也没有 Ling-3.3-flash。第三方美元价是否已经可调用，待核实。

模型页写 Ling-3.3-flash 在百灵平台支持文本和图片输入，不支持视频理解；需要视频时页上建议改用 Ling-3.2-flash。API Overview 把调用名写成 `Ling-3.3-flash`，上下文 1M，并写同时支持 OpenAI 兼容的 `/v1/chat/completions` 和 Anthropic 兼容的 `/anthropic/v1/messages`。OpenAI 兼容接口的请求地址是 `https://api.ant-ling.com/v1/chat/completions`。Anthropic 兼容接口的请求地址是 `https://api.ant-ling.com/anthropic/v1/messages`，`max_tokens` 默认 32000。两份接口说明里，`thinking` 参数都只写支持 3.0、3.1、3.2 系列，没有点名 3.3。多模态说明写图片只接受 Base64，格式 JPEG、PNG，单张不超过 `16384 * 784` 像素，单次最多 40 张，请求体上限 32 MiB。FAQ 写 Ling Studio Open API 的 QPS 上限是 2；限流页写同步调用超时 90 秒。最大输出长度这次没有单独规格表，待核实。

Ant Group 英文新闻稿日期是 December 26, 2026，标题写开源 Ling-3.3-flash。稿内 API 价格写成每百万输入 2.2 元、输出 8.8 元、缓存输入 0.22 元，与定价页一致。稿内还写 MIT、560B / 25B、1M，以及 Artificial Analysis Intelligence Index v5.1.1 得分 41。新闻稿写权重支持文本、图像和视频；这与百灵平台 API「不支持视频理解」不是同一句话，不合成。Artificial Analysis 模型页这次仍写 No publicly available API，价格栏是空的，FAQ 仍把发布日写成 December 25, 2026。12 月 26 日的 inbox 已记过 Hugging Face 开源权重和当时没有公开 API，这一条只记 12 月 26 日的官方 API 上线与刊例。百炼中文上架页最新节仍是 2026-12-25，没有 Ling-3.3-flash。

猜测挂靠：可调用渠道和目录价在 G。这是已记开源模型的官方 API 与价格，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-27：新建，status=open。
