---
title: Gemini 4 Live 与 Live Translate 进入 Gemini Live API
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
  - name: Google 博客 Gemini 4 Live
    url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/
    tier: 一手
---

## 是什么

Gemini API changelog 有一节日期是 2026-12-02。`gemini-4-live` 进入 Gemini Live API。不填 `thinking_level`，或设成 `MINIMAL`，首包音频时间比 Gemini 3.8 Live 快 3 倍以上。设成 `LOW`、`MEDIUM` 或 `HIGH` 时做多步推理和异步工具调用。同一节还写了超过 2,000 个预设语音、Tier 3 项目的自定义语音复制（不支持 designed voices）、Proactive Video、用 `send_context_update` 在会话中途改指令和工具，以及升级后的电话 VAD。changelog 写 token 定价与 Gemini 3.8 Live 相同，付费档速率限制更高。具体 RPM 这次没打开速率限制页，待核实。

`gemini-4-live-translate` 同一天上线，做实时语音到语音的翻译，超过 70 种语言、4,900 组以上语言对。changelog 写初次等待大约是 Gemini 3.5 Live Translate 的一半，两秒内开始。默认为即时语音复制（对齐说话人），也可以用 `speechConfig` 选扩展语音库里的预设语音。Voices API 创建的语音不支持。changelog 写 token 定价与 Gemini 3.5 Live Translate 相同，Tier 2 和 Tier 3 的速率限制更高。具体限额待核实。

定价页这次打开的付费档，两款都有免费档。`gemini-4-live`：文本输入 $0.75，音频输入 $3.00 或 $0.005/分钟，图像或视频输入 $1.00 或 $0.002/分钟；文本输出（含思考）$4.50，音频输出 $12.00 或 $0.018/分钟。同一页的 `gemini-3.8-live` 是同一组数字。`gemini-4-live-translate`：音频输入 $3.50 或 $0.0053/分钟，音频输出 $21.00 或 $0.0315/分钟。脚注写按每秒 25 个音频 token 计，大约每分钟 $0.0368。同一页的 `gemini-3.5-live-translate-preview` 是同一组数字。两款定价节都没有上下文缓存行。

Google 博客同日写，Gemini 4 Live 把首包延迟降到 0.39 秒，上一代超过一秒；高思考档的 Tau Voice v2 是 79.6%，Gemini 3.8 Live 是 65.1%。Live Translate 把等待从三秒以上降到两秒以内。博客写两款正在 Google AI Studio 和 Gemini Live API 铺开。Gemini 4 Live 已在 Antigravity 和 Gemini 应用里，Search 还在铺开；开发者侧在 Antigravity、AI Studio 和 Live API 是预览，自定义语音复制给 Tier 3。Live Translate 给开发者走 Live API 和 AI Studio。企业侧的 Gemini for business 写即将推出。智能眼镜写 12 月 10 日上架。Proactive Video 在 AI Studio 有开关，在 Live API 是预览。这些是博客自己的数字和铺开范围。

猜测挂靠：两款新模型的身份、规格和目录价在 G。这是友商的新模型和标价，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-03：新建，status=open。
