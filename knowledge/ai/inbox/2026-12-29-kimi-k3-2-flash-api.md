---
title: Kimi 官方 API 上线 kimi-k3.2-flash，国内刊例输入 2 元、输出 8 元
captured: 2026-12-29
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: Kimi API 平台新功能发布记录
    url: https://platform.kimi.com/docs/changelog
    tier: 一手
  - name: Kimi K3.2 Flash 模型介绍
    url: https://platform.kimi.com/docs/guide/kimi-k3-2-flash-quickstart
    tier: 一手
  - name: Kimi API 模型列表
    url: https://platform.kimi.com/docs/models
    tier: 一手
  - name: Kimi API 开放平台首页
    url: https://platform.kimi.com/
    tier: 一手
  - name: Kimi API Platform 模型列表
    url: https://platform.kimi.ai/docs/models
    tier: 一手
  - name: Kimi API Platform 首页
    url: https://platform.kimi.ai/
    tier: 一手
  - name: Kimi K3.2 Flash 国际站模型介绍
    url: https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart
    tier: 一手
  - name: Kimi 技术博客
    url: https://www.kimi.com/news/kimi-k3-2-flash
    tier: 一手
  - name: Hugging Face moonshotai 模型列表
    url: https://huggingface.co/api/models?author=moonshotai&sort=lastModified&direction=-1&limit=10
    tier: 一手
---

## 是什么

12 月 28 日拉取时，Kimi 官方快速开始页和定价页仍写 `kimi-k3.2-flash` 尚未在 Kimi API Platform 上线。这次打开国内站，平台新功能发布记录在 2026 年 12 月新增一节「Kimi K3.2 Flash 模型上线」，写调用名 `kimi-k3.2-flash`，支持 100 万 tokens 上下文与原生图片、视频输入。这一节没有单独的日历日。模型列表把 `kimi-k3.2-flash` 列在当前可用的多模态模型里，不再写尚未上线。

国内模型介绍页写全上下文统一单价，输入 ¥2.00 / MTok、输出 ¥8.00 / MTok、缓存命中 ¥0.04 / MTok。国内开放平台首页同一组数字，并写缓存写入 ¥2.00 / MTok。思考一直开着，`reasoning_effort` 五档是 `low`、`medium`、`high`、`xhigh`、`max`，默认 `max`。`max_completion_tokens` 默认 131072，上限 1048576。`temperature`、`top_p`、`n`、`presence_penalty`、`frequency_penalty` 写成固定值，不要显式传入。视觉输入不支持公网图片 URL。联网搜索写成正在更新，近期不建议用于生产。定价说明页这次没有抽出价格表，1 小时档缓存写入单价待核实。

国际站模型列表同样把 `kimi-k3.2-flash` 列为当前可用。国际站首页写输入 $0.30 / MTok、输出 $1.20 / MTok、缓存写入 $0.30 / MTok、缓存命中 $0.006 / MTok。国际站模型介绍页的输入、输出、缓存命中与首页一致。国际站定价说明页这次也没有抽出价格表。

技术博客日期仍是 2026-12-25，仍写 API 和权重放到随后几周。Hugging Face 的 moonshotai 列表按最近修改排序，最新仍是 `moonshotai/Kimi-K3.1-Pro`，没有 K3.2 Flash 仓库。12 月 23 日 inbox 已记发布和当时 API 未开放，12 月 26 日 inbox 已记 OpenRouter 上架。这一条只记官方 API 现已可调用。

猜测挂靠：官方 API 上架和目录价，在 G。这是对标厂商的公开供给和价格，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-29：新建，status=open。
