---
title: Artificial Analysis 发布 VIALS-AA v2，211 题里 Gemini 4 Neon xhigh 为 71%
captured: 2026-12-23
from: intel
module: G
business: false
status: open
review_after:
entry:
sources:
  - name: Artificial Analysis 文章
    url: https://artificialanalysis.ai/articles/vials-aa-v2
    tier: 一手
  - name: VIALS-AA v2 评测页
    url: https://artificialanalysis.ai/evaluations/vials-aa
    tier: 一手
  - name: Artificial Analysis 文章列表
    url: https://artificialanalysis.ai/articles
    tier: 一手
  - name: Artificial Analysis changelog
    url: https://artificialanalysis.ai/changelog
    tier: 一手
---

## 是什么

Artificial Analysis 文章日期是 December 22, 2026。文章列表同一天有这篇。changelog 的 22 Dec 节这次只看到已有模型的供应商性能点，没有这篇的标题。VIALS-AA v2 是 Artificial Analysis 对 Handshake AI 更新后的 VIALS 的实现，用来测模型能否解读凝胶印迹、流式细胞图、质粒图谱和系统发育树这类科研图像，并给出具体科学结论。

相对 v1，公开题仍是 161 道，另加 50 道只交给 Artificial Analysis 的私有题，合计 211 道。评测页写 8 个图像域、231 张源图。头条分数仍是 pass^3，即三次重复全部答对的题目比例。每题在 Stirrup 里跑三次，带代码执行和看图工具，由 GPT-6 Luna（medium）按参考答案打分。生成、打分和指标与 v1 相同。

文章写发布当时 Gemini 4 Neon（xhigh）以 71% 领先，GPT-6.3 Astra（max）70%，Claude Fable 5.2（max）和 Claude Sonnet 5.6（max）都是 69%。评测页的领先名单与此一致。文章写公开题上，带工具时 Gemini 4 Neon（xhigh）平均正确率 71%，不带工具是 30%；GPT-6.3 Astra（max）分别是 70% 和 62%。Handshake 自己的榜不带工具，分数不能直接并过来。文章写 24 个模型上，私有题平均分 52%，公开题 48%，相关系数 r = 0.96。评测页现在写 27 个模型，r = 0.97，公开减私有的平均差是 −5.0 个百分点。文章里的分域图和逐模型表格这次没有抽出全部格子。

文章写 Anthropic 更新后的防护会把被拦截的生物学请求回落到更早的 Claude。Claude Sonnet 5.6（max）有 20% 的尝试被回落，Sonnet 5.5（max）当时是零；Claude Opus 5.6（max）是 16%，Opus 5.5（max）是 21%。GPT-6.3 Astra（max）平均每题 3.6k 输出 token、9 轮、10 次工具调用、1.0 分钟。Gemini 4 Neon（xhigh）的输出 token 大约是它的 15 倍，用时 8.0 分钟。评测页写 GPT-6 Luna（Max）每题成本最低，为 $0.0221。这些是评测成本，不是厂商目录价。

猜测挂靠：新的能力评测在 G。没有目录价变化，`business: false`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-23：新建，status=open。
