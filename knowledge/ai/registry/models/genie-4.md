---
# ① 身份
name: Genie 4
vendor: Google DeepMind
version: null
release_date: 2026-10-27
license: 闭源
modality: [文本, 视频, 音频]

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
good_at: [实时可交互世界模拟, 机器人与智能体的模拟环境]
reputation: "2026-10-27 的 Google 博客把它写成研究中的世界模型，先给受信任测试者。"

# ④ 商业属性
pricing:
  input: null
  output: null
  currency: USD
our_price: null
cost: null
gross_margin: null

# ⑤ 运营属性
supplier: Google DeepMind
deploy_mode: 研究预览
latency_ttft: null
stability: 受信任测试者
call_volume: ""

sources:
  - name: Google 博客 Introducing Genie 4
    url: https://blog.google/innovation-and-ai/models-and-research/google-deepmind/introducing-genie-4/
    tier: 一手
    verified: 2026-11-30
updated: 2026-11-30
---

## 概述

2026-10-27，Google 宣布 Genie 4，定位是实时、可交互的世界模拟。博客写画面和音频一起生成，音频包括环境声、音乐和可交互对白。进行中可以用自然语言改场景，例如移动相机、改天气或加入人物。Gemini Omni 把模拟锚在真实外观和行为上，其他 Gemini 模型负责连贯。

博客写已经开始向有限的受信任测试者铺开，接下来会到 Google AI Ultra 订阅用户的 Project Genie，以及 Gemini API 和 AI Studio 的早期合作方。它把模拟写成机器人和智能体的安全训练环境，也写成影视、新闻、游戏和制造里的创作工具。

价格、上下文、API 模型 ID，这篇博客没有写，没有准确数据。DeepMind 博客正文今天没有解开，水印和长会话漂移没有从那一页抄过来。不进旗舰价表。

## 选型建议 ★

把它当成世界模拟的研究预览，而不是已经能按 token 报价的生成 API。机器人或智能体要拿它做训练环境，先确认自己是否在受信任测试者或早期 API 合作方里。我方售价和成本没有准确数据。

## 变更记录

| 日期 | 变更 |
|---|---|
| 2026-11-30 | 建档。范围和分层来自当天仍在线上的 Google 博客。价格和 API 规格没有准确数据。不进旗舰价表。 |
