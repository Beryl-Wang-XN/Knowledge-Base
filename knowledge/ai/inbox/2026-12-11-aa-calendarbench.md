---
title: Artificial Analysis 发布 AA-CalendarBench v0.1
captured: 2026-12-11
from: intel
module: G
business: false
status: open
review_after:
entry:
sources:
  - name: Artificial Analysis changelog
    url: https://artificialanalysis.ai/changelog
    tier: 一手
  - name: AA-CalendarBench v0.1
    url: https://artificialanalysis.ai/articles/aa-calendarbench
    tier: 一手
---

## 是什么

Artificial Analysis changelog 和文章都是 December 10, 2026。AA-CalendarBench v0.1 让模型当一天高管助手：处理冲突的会议、查找事实、改日历、写邮件。13 个不公开场景，每个跑 5 次，单次最多 100 轮，跑在他们的开源 harness Stirrup 上。工具按 Google Calendar 和 Gmail 的 MCP 建模，另加一个离线 shell。主指标是 pass^5：五次都通过的场景占比。一次通过要拿到至少 90% 的分数，且没有硬失败，例如泄露秘密。日历由代码回放工具调用后检查。邮件由 Gemini 4 Hydrogen (low) 按准则做是非判断，并检查泄密。硬失败把该次记 0。出错的一次算失败。

文章写的领先结果：GPT-6.2 Astra (max)、Claude Opus 5.5 (max)、Claude Fable 5.2 (max)、Claude Sonnet 5.5 (max) 的 pass^5 都是 84.6%。费用前沿从 Muse Ember 1.1 (max) 的每任务 $0.03，到 GPT-6.2 Astra (max) 的 $1.52。GPT-6.2 Sol (medium) 是 69.2%、$0.27；Sol (max) 是 76.9%、$0.40。Muse Ember 1.1 (max) 的 pass^5 是 30.8%，Muse Ember (xhigh) 是 0%。API 默认档里，Claude Fable 5.2 (high) 单独领先，84.6%；Claude Opus 5.5 (medium) 是 38.5%。Claude Sonnet 5.5 从 high 的 7.7% 到 max 的 84.6%，文章写 max 的推理 token 是 high 的 8 倍。腾讯 Hy4 平均分 68%，pass^5 是 7.7%。各模型的完整名次表留在原文。

猜测挂靠：能力评估在 G。这是新的评测，不是目录价，`business: false`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-11：新建，status=open。
