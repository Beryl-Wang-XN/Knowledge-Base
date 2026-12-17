---
# ① 身份
name: Gemini 4 Carbon
vendor: Google
version: null
release_date: 2026-10-28
license: 闭源
modality: [多模态]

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
good_at: [网络安全, 长程工程任务, 编码与智能体]
reputation: "Google 博客称它是 Gemini 4 Argon 之后的前沿模型，发布时仍在向受信任伙伴铺开。"

# ④ 商业属性
pricing:
  input: 2
  output: 10
  currency: USD
  unit: 每百万 token
  introductory: true
  standard_input: 4
  standard_output: 20
our_price: null
cost: null
gross_margin: null

# ⑤ 运营属性
supplier: Google
deploy_mode: 限量预览
latency_ttft: null
stability: ""
call_volume: ""

sources:
  - name: Google 博客 Introducing Gemini 4 Carbon
    url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-carbon/
    tier: 一手
    verified: 2026-11-30
updated: 2026-11-30
---

## 概述

2026-10-28，Google 宣布 Gemini 4 Carbon。2026-11-30 再次打开的这篇博客仍写：它接在两周前的 Gemini 4 Argon 之后，强项是网络安全和长程任务。公开范围写的是美国政府自愿预发布测试、一部分网络安全防御方，以及经 Fairwind Program 逐步给更多受信任伙伴。博客写仍在收反馈、改护栏，之后再给开发者、企业和消费者。

价格写在同一篇。入门价与 Argon 相同：每百万 token 输入 $2、输出 $10，缓存输入相对输入价打 95% 折（原文是 95% off）。脚注写入门期结束后适用输入 $4、输出 $20。截止日期这篇没有写。入门期结束之后的缓存价，脚注没有单列，没有准确数据。API 模型 ID、上下文长度、接口接受哪些输入模态，这篇没有列成规格。博客只把多模态理解写成能力改进的一个方向。

博客引用 Artificial Analysis Intelligence Index v5.0 第 1 名，分数 59。同文还有 SEC-bench Pro 88.2%、ExploitGym 54.8%、CWE-bench 71.0%。这些是博客里的分数，不是本库复现。Artificial Analysis 文章今天没有打开，不把那边的上下文、缓存单价和任务成本写进来。不进旗舰价表，也不改已经记下的其他 Gemini 牌价。

## 选型建议 ★

拿它和 Argon 对照时，先分清手里的是入门价 $2 / $10，还是入门期结束后的 $4 / $20。缓存折扣原文写在入门价那一句上。API ID、上下文和入门期截止日补齐之前，不进默认定价表。我方售价和成本没有准确数据。

## 变更记录

| 日期 | 变更 |
|---|---|
| 2026-11-30 | 建档。价格和发布范围来自 Google 博客。入门期截止日、API ID、上下文没有准确数据。不进旗舰价表。 |
