---
title: Gemini 2.5 Pro 与 Flash 从 12 月 1 日起自动改路由
captured: 2026-12-02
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
  - name: Gemini API 弃用页
    url: https://ai.google.dev/gemini-api/docs/deprecations
    tier: 一手
  - name: Gemini API 定价
    url: https://ai.google.dev/gemini-api/docs/pricing
    tier: 一手
---

## 是什么

Gemini API changelog 有一节日期是 2026-12-01。`gemini-2.5-pro` 已弃用。从这一天起，对它的 API 请求自动路由到 `gemini-3.8-flash`，按 Gemini 3.8 Flash 的价格计费。`gemini-2.5-flash` 已弃用，请求自动路由到 `gemini-3.5-flash-lite`，按 Gemini 3.5 Flash-Lite 的价格计费。`gemini-2.5-flash-lite` 没有弃用，仍可通过 API 使用。弃用页把前两款的停用日写成 2026-12-01，并写端点是自动改路由，不是把端点直接关掉。同一页写，使用 `gemini-2.5-flash-lite` 需要项目此前用过 Gemini 2.5。两款的迁移指南这次没打开，破坏性变更待核实。11 月 2 日那一节已经预告过这次改路由，这一条只记生效。

定价页这次打开的付费档：`gemini-3.8-flash` 在 2026-12-31 之前是输入 $0.75、输出（含思考）$3.75、上下文缓存 $0.075，另有存储价每百万 token 每小时 $0.50；2027-01-01 起改为输入 $1.50、输出 $7.50、缓存 $0.15，存储价 $1.00。`gemini-3.5-flash-lite` 的付费档是输入 $0.30、输出（含思考）$2.50、上下文缓存 $0.03，存储价每百万 token 每小时 $1.00。changelog 没有写被改路由的旧 ID 是否还能走免费档。

猜测挂靠：模型 ID 的可用性和计费落到哪一款，在 G。这是友商模型的停用和计费变化，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-02：新建，status=open。
