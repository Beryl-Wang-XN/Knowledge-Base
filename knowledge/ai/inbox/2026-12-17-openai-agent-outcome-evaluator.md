---
title: OpenAI Agents API 可以给结果单独设评估器
captured: 2026-12-17
from: intel
module: D
business: false
status: open
review_after:
entry:
sources:
  - name: OpenAI API changelog
    url: https://developers.openai.com/api/docs/changelog
    tier: 一手
---

## 是什么

OpenAI API changelog 现在有一节 Dec 14，标签是 Feature `v1/agents/sessions/{session_id}/events`。上一轮打开时没有这一节，更新日志最新仍是已记的 Dec 11。Agents API 公开 beta 里，可以把一个结果交给单独的评估器检查。发送 `agent.session.input.set_outcome`，条件放在 `outcome.input`。`outcome.max_iterations` 设成 `2` 时，若第一次结论是 `needs_revision`，智能体可以改一版并再接受一次检查。参考页这次没打开。没有单价。同日 OpenAPI 里列出和读取评估的端点没有对上这一节的标题，不并进。

猜测挂靠：会话里多出来的检查环，在 D。没有标价，`business: false`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-17：新建，status=open。
