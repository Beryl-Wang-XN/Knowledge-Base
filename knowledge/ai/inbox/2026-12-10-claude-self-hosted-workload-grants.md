---
title: 自托管 Claude Managed Agents 增加 workload authorization grants 的 beta
captured: 2026-12-10
from: intel
module: F-landscape
business: true
status: open
review_after:
entry:
sources:
  - name: Claude Platform 发布说明
    url: https://platform.claude.com/docs/en/release-notes/overview
    tier: 一手
  - name: 自托管 workload authorization grants
    url: https://platform.claude.com/docs/en/managed-agents/self-hosted/workload-authorization-grants
    tier: 一手
---

## 是什么

Claude Platform 发布说明的 December 9, 2026 另一句。自托管 Claude Managed Agents 增加 workload authorization grants，beta，算在 agent identity 里。服务器可以为每个智能体拿到 OAuth access token，用来代替调用方自己提供的 token。智能体随后可以调用由授权服务器保护的 MCP 服务器。12 月 8 日那条是 Claude API 上的同一类 beta，要申请开通，不并进这一条。

自托管文档写，grant 是服务器签发的短时 JWT，标识的是智能体而不是用户，再拿到保护 MCP 服务器的授权服务器上去换 token。凭证类型是 `wag`。差异页写，Anthropic 的 issuer 不会给自托管服务器签发这类 grant；0.17.0 及更早的版本会拒绝 `wag` 这种凭证类型。发布说明和这两页都没有单价。

猜测挂靠：友商智能体的身份与调用方式在 F。没有新标价，仍是友商产品变化，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-10：新建，status=open。
