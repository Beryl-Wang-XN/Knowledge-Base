---
title: Gemini 4 Argon 将于 12 月 15 日自动改路由到 Carbon
captured: 2026-12-03
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: Gemini API changelog
    url: https://ai.google.dev/gemini-api/docs/changelog
    tier: 一手
  - name: Gemini API 定价
    url: https://ai.google.dev/gemini-api/docs/pricing
    tier: 一手
---

## 是什么

Gemini API changelog 的 2026-12-01 节现在多了第一条：`gemini-4-argon` 已弃用。2026-12-15 起，Google AI Studio 里不能再选它。对这个 ID 的 API 请求自动路由到 `gemini-4-carbon`，按 Gemini 4 Carbon 的价格计费。changelog 写两款的 API schema 和速率限制相同，已有集成可以继续用。Standard、Batch、Flex 和 Priority 的费率也写成一致，并只给出 Standard 的输入 $4.00、输出 $20.00（每百万 token）。`gemini-4-carbon` 在复杂任务上可能用更多思考 token，从而抬高输出 token 花费和单次延迟。昨天记下的是同一节里的入门价结束和 Gemini 2.5 改路由，当时没有这段弃用。

定价页的 Argon 一节已经写成弃用，并重复 2026-12-15 起自动路由到 Carbon、按 Carbon 费率计费。同一节的付费档表仍是输入 $4.00、输出（含思考）$20.00、缓存 $0.20，只支持隐式缓存。免费档不可用。Batch、Flex、Priority 的具体单价不在这张表里，待核实。定价页另写，Contributor 档的资格单独管理，不会跟着这次重定向自动带走。更快、单轮 token 更少的去向写成 `gemini-4-neon`。11 月 30 日入门价结束已经在昨天那条里，不并进去。

猜测挂靠：模型 ID 改路由到哪一款、按哪一款计费，在 G。这是友商模型的停用和计费变化，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-03：新建，status=open。
