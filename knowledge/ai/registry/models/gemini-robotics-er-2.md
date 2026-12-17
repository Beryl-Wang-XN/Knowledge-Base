---
# ① 身份
name: Gemini Robotics ER 2
vendor: Google
version: gemini-robotics-er-2-preview
release_date: 2026-10-27
license: 闭源
modality: [文本, 图像, 视频, 音频]

# ② 技术规格
params: null
architecture: null
context_window: 131072
precision: null

# ③ 能力评估
scores:
  lmarena_elo: null
  reasoning: null
  coding: null
  math: null
  chinese: null
good_at: [机器人空间推理, 长程任务编排, 多机器人协作]
reputation: "Google Cloud 文档把它写成基于 Gemini 3.5 Flash 的视觉语言模型，预览阶段，面向机器人所处环境的推理。"

# ④ 商业属性
pricing:
  input: null
  output: null
  currency: USD
  unit: 每百万 token
our_price: null
cost: null
gross_margin: null

# ⑤ 运营属性
supplier: Google Cloud
deploy_mode: API
latency_ttft: null
stability: Preview
call_volume: ""
rate_limit: "默认每项目 250 RPM，随配额档在 200 到 300"

sources:
  - name: Google Cloud 文档 Gemini Robotics ER 2
    url: https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/gemini/robotics-er-2
    tier: 一手
    verified: 2026-11-30
  - name: Google Cloud 博客 Gemini Robotics ER 2
    url: https://cloud.google.com/blog/products/ai-machine-learning/gemini-robotics-embodied-reasoning-2-is-now-available-on-google-cloud
    tier: 一手
    verified: 2026-11-30
updated: 2026-11-30
---

## 概述

2026-10-27，`gemini-robotics-er-2-preview` 在 Gemini Enterprise Agent Platform 进入 Preview。文档页页脚写最后更新 2026-11-24 UTC。模型基于 Gemini 3.5 Flash，输入是文本、图像、视频和音频，输出是文本。输入上限 131,072 token，输出上限 65,536 token。区域是 global，消费方式是 Standard PayGo。默认配额每个项目每分钟 250 次请求，并写明会随项目配额档落在 200 到 300 RPM。

文档写它做的是环境推理：空间推理、指向、仪表读数、机器人视频理解，以及多步的机器人和工具编排。GenerateContent 和 Count Tokens 可用。Interactions API、Gemini Live API、Chat Completions API、调优、批量推理和预留吞吐，这一页写成不支持。预览条款写客户可以把生成结果用于生产或商业用途，同时写明 Pre-GA 按「as is」提供，支持有限。

同日博客把它放在 Gemini 平台的公开预览，角色是机器人的高层规划：跨机械臂到人形的本体，编排底层动作模型和硬件 API，并带安全护栏。价格页这次没有打开，输入和输出单价没有准确数据。不进旗舰价表。

## 选型建议 ★

机器人规划、看视频再决定下一步，可以用这个预览 ID 做对照。报价前要补每百万 token 的价格。它输出的是文本，底层动作模型仍在这一层之外。我方售价和成本没有准确数据。

## 变更记录

| 日期 | 变更 |
|---|---|
| 2026-11-30 | 建档。规格来自 Google Cloud 文档，定位来自同日博客。价格没有准确数据。不进旗舰价表。 |
