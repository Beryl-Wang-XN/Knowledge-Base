---
title: Claude Opus 4.8 的 fast mode 已移除，Copilot 同步下架
captured: 2026-12-01
from: intel
module: E-economics
business: true
status: open
review_after:
entry:
sources:
  - name: Claude Platform 发布说明
    url: https://platform.claude.com/docs/en/release-notes/overview
    tier: 一手
  - name: GitHub Changelog
    url: https://github.blog/changelog/2026-11-30-claude-opus-4-8-fast-deprecated-on-november-30-2026/
    tier: 一手
---

## 是什么

2026-11-30 的 Claude Platform 发布说明写明，Claude Opus 4.8 的 fast mode 已经移除。对 `claude-opus-4-8` 带 `speed: "fast"` 的请求现在返回错误。Claude Opus 4.8 本身还在。要继续用这款模型，从请求里拿掉 `speed`。要继续用 fast mode，迁到 Claude Opus 5.5，并保留 `speed: "fast"`。

Claude Managed Agents 里，给 Claude Opus 4.8 设了 `speed: "fast"` 的智能体要逐个更新。想留在这款模型上，要发送一个不含 `speed`、并重复想保留的设置的 `model` 对象。这次更新会生成新的智能体版本。发布说明还写，如果 fast mode 请求可能回退到 Claude Opus 4.8，要检查该模型的回退项。回退时 `speed` 具体怎么设，正文指向 Fallback for fast mode requests，这次没打开，**待核实**。fast mode 和标准档的单价差，发布说明这一节没有写。

同一天的 GitHub Changelog 写，这是跟着 Anthropic 停止访问这款模型。自 2026-11-30 起，Claude Opus 4.8（fast）在 GitHub Copilot 的全部体验里停用，包括 Copilot Chat、行内编辑、ask 和 agent 模式，以及代码补全。模型选择器里已经没有它。表上的建议替代写成 Latest Claude Opus model，没有给出模型 ID。默认开启时，Copilot Enterprise 和 Copilot Business 会自动打开建议的替代模型，除非管理员关了全局默认或单独关掉该模型。不需要再手动移除已停用的模型。这篇没有写单价。

猜测挂靠：拿掉一个加价的速度档，是 E。友商和 Copilot 渠道同时停这个档，`business: true`。10 月 30 日的预告不另开。11 月 16 日 Copilot 停用的是 Claude Opus 4.8 本体（年付个人订阅另有例外），不是这一条的 fast 档。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-01：新建，status=open。
