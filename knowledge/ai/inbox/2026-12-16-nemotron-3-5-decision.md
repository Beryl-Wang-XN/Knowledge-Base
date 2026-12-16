---
title: NVIDIA 放出 Nemotron 3.5 Decision，Decision Index 为 66
captured: 2026-12-16
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: NVIDIA 技术博客
    url: https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/
    tier: 一手
  - name: Hugging Face 模型卡
    url: https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16
    tier: 一手
  - name: Hugging Face 模型 API
    url: https://huggingface.co/api/models/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16
    tier: 一手
  - name: Artificial Analysis 文章
    url: https://artificialanalysis.ai/articles/nvidia-nemotron-3-5-decision
    tier: 一手
---

## 是什么

NVIDIA 技术博客的日期是 Dec 15, 2026。Nemotron 3.5 Decision 写成当天可用的开放 8B 决策模型。输入是 state、question 和 options，返回每个选项的概率，不生成文本。博客把两种模式叫 fast 和 accurate：fast 是同一份 state 一次读完、回答全部问题；accurate 是每道题连同 state 再读一遍。

BF16 模型卡的 Release Date 写成 Hugging Face 和 NVIDIA API Catalog 都是 December 15, 2026。卡上的合计参数是 8.49B，架构是带双向注意力的 Ministral 3 稠密 Transformer，精度 BF16，单次读取最长 131,072 token。默认是 accuracy mode，每道题单独读；throughput mode 把同一份 state 上的多道题合成一次读取。许可证是 OpenMDW 1.1。部署写成 Ampere 及更新，BF16 权重大约 17 GB 再加推理开销。卡上另有 NVFP4 仓库 `nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4`，写明 Blackwell 上推荐 NVFP4，Hopper 上用 BF16。NVFP4 仓库的参数量这次没打开。

Hugging Face 模型 API：`createdAt` 是 2026-11-06T09:46:49.000Z，`lastModified` 是 2026-12-15T13:10:30.000Z。不把仓库创建日改写成这次公开。safetensors 的 BF16 合计是 8,489,553,920。许可证字段是 openmdw-1.1。底座写成 `nvidia/Nemotron-Labs-Diffusion-8B`。

Artificial Analysis 文章也是 December 15, 2026。Decision Index 66，写成开放权重、10B 参数以下并列第一。上下文写成 128k，参数写成 8B，和模型卡的 8.49B、131,072 没有对齐。Time per Task 平均 98 毫秒，测的是预发布的 DeepInfra 端点、NVFP4 权重。模型卡把同一分数写成 Decision Index v2.1，配置是 NVFP4、throughput mode、DeepInfra。卡上的分项是 AA-Paperclip 58、EvalSafe-O*NET-AA 83、When2Call 95、AA-Omniscience-Decision v1.1 57、HLE-MultiChoice v1.1 48、AA-Symmetry v1.1 75。文章只点了 Paperclip 的 58，和卡一致。另一行是 Hugging Face Decision Index 0.4.1 的 Full score 56.53，也是 NVFP4、throughput mode、一张 RTX PRO 6000。博客写这张卡上的中位延迟大约 18 毫秒，和 AA 的 98 毫秒不是同一次测量。

博客列出的托管和部署包括 OpenRouter、BLACKBOX.AI、SageMaker JumpStart、Google Cloud、Microsoft Foundry、Baseten、Crusoe、DeepInfra、GMI Cloud、Lambda、NVIDIA NIM，以及 vLLM、SGLang、llama.cpp。这次打开的博客和 AA 文章没有目录价。12 月 1 日的预告不并进去。博客里的客户自测不抄进这一条。

猜测挂靠：开放权重模型的规格和榜单分在 G。这是供应商放出的模型，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-16：新建，status=open。
