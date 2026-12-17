---
title: OpenAI 弃用页把 gpt-5 一族和 o3 放进已停用表
captured: 2026-12-17
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: OpenAI API 弃用页
    url: https://developers.openai.com/api/docs/deprecations
    tier: 一手
  - name: OpenAI API changelog
    url: https://developers.openai.com/api/docs/changelog
    tier: 一手
---

## 是什么

OpenAI API 弃用页的 Past deprecations 现在有停用日 Dec 11, 2026、通知日 Jun 11, 2026 的六行。上一轮打开时，这些 ID 仍在即将停用表里，状态是 Deprecated，不是 Shutdown。这一轮的即将停用表里没有再看到它们。Past deprecations 这一表没有 Status 列。

六行是：`gpt-5` 和 `gpt-5-2025-08-07`，替代 `gpt-6.2-sol`；`gpt-5-mini` 和 `gpt-5-mini-2025-08-07`，替代 `gpt-6.1-terra`；`gpt-5-nano` 和 `gpt-5-nano-2025-08-07`，替代 `gpt-6-luna`；`gpt-5-pro` 和 `gpt-5-pro-2025-10-06`，替代 Responses API 里 `reasoning.mode: pro` 的 `gpt-6.2-sol`；`o3` 和 `o3-2025-04-16`，替代 `gpt-6.2-sol`；`o3-pro` 和 `o3-pro-2025-06-10`，替代同样的 pro 模式 `gpt-6.2-sol`。

API changelog 这次没有这些 ID 的停用节。页顶新出现的是 Dec 15 和 Dec 14，再往下仍是已记的 Dec 11 发布节。没有调用这些 ID 做请求。没有新的单价。

猜测挂靠：模型是否还能调用，在 G。这是供应商的模型停用，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-17：新建，status=open。
