---
title: Gemini 3.8 / 3.6 Flash 等介绍价在 1 月 1 日结束，标准档输入输出改为原来的两倍
captured: 2027-01-02
from: intel
module: E
business: true
status: open
review_after:
entry:
sources:
  - name: Gemini API 定价页
    url: https://ai.google.dev/gemini-api/docs/pricing
    tier: 一手
  - name: Gemini API changelog
    url: https://ai.google.dev/gemini-api/docs/changelog
    tier: 一手
  - name: Gemini platform 定价页
    url: https://cloud.google.com/vertex-ai/generative-ai/pricing
    tier: 一手
  - name: Cloud Gemini 平台发布说明
    url: https://docs.cloud.google.com/gemini-enterprise-agent-platform/docs/release-notes
    tier: 一手
  - name: OpenRouter Models API
    url: https://openrouter.ai/api/v1/models
    tier: 一手
---

## 是什么

Gemini API 定价页把多款模型的付费档写成「through December 31, 2026」和「starting January 1, 2027」两档。这次拉取时已过 2027 年 1 月 1 日，页上生效价是后一档。Gemini API changelog 最新一节仍是 December 22, 2026，没有单独的 1 月 1 日调价条目。Cloud Gemini 平台发布说明最新仍是 December 26, 2026 的 `x-goog-request-id`。调价写在定价页，不在这两份发布说明里。以前的 inbox 没有记过这次介绍价到期，这一条只记生效后的刊例。

Gemini API 上，`gemini-3.8-flash` 和 `gemini-3.6-flash` 的 Standard 从输入 $0.75、输出 $3.75、缓存 $0.075，改为输入 $1.50、输出 $7.50、缓存 $0.15。缓存存储从每百万 token 每小时 $0.50 改为 $1.00。Batch 和 Flex 从 $0.375 / $1.875 / $0.0375 改为 $0.75 / $3.75 / $0.075，存储同样从 $0.50 改为 $1.00。Priority 从 $1.35 / $6.75 / $0.135 改为 $2.70 / $13.50 / $0.27。免费档 Standard 仍写 Free of charge。Gemini API 定价页这次没有 Gemini 3.7 Flash。

同一页上，`gemini-3.8-flash-tts` 的 Standard 文本输入从 $0.50 改为 $1.00，音频输出从 $9.00 改为 $18.00，约合每 10 秒音频从 $0.00225 改为 $0.0045。它的 Batch 从 $0.25 / $4.50 改为 $0.50 / $9.00。`gemini-3.8-flash-lite-tts` 的 Standard 文本输入从 $0.50 改为 $1.00，音频输出从 $6.00 改为 $12.00，约合每 10 秒从 $0.0015 改为 $0.003。`gemini-robotics-er-2-preview` 的 Standard 输入从 $1.00 改为 $2.00，输出从 $5.00 改为 $10.00，缓存从 $0.10 改为 $0.20，存储从 $0.50 改为 $1.00。`gemini-robotics-er-2-streaming-preview` 的 Standard 输入从 $1.00 改为 $2.00，输出从 $5.00 改为 $10.00。Flash-Lite TTS 的 Batch / Flex / Priority，以及 Robotics 的非 Standard 档，这次没有逐档摘完，待核实。

Cloud 定价页开头写 Gemini 3.8 Flash、Gemini 3.7 Flash，以及使用这些模型的 CodeMender，介绍价 $0.75 / $3.75 持续到 2026 年 12 月 31 日；从 2027 年 1 月 1 日起按标准价 $1.5 / $7.5。Standard 表里，Gemini 3.8 Flash、3.7 Flash、3.6 Flash 在 1 月 1 日起的 Global 输入 / 输出 / 缓存是 $1.50 / $7.50 / $0.15，Non-global 是 $1.65 / $8.25 / $0.165。Priority 的 Global 是 $2.70 / $13.50 / $0.27。Flex/Batch 的 Global 是 $0.75 / $3.75 / $0.075。Cloud 页把 Gemini 3.8 Flash TTS 和 Flash-Lite TTS 标成 Preview，1 月 1 日起文本输入 $1.00；Flash TTS 音频输出 $18.00，Flash-Lite TTS 音频输出 $12.00。Cloud 页这次没有摘到 Robotics ER 2。Gemini 4 的 cache write 加价仍写在 2027 年 1 月 12 日生效，不在本窗口。

OpenRouter Models API 里，`google/gemini-3.8-flash` 当前是输入 $1.65、输出 $8.25、缓存 $0.165；`google/gemini-3.6-flash` 是 $1.50 / $7.50 / $0.15；`google/gemini-helium` 仍是 $1.50 / $7.50 / $0.075。OpenRouter 价是转售挂牌，和 Google 官方刊例分开记。

猜测挂靠：友商目录价变化，在 E。这是价格变化，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2027-01-02：新建，status=open。
