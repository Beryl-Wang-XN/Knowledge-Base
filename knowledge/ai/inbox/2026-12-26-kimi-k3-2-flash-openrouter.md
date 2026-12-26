---
title: Kimi K3.2 Flash 在 OpenRouter 上架，Kimi 官方 API 仍写尚未开放
captured: 2026-12-26
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: OpenRouter Kimi K3.2 Flash
    url: https://openrouter.ai/moonshotai/kimi-k3.2-flash
    tier: 一手
  - name: OpenRouter Models API
    url: https://openrouter.ai/api/v1/models
    tier: 一手
  - name: Kimi API 快速开始
    url: https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart
    tier: 一手
  - name: Kimi API 定价页
    url: https://platform.kimi.ai/docs/pricing
    tier: 一手
  - name: Kimi 技术博客
    url: https://www.kimi.ai/blog/kimi-k3-2-flash
    tier: 一手
  - name: Artificial Analysis 模型页
    url: https://artificialanalysis.ai/models/kimi-k3-2-flash
    tier: 一手
---

## 是什么

OpenRouter 模型页把 Kimi K3.2 Flash 的 Released 写成 Dec 25, 2026。调用名是 `moonshotai/kimi-k3.2-flash`。页上输入输出价是 $0.30 / $1.20 每百万 token，缓存读 $0.006。上下文 1.0M。供应商只有 Moonshot AI，页上写 OpenRouter 转发请求、不做路由。同一页写推理一直开着、默认 max，自定义 `temperature` 和 `top_p` 不被接受，视频必须用 base64，推理开启时不能强制指定某一个工具，Moonshot 的 1 小时提示缓存档还不能经 OpenRouter 使用。FAQ 写上下文 1,048,576，输入文本、图像和视频，输出文本。Models API 的 `created` 换成 UTC 是 2026-12-25T13:57:46Z，`canonical_slug` 是 `moonshotai/kimi-k3.2-flash-20261221`，`max_completion_tokens` 是 943,718。按 newest 排序时，这是当前列表里最新的一条。Models 列表页写最近 7 天处理了 58.6B token。

Kimi API 快速开始页和定价页这次仍写 `kimi-k3.2-flash` 尚未在 Kimi API Platform 上线，要联系销售。快速开始页的单价仍是 $0.30 / $1.20 / 缓存 $0.006。技术博客仍写 API 和权重放到随后几周。12 月 23 日的 inbox 已记过这款模型和当时 OpenRouter 没有匹配项，这一条只记 12 月 25 日的 OpenRouter 上架。

Artificial Analysis 模型页现在把 Intelligence Index 写成 44，任务费用 $1.64，每个任务输出 297k token，价格仍是 $0.30 / $1.20。12 月 23 日 inbox 记的是文章和当时 changelog 的 43，以及任务费用 $1.54。changelog 的 25 Dec 节没有 Kimi 这一行。模型页 FAQ 仍把发布日写成 December 21, 2026。模型页摘要仍写输入只有文本和图像。

猜测挂靠：可调用渠道和目录价在 G。这是已记模型的新供应商入口，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-26：新建，status=open。
