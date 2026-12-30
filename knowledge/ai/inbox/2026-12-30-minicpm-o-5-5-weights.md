---
title: OpenBMB 开源 MiniCPM-o 5.5 权重，公开价目表尚未列出这款
captured: 2026-12-30
from: intel
module: F
business: true
status: open
review_after:
entry:
sources:
  - name: OpenBMB MiniCPM-o README
    url: https://raw.githubusercontent.com/OpenBMB/MiniCPM-o/main/README.md
    tier: 一手
  - name: OpenBMB MiniCPM-o 5.5 模型页
    url: https://openbmb.cn/en/model/minicpm-o-5-5
    tier: 一手
  - name: Hugging Face openbmb/MiniCPM-o-5_5
    url: https://huggingface.co/openbmb/MiniCPM-o-5_5
    tier: 一手
  - name: Hugging Face openbmb/MiniCPM-o-5_5 API
    url: https://huggingface.co/api/models/openbmb/MiniCPM-o-5_5
    tier: 一手
  - name: Hugging Face openbmb/MiniCPM-o-5_5 提交记录
    url: https://huggingface.co/openbmb/MiniCPM-o-5_5/commits/main
    tier: 一手
  - name: ModelBest 模型列表及价格
    url: https://platform.modelbest.ai/console/docs/models
    tier: 一手
  - name: ModelBest 中文模型列表及价格
    url: https://platform.modelbest.cn/console/docs/models
    tier: 一手
  - name: OpenRouter Models API
    url: https://openrouter.ai/api/v1/models
    tier: 一手
---

## 是什么

OpenBMB 的 MiniCPM-o 仓库 README 在 News 里有一条日期是 2026-12-29，写正式开源 MiniCPM-o 5.5，技术博客、模型权重和部署指南现已发布。同一节还写 2026-12-23 已发布 MiniCPM-o 5.5 API。12 月 23 日的 API 发布落在更早的窗口，以前没有留下文件，这次不补记 API 上线本身。GitHub 拉取请求 “Open-source release of MiniCPM-o 5.5” 的合并时间是 2026-12-29T15:15:23Z。

README 和 OpenBMB 模型页把这款写成 35B-A3B MoE，原生全双工全模态，可在持续接收音视频的同时说话、推理和调用工具。模型页写 Omni-StreamingEval 76.6、FDB v1.5 平均 86.4、FDB v3 首次尝试成功率 60%。README 还写 M4 iPad 上内存从 42.4 GiB 降到 7.58 GiB，P95 决策延迟从 2.28 秒到 0.88 秒。这些是厂商自己的数字。许可写成 Apache-2.0。

Hugging Face 仓库 `openbmb/MiniCPM-o-5_5` 现在公开、未设 gated。API 的 `createdAt` 是 2026-12-28T07:14:29.000Z，`lastModified` 是 2026-12-29T17:09:19.000Z。提交记录里，12 月 28 日是 initial commit 和 init model，12 月 29 日是模型卡和说明更新。safetensors 合计 35,944,829,138，全部是 BF16；`usedStorage` 是 73,244,641,649 字节。同日还更新了 GGUF、AWQ、GPTQ 仓库，并新建 `openbmb/MiniCPM-o-5_5-VL-only-DSpark`，`createdAt` 是 2026-12-29T10:15:28.000Z。量化仓库和草稿模型不另开条目。

这次打开 ModelBest 中英文价目表，更新时间都是 2026 年 12 月 29 日。表里仍是 MiniCPM-o-4.5-Realtime 等旧行，没有 MiniCPM-o 5.5。API 单价待核实。OpenRouter Models API 这次没有这款。Artificial Analysis 的 MiniCPM-o 5.5 模型页返回 404。

猜测挂靠：开源全双工模型的公开发布，在 F。这是供应商公开供给，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-30：新建，status=open。
