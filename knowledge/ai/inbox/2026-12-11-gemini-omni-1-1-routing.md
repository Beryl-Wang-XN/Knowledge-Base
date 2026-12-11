---
title: Gemini Omni 1.1 Flash 标成弃用，请求转到 1.2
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

Gemini API changelog 的 December 10, 2026 新写了一节：`gemini-omni-1.1-flash` 已弃用，Google AI Studio 里不能再选。自 December 10, 2026 起，对这个 ID 的 API 请求转到 `gemini-omni-1.2-flash`，按 Omni 1.2 Flash 的价格计费。changelog 让调用方改成 `gemini-omni-1.2-flash`。

同一页 2026-11-05 那节现在也写成：自 December 10, 2026 起转到 1.2，并按 1.2 计费。2026-11-06 的 inbox 当时从 changelog 和定价页抄到的生效日是 2026-12-03。这次打开的两处 changelog 都是 December 10, 2026。

定价页这次有 `gemini-omni-1.2-flash`：免费档 Not available；付费档输入 $1.50（文本 / 图像 / 视频），输出含思考 token，文本 $9.00、视频 $12.00。没有对上 `gemini-omni-1.1-flash` 的单价行，也没有对上路由日期。1.1 旧单价不在这次打开的定价页里。

猜测挂靠：模型档案在 G。请求被改路由后按另一款计费，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目，也不改 11 月 6 日那条。

## 处置记录

- 2026-12-11：新建，status=open。
