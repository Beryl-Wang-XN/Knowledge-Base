---
# ① 身份
name: GPT-6.1 Terra
vendor: OpenAI
version: gpt-6.1-terra
release_date: 2026-10-26
license: 闭源
modality: [文本, 图像]

# ② 技术规格
params: null
architecture: null
context_window: null
precision: null

# ③ 能力评估
scores:
  lmarena_elo: null
  reasoning: null
  coding: null
  math: null
  chinese: null
good_at: [视觉理解, computer use, 大批量文书]
reputation: "OpenAI 把 GPT-6.1 Terra 写成效率档。标准 API 价低于同文对照的 GPT-5.6 Terra 和 GPT-6.1 Sol。上下文长度这篇博客没有写。"

# ④ 商业属性
pricing:
  input: 1
  cached_input: 0.05
  output: 5
  currency: USD
  unit: 每百万 token
our_price: null
cost: null
gross_margin: null

# ⑤ 运营属性
supplier: OpenAI
deploy_mode: API
latency_ttft: null
stability: ""
call_volume: ""

sources:
  - name: OpenAI《Introducing GPT-6.1 Terra》
    url: https://openai.com/index/introducing-gpt-6-1-terra/
    tier: 一手
    verified: 2026-11-24
updated: 2026-11-24
---

## 概述

2026-10-26，OpenAI 发布 GPT-6.1 Terra，API 名 `gpt-6.1-terra`。博客把它放在效率档：视觉理解、computer use 和写作一起做，面向大批量职业任务。ChatGPT Work 和 Codex 里，Plus、Pro、Enterprise、Edu 可用。

这篇博客的标准 API 价是每百万 token 输入 $1、缓存输入 $0.05、输出 $5。正文写标准价比 GPT-5.6 Terra 和 GPT-6.1 Sol 低 50%。缓存写入价、上下文长度、最大输出，这篇没有写，没有准确数据。不改 `openai-gpt.md` 里已经核实的 GPT-5.6 Sol 牌价，也不放进旗舰对比表。

## 厂商自己的评测

以下都是这篇博客的数字，不是本库复现。

- 内部易错提示：低推理力度错误率从 GPT-5.6 Terra 的 53.6% 降到 16.7%；最大力度降到 4.3%。
- Terminal-Bench 4.0，最大力度解题率 50.3%，对照 GPT-5.6 Terra 已公布的 21.5%。博客写最复杂的编程任务仍更适合 GPT-6.1 Sol 和 GPT-6 Astra。
- Preparedness 里，网络安全达到 Critical。生物与化学的分级这次没有在博客正文里看到，没有准确数据。

OpenRouter 和 Artificial Analysis 上的上下文、cache write、Flex、Fast、Batch 价，这次没有当作官方牌价写入。

## 选型建议 ★

大批量、要看画面或操作电脑的任务，可以用这组 $1 / $5 做对照。报价前仍要补上下文长度和缓存写入价。我方售价和成本没有准确数据。

## 变更记录

| 日期 | 变更 |
|---|---|
| 2026-11-24 | 建档。标准价来自发布博客。不进旗舰价表，不改 GPT-5.6 Sol。 |
