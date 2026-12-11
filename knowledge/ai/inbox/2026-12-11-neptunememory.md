---
title: Amazon Neptune 发布开源智能体记忆 NeptuneMemory
captured: 2026-12-11
from: intel
module: D-serving
business: true
status: open
review_after:
entry:
sources:
  - name: AWS What's New
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/neptunememory-amazon-neptune/
    tier: 一手
---

## 是什么

AWS What's New 的日期是 Dec 10, 2026。NeptuneMemory 是开源的图记忆，给智能体跨会话、团队和项目保留长期记忆，存在 Amazon Neptune Analytics 的共享上下文图里。它是 MCP 服务器，公告点名 Kiro CLI、Claude Code、Codex、Cursor，以及其他兼容 MCP 的 harness。多人、多个智能体可以共用同一份记忆。每一轮会被记下，当前项目的规则会加进提示。

图里保留决定、理由、证据、由此产生的规则，以及用过之后被评分的流程。公告写内部测试里，按图检索再注入，用到的上下文 token 最多比把同一份知识从 markdown 载入少 80 倍。

它跑在客户自己的 AWS 账户里。持续、用量大的团队用预置的 Neptune Analytics 图；个人和较轻的团队用 Neptune Graph Sessions，空闲时缩到零。GitHub 上是 Apache 2.0。公告写只为它使用的 Neptune Analytics 资源付费。区域清单和小时单价没打开。

猜测挂靠：智能体上下文怎么留、怎么送回请求，在 D。这是供应商的新组件，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-11：新建，status=open。
