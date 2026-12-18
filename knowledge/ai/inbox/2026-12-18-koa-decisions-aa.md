---
title: Artificial Analysis 给 Koa Decisions 预览打了 Decision Index 81
captured: 2026-12-18
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: Artificial Analysis 文章
    url: https://artificialanalysis.ai/articles/salesforce-koa-decisions-preview
    tier: 一手
  - name: Salesforce 新闻稿
    url: https://www.salesforce.com/news/stories/koa-decisions-salesforce-decision-models/
    tier: 一手
---

## 是什么

Artificial Analysis 文章的日期是 December 17, 2026。Koa Decisions（Preview）在 Decision Index v2.1 上是 81，高于并列第二的 GLiDE v1.3 和 Gemini Decision 2。文章写它在 AA-Paperclip 上是 87，EvalSafe-O*NET-AA 上是 94，HLE-MultiChoice v1.1 上是 51、与 Bison 31B 并列第一，AA-Omniscience-Decision v1.1 上是 69、低于 Gemini Decision 2 的 79。Decision Index 的 Time per Task 是 251 毫秒。文章写这是 GLiDE v1.3 的 351 毫秒的 0.7 倍，是 Gemini Decision 2 的 123 毫秒的 2 倍。同一篇又写，AA-Paperclip 研究论文子集上的中位时间是 12.7 秒，GLiDE v1.3 是 3.3 秒，Gemini Decision 2 是 0.5 秒。

文章里的模型细节：上下文 128k token；预览免费，有速率限制；输入是文本、图像和音频；专有模型，经 Salesforce 的 Agentforce Labs API 提供预览。具体速率限制这次没有打开 Labs 文档，待核实。

Salesforce 新闻稿的日期是 November 6, 2026，不是 12 月 17 日。文章把「Agentforce 发布了 Koa Decisions（Preview）」写在 12 月 17 日这篇文章里，不把首发日改写成这一天。新闻稿写它是 HyperClassifier 的下一版，用 Google 的 Gemma 训练，增加了图像和音频，一次读完请求和类别列表后单步给出选择、是非或分数。新闻稿自己的路由测量是大约 26 毫秒，对照的通用模型大约 1.4 秒。这和文章的 251 毫秒不是同一次测量，不并在一起。新闻稿写价格和包装可能变化，没有写出美元单价。Agentforce Labs 的目录价这次没打开，待核实。

猜测挂靠：决策模型的外部评分和供应方式在 G。这是对标模型，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-18：新建，status=open。
