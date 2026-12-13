---
title: GitHub Copilot 的 SDK 和命令行可以调用决策模型，公开预览
captured: 2026-12-13
from: intel
module: F-landscape
business: true
status: open
review_after:
entry:
sources:
  - name: GitHub Changelog
    url: https://blog.github.com/changelog/2026-12-12-decision-models-in-github-copilot-cli-and-sdk/
    tier: 一手
---

## 是什么

GitHub Changelog 的日期是 December 12, 2026。决策模型进入公开预览，可以在 Copilot SDK 和全部客户端里以程序方式调用。交互式的模型选择器里不出现。全部 GitHub Copilot 方案都能用。Changelog 没有写单价，也没有写每个问题扣多少额度。

Changelog 写，这类模型用一次前向回答结构化的是否、多选和打分，并给每个答案概率，不必再花一整轮对话。SDK 用 `decisions.ask`，一次请求在共享上下文上最多问 32 个结构化问题。`models.list` 可以发现可用的决策模型，Changelog 点名 `gpt-6-luna-decisions` 和 `microsoft-decision-1-1`。命令行是 `copilot -p` 加 `--decision`，标准输入作为共享上下文，可以输出简短文本或 JSONL。`--decision` 写成 boolean 或多选。

猜测挂靠：渠道和模型供给在 F。这是友商把决策模型放进 Copilot，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-13：新建，status=open。
