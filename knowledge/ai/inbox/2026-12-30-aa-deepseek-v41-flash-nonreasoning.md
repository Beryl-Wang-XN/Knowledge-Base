---
title: Artificial Analysis 补上 DeepSeek V4.1 Flash 1214 的非推理档，Intelligence Index 为 25
captured: 2026-12-30
from: intel
module: G
business: false
status: open
review_after:
entry:
sources:
  - name: Artificial Analysis changelog
    url: https://artificialanalysis.ai/changelog
    tier: 一手
  - name: Artificial Analysis DeepSeek V4.1 Flash 1214 模型页
    url: https://artificialanalysis.ai/models/deepseek-v4-1-flash
    tier: 一手
---

## 是什么

Artificial Analysis changelog 在 28 Dec 2026 新增 DeepSeek V4.1 Flash 1214 (Non-reasoning)，Intelligence Index 写成 25。同一天还有多家供应商对这一档的性能结果。供应商性能点不另开条目。12 月 29 日 inbox 已记同一天的 Low 档，当时模型页写 Low 的 Time per Task 和 Output Speed 都是「-」。这一条记这次看到的非推理档。

模型页把四档写成 max 40、high 37、low 35、non-reasoning 25。FAQ 写发布日仍是 December 14, 2026，并写 Intelligence Index 评测时每任务输出 token：max 292k、high 279k、low 188k、non-reasoning 111k。Time per Task 分别是 22.1、20.7、12.5、8.0 分钟。Output Speed 分别是 221、225、251、230 tok/s。非推理档的 Time to first answer token 写成 0.71 秒。FAQ 写 max、high、low 是推理模型，Non-reasoning 不做扩展思维链。参数仍写成 552B，推理时激活 16B，上下文 1M，价格栏 $0.18。页面多处仍写 No publicly available API。

猜测挂靠：已有模型的新评测档，在 G。没有新的官方标价，`business: false`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-30：新建，status=open。
