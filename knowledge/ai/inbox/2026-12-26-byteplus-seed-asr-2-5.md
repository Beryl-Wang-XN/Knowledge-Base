---
title: BytePlus 文档把 Seed ASR 2.5 接到原资源 ID，Artificial Analysis 语音转写榜记 WER 1.59%
captured: 2026-12-26
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: BytePlus 录音文件识别提交任务
    url: https://docs.byteplus.com/en/docs/byteplusvoice/asraudiofilesubmittask
    tier: 一手
  - name: BytePlus Seed ASR Realtime
    url: https://docs.byteplus.com/en/docs/byteplusvoice/real-time-speech-recognition
    tier: 一手
  - name: Artificial Analysis Speech to Text
    url: https://artificialanalysis.ai/speech-to-text
    tier: 一手
  - name: Artificial Analysis Seed ASR 模型页
    url: https://artificialanalysis.ai/speech-to-text/models/seed-asr
    tier: 一手
  - name: 火山引擎豆包语音产品动态
    url: https://docs.volcengine.com/docs/doubao-voice/product-dynamics-1?lang=zh
    tier: 一手
  - name: 火山引擎录音文件识别接口
    url: https://www.volcengine.com/docs/6561/1354868
    tier: 一手
---

## 是什么

BytePlus 录音文件识别提交任务页的 Last updated 是 December 25, 2026 08:51:40，页上没有时区。正文写用 `volc.seedasr.auc` 提交的任务现在走 Seed ASR 2.5。资源 ID 表写 `volc.seedasr.auc` 对应 Seed ASR 2.5，`volc.bigasr.auc` 对应 Seed ASR 1.0。同一页写可指定 103 个语言代码；`language` 为空时，模型支持普通话、英语、粤语、上海话、闽南语、四川话和陕西话。文件小于 512 MB、时长不超过 5 小时。接口仍是新加坡 `https://voice.ap-southeast-1.bytepluses.com/api/v3/auc/bigmodel/submit`。

BytePlus Seed ASR Realtime 页的 Last updated 是 December 25, 2026 07:53:31。正文写要用 Seed ASR 2.5，在 `session.create` 里把 `session.audio.input.transcription.model` 设成 `dola-asr-realtime-2.5-261225`。同一页仍列出 `dola-asr-realtime-2.0`。实时接口只在新加坡，地址是 `wss://voice.ap-southeast-1.bytepluses.com/api/v3/speech-to-text/realtime`。可下载示例仍写使用 `dola-asr-realtime-2.0`。这两页都没有写出 Seed ASR 2.5 的单价。

Artificial Analysis 语音转文字榜这次打开时，Seed ASR 2.5、供应商 BytePlus 的 AA-WER 是 1.59%，速度因子中位数 28.1，价格 $2.00 / 1,000 分钟。FAQ 写它在已评的 69 个模型里 AA-WER 最低。changelog 的 25 Dec 节没有这篇语音条目，所以上榜日期待核实。模型页写创建者是 ByteDance Seed，许可证 Proprietary。

火山引擎豆包语音产品动态最近更新时间仍是 2026.12.22 16:12:20，语音识别最新一条仍是 2025 年 12 月的 2.0。火山引擎录音文件识别接口最近更新时间是 2026.12.24 23:37:56，资源 ID `volc.seedasr.auc` 仍写成豆包录音文件识别模型 2.0。国内站这次没有对上 2.5 的产品动态。二手稿里的方言数量、语种增量和准确率提升没有打开火山引擎原文，不写入。

猜测挂靠：供应商语音模型和公开转写榜在 G。这是在售语音接口的版本切换，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-26：新建，status=open。
