---
title: GitHub Copilot 一般可用 Claude Opus 5.6 与 Sonnet 5.6，按供应商目录价计费
captured: 2026-12-22
from: intel
module: F
business: true
status: open
review_after:
entry:
sources:
  - name: GitHub Changelog
    url: https://github.blog/changelog/2026-12-21-claude-opus-5-6-and-claude-sonnet-5-6-in-github-copilot/
    tier: 一手
---

## 是什么

GitHub Changelog 的日期是 December 21, 2026。Claude Opus 5.6 和 Claude Sonnet 5.6 在 GitHub Copilot 一般可用。用量按供应商目录价、走用量计费。Changelog 指向 Copilot 的 Models and pricing，这次没打开那一页，Copilot 侧展示价待核实。

Opus 5.6 提供给 Copilot Pro+、Max、Business 和 Enterprise。Sonnet 5.6 另外还给 Pro。可选表面包括 Visual Studio Code、Visual Studio、Copilot CLI、Copilot cloud agent、GitHub Copilot app、github.com、iOS 与 Android 上的 GitHub Mobile、JetBrains IDE、Xcode 和 Eclipse。上线是逐步的。

Opus 5.6 默认要数据保留，用来跑 Anthropic 的安全分类器。符合条件的企业可以申请零数据保留。没有 ZDR 的组织里，Opus 5.6 默认关闭，管理员要先看数据保留说明再打开策略。有 ZDR 的企业按平常的默认启用策略处理。Sonnet 5.6 仍走平常的默认启用。没有 ZDR 时，Anthropic 会保留提示和输出以运行安全分类器，这些数据不用于训练。

猜测挂靠：分发渠道在 F。这是友商渠道上架，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-22：新建，status=open。
