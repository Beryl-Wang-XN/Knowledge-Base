---
title: OpenRouter 把判断和抽取合成 POST /api/v1/decisions
captured: 2026-12-16
from: intel
module: D
business: true
status: open
review_after:
entry:
sources:
  - name: OpenRouter 公告
    url: https://openrouter.ai/blog/announcements/decisions-api-v1/
    tier: 一手
  - name: OpenRouter API changelog
    url: https://openrouter.ai/docs/changelog
    tier: 一手
---

## 是什么

OpenRouter 公告的署名日期是 12/15/2026。Decisions API 进入 v1，判断和抽取走同一个 `POST /api/v1/decisions`。一次请求带 `model`、文档 `state` 和按键名索引的 `questions`。公告写这是一次生成、一个额度槽、一张账单，成功或失败是整单。模型不支持的题型会在到达供应商之前返回 `400`，并且不计费。`error.metadata.accepted_question_types` 列出该端点接受的类型。

题型写成十六种。判断类是 `noul`、`predicate`、`choice`、`score`、`box`，其中 `predicate` 的答案类型仍返回 `noul`。标量抽取是 `extract_text`、`extract_number`、`extract_date`、`extract_time`、`extract_datetime`、`extract_duration`。列表是 `multi_extract_text`、`multi_extract_number`、`multi_extract_date`。分布是 `extract_estimate`、`extract_forecast`。

从 `/api/alpha/decisions` 迁过来只改 URL，旧的请求体仍然有效。从 `/api/alpha/extractions` 迁过来要把 `fields` 改名为 `questions`，类型加上 `extract_` 或对应的 `multi_extract_`，并把类型自己的设置放进 `criteria`。公告没有写 alpha 路由的停用日。

公告里的 $0.0000133 和 $0.0000071 是两条示例请求的 `usage.cost`，不是目录价。它写大多数模型按输入计费、输出是 $0，少数收输出 token 或按请求的固定费用，具体目录价要看每个模型。这次没有按模型打开定价页。API changelog 这次打开的页顶仍是 December 3, 2026，没有 2026-12-15 标题。同日 SDK 里的字段加减没有对上有日期的节，不并进这一条。

猜测挂靠：一个请求上的路由和计费形状在 D。这是聚合供应商的接口和账单变化，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-16：新建，status=open。
