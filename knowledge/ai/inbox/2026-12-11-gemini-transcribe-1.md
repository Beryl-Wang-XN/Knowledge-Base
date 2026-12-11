---
title: Gemini Transcribe 1 与 Transcribe Live 1 上线，付费档低于 3.5
captured: 2026-12-11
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
  - name: Gemini API 定价页
    url: https://ai.google.dev/gemini-api/docs/pricing
    tier: 一手
---

## 是什么

Gemini API changelog 的 December 10, 2026 放出两款转写模型，都写成上一款的 drop-in。

`gemini-transcribe-1` 走 Interactions API 和 `generateContent`，用来替换 `gemini-3.5-transcribe`。changelog 写它支持最长 8 小时音频、词级时间戳、最多 8 个说话人的分角色（最长 15 分钟）、1,000 词自定义词表、最多 93 种语言，以及带 `source_text` 的 Smart transcription。changelog 写付费档比 `gemini-3.5-transcribe` 低 37%，并给出音频输入 $1.25、文本输出 $7.50（每百万 token），大约 $0.0032/分钟。

定价页同一款的付费档与这组数字一致：音频输入 $1.25 或大约 $0.0019/分钟，文本输出 $7.50 或大约 $0.0013/分钟。脚注按每秒 25 个音频 token、每分钟 175 个文本 token 估算，综合大约 $0.0032/分钟（$0.19/小时）。免费档列写 Free of charge。同页把 `gemini-3.5-transcribe` 写成音频输入 $2.00、文本输出（含思考）$12.00，综合大约 $0.005/分钟。输出行的表头两边不一样：新模型写 Output price，3.5 写 Output price (including thinking tokens)。

`gemini-transcribe-live-1` 走 Live API，用来替换 `gemini-3.5-transcribe-live`。changelog 写轮次延迟更低，支持 8 kHz 与 16 kHz PCM、1,000 词自定义词表、88 种语言，以及跨轮语音编辑，会话最长 10 分钟。changelog 这一节没有写单价。定价页付费档是音频输入 $2.50 或大约 $0.0038/分钟，文本输出 $15.00 或大约 $0.0026/分钟，综合大约 $0.0064/分钟（$0.38/小时）。免费档列同样写 Free of charge。同页的 `gemini-3.5-transcribe-live` 是音频输入 $3.50、文本输出（含思考）$21.00，综合大约 $0.009/分钟。

速率限制页这次没打开。

猜测挂靠：模型档案在 G。这是友商的新模型 ID 和标价，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-11：新建，status=open。
