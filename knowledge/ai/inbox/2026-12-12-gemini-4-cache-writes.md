---
title: Gemini 4 缓存写入将从 2027-01-12 起按 1.25 倍输入价计费
captured: 2026-12-12
from: intel
module: E
business: true
status: open
review_after:
entry:
sources:
  - name: Gemini API changelog
    url: https://aistudio.google.com/docs/changelog
    tier: 一手
  - name: Gemini API 缓存文档
    url: https://aistudio.google.com/docs/caching
    tier: 一手
---

## 是什么

Gemini API changelog 的 December 11, 2026 预告 Gemini 4 的提示缓存变更，生效日是 January 12, 2027。从那天起，所有 Gemini 4 模型的缓存写入按所在服务档基础输入价的 1.25 倍计费。作为交换，写入之后默认至少 5 分钟保持 95% 的读取折扣，也就是 0.05 倍。缓存文档写，不改请求的话，合格上下文会按这个 5 分钟 TTL 和 1.25 倍写入价自动写入。缓存读取仍是 95% 折扣。Gemini 3 和更早的模型不改。Batch 不在这次变更里，目前仍是免费隐式缓存、不收写入费；文档写 Batch 对新缓存模型的支持以后再更新。

不想付 1.25 倍的请求，可以提前加上 `cache_control`，`mode` 为 `off`。它在 2027-01-12 付费写入开始后生效：这一轮不再写入新缓存，已经在缓存里的前缀仍可按读取价命中。Interactions API 上，`cache_control` 只对这一次输入有效，不保存，也不跟着 `previous_interaction_id` 继承到后面的轮次。

文档写，今天缓存写入没有附加费。各模型每百万 token 的美元单价这次没有再打开定价页。

猜测挂靠：缓存计费在 E。这是友商即将生效的价格变化，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-12：新建，status=open。
