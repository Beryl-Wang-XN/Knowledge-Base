---
title: vLLM Semantic Router 开源决策模型 MOBIUS-1 Flash
captured: 2026-12-29
from: intel
module: D
business: false
status: open
review_after:
entry:
sources:
  - name: Hugging Face vllm-sr/mobius-1-flash
    url: https://huggingface.co/vllm-sr/mobius-1-flash
    tier: 一手
  - name: Hugging Face vllm-sr/mobius-1-flash API
    url: https://huggingface.co/api/models/vllm-sr/mobius-1-flash
    tier: 一手
  - name: Hugging Face vllm-sr/mobius-1-flash 提交记录
    url: https://huggingface.co/vllm-sr/mobius-1-flash/commits/main
    tier: 一手
  - name: Hugging Face vllm-sr/mobius-1-flash-FP8 API
    url: https://huggingface.co/api/models/vllm-sr/mobius-1-flash-FP8
    tier: 一手
  - name: vLLM Semantic Router 配方
    url: https://github.com/vllm-project/semantic-router/blob/main/recipes/decision-models/vllm-sr/mobius-1-flash.yaml
    tier: 一手
---

## 是什么

Hugging Face 仓库 `vllm-sr/mobius-1-flash` 现在公开、未设 gated。API 的 `createdAt` 是 2026-12-28T01:36:24.000Z，`lastModified` 是 2026-12-28T06:25:54.000Z。提交记录只有一条，标题是 MOBIUS-1 Flash，页面写 Dec 28。许可是 Apache-2.0。safetensors 合计 7,936,684,544，全部是 BF16；`usedStorage` 是 17,747,321,573 字节。模型页标题写 Model size 8B params。模型卡正文写 9B，并写 32 层里中间 12 层用同一套权重跑两遍，深度相当于 44 层。两处参数口径不合成。

模型卡把这款写成决策模型，输入文本、图像、视频或 PDF，输出答案和把握程度，不写长文。问题类型九种：Choice、Yes / No、Score、Extract、Span、Verify、Relation、Box、Track。BF16 权重写成 15.7 GiB，适配 24 GB 卡。FP8 仓库 `createdAt` 是 2026-12-26T06:45:17.000Z，日期在本窗口之前，不另开一条。模型卡写 FP8 权重 9.2 GiB、INT4 权重 6.4 GiB。Decision Bench 的 93.1%、FP8 的 92.8%、INT4 的 92.3%，以及 64 问 222 ms，都是作者自己跑的数字。Artificial Analysis 和 OpenRouter 这次没有对上这款模型。semantic-router 配方把 `date_added` 写成 2026-12-28，`model_id` 写成 `vllm-sr/mobius-1-flash`。

猜测挂靠：给路由和窄决策用的开源模型，在 D。没有目录价，`business: false`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-29：新建，status=open。
