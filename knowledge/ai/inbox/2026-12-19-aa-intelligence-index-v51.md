---
title: Artificial Analysis 发布 Intelligence Index v5.1，Fable 5.2 为 62
captured: 2026-12-19
from: intel
module: G
business: false
status: open
review_after:
entry:
sources:
  - name: Artificial Analysis 文章
    url: https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5-1
    tier: 一手
  - name: Artificial Analysis changelog
    url: https://artificialanalysis.ai/changelog
    tier: 一手
---

## 是什么

Artificial Analysis 文章和 changelog 都是 December 18, 2026。Intelligence Index 从 v5.0.2 换成 v5.1。文章写这是发布当天的快照，之后的模型看榜单。九项是 AA-Briefcase、AutomationBench-AA 1.5、GDP.pdf v1.1、FrontierCode-AA 2.0、Terminal-Bench 4.1、Terminal-Bench-Science、FrontierPhysics、AA-Omniscience v1.1、HLE-Diamond。类别权重仍是知识工作、编程、科学、通用各 25%。FrontierPhysics 接过 CritPt v2（Hard Subset）的 10%。AutomationBench-AA 从 1.0.6 升到 1.5，GDP.pdf 升到 v1.1。

权重表：知识工作里 AA-Briefcase 15%（私有）、AutomationBench-AA 1.5 5%（私有）、GDP.pdf v1.1 5%（非私有）。编程里 FrontierCode-AA 2.0 15%（私有）、Terminal-Bench 4.1 10%（非私有）。科学里 Terminal-Bench-Science 15%（非私有）、FrontierPhysics 10%（私有）。通用里 AA-Omniscience 准确率 10%、非幻觉 5%，都是私有，HLE-Diamond 10%（非私有）。

文章写平均比 v5.0.2 大约低 3 分，前三名次序不变。领先是 Claude Fable 5.2（max）62、GPT-6.3 Astra（max）61、Gemini 4 Neon（xhigh）59、Claude Opus 5.5（max）55、Gemini 4 Carbon（high）55、GPT-6.2 Sol（max）54。开源权重仍是 Kimi K3.1 Pro 43，和领先者差 19 分，v5.0.2 是差 18 分。后面是 DeepSeek V4.1 Flash 1214（max）38、Mistral 5 Flash（max）37、Amazon Ergo 35。文章写 DeepSeek 这 38 分是宽松许可开源权重里的最高。Kimi 在 FrontierPhysics 上是 5.0%，Astra（max）是 35.2%。12 月 18 日 inbox 按 12 月 17 日文章记下的 Mistral 5 Flash（max）是 40、Nano（max）是 36。changelog 的 17 Dec 节现在把 Flash（Max）写成 37、Nano（Max）写成 33。不把那条旧文章改掉。

费用：Fable 5.2（max）每个 Intelligence Index 任务 $32.63，Astra（max）$8.06，文章写 Astra 低 75%。GPT-6.2 Sol（max）、Astra（medium）、Fable 5.2（medium）都是 54 分；Sol 每任务 $1.14，Fable（medium）$4.61。Muse Ember 1.1（max）37 分、每任务 $0.09，GLM-5.4（max）同是 37 分、每任务 $6.62。帕累托前沿上还有 Neon（xhigh）59 分、每任务 $7.52。Gemini 4 Carbon（high）从 60 降到 55，FrontierPhysics 12.7%，CritPt v2（Hard Subset）是 69%。

FrontierPhysics 是 BenchFlow 的物理研究基准，54 道私有题、九个领域。Astra（max）35.2%，Fable 5.2（max）32.9%；文章写 Fable 在 CritPt v2（Hard Subset）上是 77%。AutomationBench-AA 1.5 用 Zapier 的 100 道加固私有题替换原来的 657 道，每题三次。任一护栏违规该题记 0，否则按完成的目标比例，再对题平均。Neon（xhigh）89.3%，Hydrogen（xhigh）85.4%，Astra（max）82.4%。GDP.pdf v1.1 改成在原始 PDF 上用 Stirrup 做智能体，五个 GPT-6 Luna（medium）评审会话按 Surge AI 更新后的标准打分。全通过率 Kimi K3.1 Pro 50.6%，Muse Wonder Full（max）50.0%，Mistral 5 Flash（max）47.8%，Astra（max）47.6%。

同日 Helium（xhigh）的 55 分在另一篇文章里，这份发布快照的领先名单没有它，不并进这一条。

猜测挂靠：榜单口径和模型对比在 G。这是评测版本，不是厂商改价，`business: false`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-19：新建，status=open。
