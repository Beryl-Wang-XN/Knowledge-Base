---
title: Gemini 4 Carbon 与 Argon 入门价结束，标准价含缓存
captured: 2026-12-02
from: intel
module: E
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

Gemini API changelog 在 2026-12-01 写下，Gemini 4 Carbon（`gemini-4-carbon`）和 Gemini 4 Argon（`gemini-4-argon`）的入门价期已于 2026-11-30 结束。标准付费档现在是每百万 token 输入 $4.00、输出（含思考）$20.00、缓存输入 $0.20，并写 Batch、Flex 和 Priority 有对应价格。定价页的这两节已经是这个标准价。两款都不在免费档。缓存这一行写只支持隐式缓存，不支持显式缓存。定价页这两节没有把 Batch、Flex 和 Priority 的具体单价列出来，待核实。页首付费档的功能列表写 Batch API 降 50%，没有写这是不是这两款的对应价格。

11 月 11 日那条已经记下 Carbon 在 11 月 30 日之后的输入 $4、输出 $20，当时没有重述缓存价，也没有打开 changelog。这一条补上 changelog 的生效确认、两款共用的缓存价，以及 Argon。

猜测挂靠：目录价从入门价换成标准价，在 E。这是友商标价变化，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-02：新建，status=open。
