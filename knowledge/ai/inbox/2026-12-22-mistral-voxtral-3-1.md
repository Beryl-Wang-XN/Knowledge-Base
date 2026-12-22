---
title: Mistral 把 Voxtral 3.1 音频四款放进 Public Preview，单价与 3 代相同
captured: 2026-12-22
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: Mistral 文档发布说明
    url: https://docs.mistral.ai/resources/release-notes
    tier: 一手
  - name: Voxtral 3.1 发布说明
    url: https://docs.mistral.ai/resources/release-notes/2026-12-21-voxtral-3-1-audio-family
    tier: 一手
  - name: Mistral 定价文档
    url: https://docs.mistral.ai/inference/pricing
    tier: 一手
  - name: Voxtral Mini Transcribe 3.1 模型页
    url: https://docs.mistral.ai/models/voxtral-mini-transcribe-3-1
    tier: 一手
  - name: Voxtral Mini Transcribe Realtime 3.1 模型页
    url: https://docs.mistral.ai/models/voxtral-mini-transcribe-realtime-3-1
    tier: 一手
  - name: Voxtral Small Transcribe 3.1 模型页
    url: https://docs.mistral.ai/models/voxtral-small-transcribe-3-1
    tier: 一手
  - name: Voxtral Mini TTS 3.1 模型页
    url: https://docs.mistral.ai/models/voxtral-mini-tts-3-1
    tier: 一手
  - name: Artificial Analysis changelog
    url: https://artificialanalysis.ai/changelog
    tier: 一手
  - name: Artificial Analysis 语音榜
    url: https://artificialanalysis.ai/text-to-speech
    tier: 一手
---

## 是什么

Mistral 文档发布说明把 December 21, 2026 标成 Major release。Voxtral 3.1 音频模型家族在 Mistral API 和 AI Studio 进入 Public Preview，由 Mistral 托管。四款是：

- `voxtral-mini-transcribe-3-1`：离线转写和说话人分离，54 种语言，发布说明和定价页都是 $0.0035/分钟。
- `voxtral-mini-transcribe-realtime-3-1`：实时流式转写，发布说明写低于 500ms，带话轮结束检测和按需 flush，46 种语言和方言，单价 $0.008/分钟。
- `voxtral-small-transcribe-3-1`：旗舰离线转写和分离，54 种语言，单价 $0.004/分钟。
- `voxtral-mini-tts-3-1`：表现力文本转语音，39 种语言、50 多种方言、43 个预置声音，支持即时和专业声音克隆以及实时流式，单价 $13/百万字符。

定价页上对应的 3 代四款单价与 3.1 相同。模型页把三款转写的上下文都写成 64K。TTS 模型页这次没有抽出上下文长度。新闻室列表最新仍是 December 17 的 Mistral 5，没有 12 月 21 日的帖。

发布说明写的新能力包括：转写侧 2 到 5 个候选语言强制、粤语 `yue`、Mini 和 Small 的离线 `speaker_references`、API 最长 2 GB 音频（AI Studio 为 1 GB）、实时按需 flush。TTS 侧扩到 39 种语言、显式语言强制、专业克隆声音的 `voice_locale`、7 个新预置声音（合计 43）、停顿标签、实时会话里的 expressiveness（1.0 到 4.0）和 `phoneme_hints`，以及克隆参考音频上限 30 秒。

Artificial Analysis changelog 在 21 Dec 2026 写 Mistral Voxtral 3.1 TTS 进入 Speech Arena，Text to Speech Elo 1344。同一天还有 Voxtral Mini Transcribe 3.1 和 Voxtral Small Transcribe 3.1 的语音转文字结果，changelog 没有给出这两款的分数。语音榜页这次打开后，页头最高 Elo 写成另一款模型的 1359，没有在打开的摘要里单独列出 Voxtral 3.1 的名次。OpenRouter 按 newest 列出的 Voxtral 转写价是按秒，和 Mistral 定价页的按分钟不是同一单位，转售秒价不并进目录价。

猜测挂靠：模型身份和目录价在 G。这是新模型版本，单价与上一代相同，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-22：新建，status=open。
