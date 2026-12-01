---
title: Claude Sonnet 4.5 在 Anthropic 自营平台停用
captured: 2026-12-01
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: Claude Platform 发布说明
    url: https://platform.claude.com/docs/en/release-notes/overview
    tier: 一手
  - name: Claude 模型弃用页
    url: https://platform.claude.com/docs/en/about-claude/model-deprecations
    tier: 一手
---

## 是什么

2026-11-30 的 Claude Platform 发布说明写明，Claude Sonnet 4.5 已经在 Claude API 停用。模型 ID 是 `claude-sonnet-4-5-20250929` 和 `claude-sonnet-4-5`。对这两个 ID 的请求现在会返回错误。建议迁到 Claude Sonnet 5.5。

弃用页把停用日写成 2026-11-30，弃用宣布日是 2026-09-30。这一页写，日期适用于 Anthropic 自营平台：Claude API、Claude Platform on AWS、Google Cloud 上由 Anthropic 托管的 Claude Models，以及 Microsoft Foundry。停用后，Claude API 的 Messages API 返回 404 `not_found_error`。建议替换是 `claude-sonnet-5-5`。

同一页的历史节写，这个模型已在 Anthropic 自营平台停用，在 Amazon Bedrock 的 `bedrock-runtime` 上仍是 deprecated，还可以用。合作方自营平台的排期由对方自己定。Google 托管那张表这次没打开，那边的状态 **待核实**。公告没有写停用前后的单价。

猜测挂靠：模型停用和替换 ID 在 G。这是友商模型下线，`business: true`。9 月 30 日的预告不另开，这一条只记 11 月 30 日生效。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-01：新建，status=open。
