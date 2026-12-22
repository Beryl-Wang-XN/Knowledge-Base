---
title: Claude Opus 5.6 与 Sonnet 5.6 进入 Google Cloud Model Garden
captured: 2026-12-22
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: Gemini platform release notes
    url: https://docs.cloud.google.com/gemini-enterprise-agent-platform/release-notes
    tier: 一手
  - name: Claude Platform 发布说明
    url: https://platform.claude.com/docs/en/release-notes/overview
    tier: 一手
---

## 是什么

Google Cloud 的 Gemini platform release notes 在 December 21, 2026 有两节。Claude Opus 5.6（`claude-opus-5-6`）在 Model Garden 一般可用，并支持 fast mode（`"speed": "fast"`）。Claude Sonnet 5.6（`claude-sonnet-5-6`）也在 Model Garden 可用。这一页没有写单价。

Claude Platform 发布说明同一天写，Claude Models on Google Cloud 的 Anthropic managed 和 Google managed 两侧都上了 Opus 5.6 的 fast mode，请求里设 `speed: "fast"`。Google managed 一侧的价格由 Google Cloud 定。这次没有打开 Google Cloud 的单价页，Cloud 侧标价待核实。Anthropic 发布稿写 Fast mode 输入 $8、输出 $40，那是发布稿里的 Claude 侧说法，不直接当成 Google Cloud 账单价。

猜测挂靠：供应商上架在 G。这是云厂商上架，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-22：新建，status=open。
