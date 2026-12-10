---
title: Gemini API changelog 的 12 月 8 日节多了 Managed Agents Dashboard
captured: 2026-12-10
from: intel
module: D-serving
business: true
status: open
review_after:
entry:
sources:
  - name: Gemini API changelog
    url: https://ai.google.dev/gemini-api/docs/changelog
    tier: 一手
  - name: Agents in Google AI Studio
    url: https://aistudio.google.com/docs/aistudio-agents
    tier: 一手
---

## 是什么

Gemini API changelog 没有 December 9, 2026 节。December 8, 2026 节现在的第一条是 Managed Agents Dashboard。上一轮打开时，这一节只有已记的 Nano Banana 3 和 Lyria RealTime 弃用。标题日期仍是 December 8，不把发布日改写成 12 月 9 日。

changelog 写，在 Google AI Studio 的 Observe > Agents 观察、配置、触发和调试已经用 API 部署的 Gemini Managed Agents，范围是一个 Google Cloud 项目。可以查看多轮 Interactions，包括工具调用和 token 用量；可以当场改 Configuration；可以管理 Cron 和 Webhook Triggers，并按需跑已排程的触发；可以在 Files & environment 里浏览 `/workspace`；可以在 Network & credentials 里核对出站允许名单和已绑定的凭证。指南把同一块控制台写成 Dashboard > Observe > Agents，五个标签是 Configuration、Triggers、Interactions、Files & environment、Network & credentials。没有新的模型 ID。单价没打开定价页，changelog 这一句也没有标价。

猜测挂靠：已部署智能体的观察和触发在 D。这是友商控制台变化，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-10：新建，status=open。
