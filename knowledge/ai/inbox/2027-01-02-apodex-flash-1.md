---
title: Apodex 在 1 月 1 日开放 Flash 1.0 API，刊例 $0.15 / $0.60，Artificial Analysis 尚无模型页
captured: 2027-01-02
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: Apodex Flash 1.0 产品页
    url: https://www.apodex.com/flash
    tier: 一手
  - name: Apodex 官网
    url: https://www.apodex.com/
    tier: 一手
  - name: Apodex API 平台首页
    url: https://platform.apodex.ai/
    tier: 一手
  - name: Apodex API 模型文档
    url: https://platform.apodex.ai/docs/models
    tier: 一手
  - name: Apodex API 定价页
    url: https://platform.apodex.ai/docs/pricing
    tier: 一手
  - name: Apodex 公开定价接口
    url: https://api.apodex.ai/v1/pricing
    tier: 一手
  - name: Artificial Analysis changelog
    url: https://artificialanalysis.ai/changelog
    tier: 一手
  - name: Artificial Analysis Apodex Flash 1.0 模型页
    url: https://artificialanalysis.ai/models/apodex-flash-1-0
    tier: 一手
  - name: OpenRouter Models API
    url: https://openrouter.ai/api/v1/models
    tier: 一手
---

## 是什么

Apodex 产品页写 Apodex Flash 1.0 从 2027 年 1 月 1 日起，在支持的地区通过 Apodex API 提供。官网首页和 API 平台首页都把这款写成面向科学发现的基础模型，并写公开基准是强化学习前的基线，线上 API 已提供完整强化学习版本，Artificial Analysis 正在复测。

产品页规格写 Mixture-of-Experts，总参数大约 2000 亿，每个 token 大约激活 70 亿。API 平台首页写成 200B 总参、约 7B 激活。调用名是 `apodex-flash-1.0`。模型文档写上下文 1,048,576，流式最大输出 262,144，非流式上限 32,768。平台首页把最大输出写成 256K，并注明流式、同步 32K。文档写推理默认开启，文本输入输出；远程媒体 URL 会返回 400。旧调用名 `apodex-1.1` 会转到 `apodex-flash-1.0`。接口兼容 OpenAI 与 Anthropic 协议，Base URL 是 `https://api.apodex.ai/v1`。

定价页、模型文档和公开定价接口都写成每百万 token 输入 $0.15、缓存输入 $0.003、输出 $0.60。文档写 1M 上下文全程按 1 倍计价，没有长上下文加价。产品页写这些价格对齐 DeepSeek 在 2026 年 12 月 29 日公布的 DeepSeek V4.1 Flash 非高峰 API 价，并且全天同一单价、没有高峰加价。公开定价接口这次还列出 `apodex-1-1-deep-research` 为 $5 / $20，`apodex-1-1-deep-solve` 为 $5 / $25；这两款不是这次 Flash 发布的主体，单价先记下。工具调用另计：`web_search` $5.00 / 千次，`web_fetch` $6.00 / 千次，`read_image` $5.00 / 千次。

产品页和平台首页列出的分数都标明是强化学习前基线，并写这些是 Artificial Analysis 的初步结果。表上 Apodex Flash 1.0（pre-RL）的 FrontierPhysics 为 4.00%，Terminal-Bench 4.1 为 43.00%，Terminal-Bench-Science 0.1 为 24.00%，AutomationBench 为 74.00%，FrontierCode 2.0 为 27.00%，AA Index 为 31.00。同一张表把 DeepSeek V4.1 Flash（1017 Max）的 AA Index 写成 31.37。这些对照分数来自厂商页，不是这次从 Artificial Analysis 模型页核对到的。产品页写计划在 2027 年 1 月发布技术报告。

这次打开 Artificial Analysis changelog，最新一节仍是 31 Dec 2026 的 Grok 5，没有 Apodex。`https://artificialanalysis.ai/models/apodex-flash-1-0` 返回 404。OpenRouter Models API 没有 Apodex。Hugging Face 按 apodex 搜索，最新可见仓库仍是 2026-12-15 的社区量化，没有 Flash 1.0 官方权重。权重是否开源待核实。

猜测挂靠：新模型和公开刊例，在 G。有目录价，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2027-01-02：新建，status=open。
