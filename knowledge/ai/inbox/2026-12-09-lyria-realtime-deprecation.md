---
title: Gemini 弃用 lyria-realtime-exp，12 月 15 日关闭实时音乐接口
captured: 2026-12-09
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

Gemini API changelog 的 December 8, 2026 另一节。`lyria-realtime-exp` 弃用，2026-12-15 起在 Gemini API 和 Google AI Studio 关闭。请求不会自动改路由。Live Music 会话会以 WebSocket 关闭错误失败，对 `lyria-realtime-exp` 的 REST 调用返回 HTTP `4xx`。changelog 写它是 Live Music API（`BidiGenerateMusic`）上唯一的模型。同一天停掉实时流式音乐生成和 Google GenAI SDK 的 `live.music.connect`。没有直接替换的实时流式模型。非实时生成改用 `lyria-3.5` 或 `lyria-3-clip-preview`。同日的 Nano Banana 3 不并进这一条。

定价页这次能看到的音乐价：`lyria-3.5` 整首，免费档不可用，付费 $0.08 每首。`lyria-3-clip-preview` 的 30 秒是 $0.04 每首，`lyria-3-pro-preview` 整首是 $0.08 每首，免费档都不可用。`lyria-realtime-exp` 自己的单价不在打开的这一节里。

猜测挂靠：模型停用和替代价在 G。这是供应商下架，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-09：新建，status=open。
