---
title: Artificial Analysis 发布 ATLAS-Finance-AA
captured: 2026-12-15
from: intel
module: G
business: false
status: open
review_after:
entry:
sources:
  - name: ATLAS-Finance-AA
    url: https://artificialanalysis.ai/articles/atlas-finance-aa
    tier: 一手
  - name: Artificial Analysis changelog
    url: https://artificialanalysis.ai/changelog
    tier: 一手
---

## 是什么

文章日期是 December 14, 2026。changelog 这次打开仍停在 11 Dec，没有 14 Dec 节。ATLAS-Finance-AA 是 Artificial Analysis 对 Handshake AI 的 ATLAS-Finance 的实现。任务是按简报和散落在模拟公司应用里的材料，做出投行用的 Excel 模型。材料在 Outlook、Slack、Google Drive、Google Calendar 和 OneNote。沙箱是带 Python、表格库和 LibreOffice 的 Linux。有的任务会在调用公司应用达到一定次数后再来一封邮件。

17 个模型，100 个任务，每个 3 次。其中 50 个来自 Handshake 的公开集，50 个是两边私有的留出集。一次通过要满足每一条关键检查，也就是权重在 1 到 25 的尺度上大于等于 10 的检查，并且没有罚分。Pass Rate 是通过次数的占比。Rubric Score 是拿到的权重占比，减去罚分。出错的一次算失败，Rubric Score 记 0。方法页没打开。

文章写的领先结果：GPT-6.3 Astra (max) 的 Pass Rate 是 29.3%，Rubric Score 是 73.6%。Claude Fable 5.2 (max) 是 24.7%，Claude Opus 5.5 (max) 是 24.0%。17 个模型里有 9 个不到十分之一的次数通过。100 个任务里有 43 个没有任何模型在任何一次通过。Pass Rate 比 Rubric Score 低 34 到 51 个点。pass@3 最高是 Astra 的 38 个任务，Fable 是 35。三次都通过的 pass^3，Astra 是 21。那 43 个谁都没通过的任务上，模型平均 Rubric Score 仍是 45.4%。

4,476 次失败里，84% 漏了至少三条关键检查，只有 5% 正好漏一条。展示与交付的平均 Rubric Score 是 94%，情景与敏感性是 43%。没有任何模型在情景与敏感性上超过 63%。费用按缓存读、缓存写、推理和回答的 token 价计算，不含评判调用。Astra 每任务 $15.92，Fable $42.26，Opus $17.18。GPT-6.2 Sol (max) 是 19.7%、$1.85。Pass Rate 对费用的前沿写成 Muse Ember 1.1 (max)、GPT-6.2 Sol (max)、Gemini 4 Neon (xhigh) 和 GPT-6.3 Astra (max)。Muse Wonder Full (max) 没有公开 API 或价格，没有画进这张图。Astra 相对 Fable 的 Pass Rate 领先，95% 区间是 −2.0 到 +11.7 个点。各模型的完整表留在原文。

猜测挂靠：能力评估在 G。这是新的评测，不是目录价，`business: false`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-15：新建，status=open。
