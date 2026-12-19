---
title: Meta 放出 Muse Glimmer 1.5，Artificial Analysis 的 Intelligence Index v5.1 为 31
captured: 2026-12-19
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: Meta 研究博客
    url: https://research.meta.ai/blog/muse-glimmer-1-5
    tier: 一手
  - name: Artificial Analysis 文章
    url: https://artificialanalysis.ai/articles/meta-muse-glimmer-1-5
    tier: 一手
  - name: Artificial Analysis 模型页
    url: https://artificialanalysis.ai/models/muse-glimmer-1-5
    tier: 一手
  - name: Artificial Analysis changelog
    url: https://artificialanalysis.ai/changelog
    tier: 一手
---

## 是什么

Meta 研究博客的日期是 December 18, 2026。Muse Glimmer 1.5 写成 300 亿参数的稠密多模态模型，架构与 Muse Glimmer 1.0 相同，努力档从 low 到 xhigh。博客写可在 dev.meta.ai 和 Hugging Face 取得全精度，以及两个量化变体和 DFlash-2 草稿模型，并放出开源包 muse-inference。运行时点了 llama.cpp、ExecuTorch，规模化服务点了 vLLM 和 SGLang，微调点了 TorchTitan。许可证写成 Apache 2.0。博客写接受图像和视频输入。上下文长度没有单独一行；量化说明写，4-bit KV cache 下 32 GB 内存够 100 万 token。INT4 的权重量加 1M KV cache 约 22.1 GiB，NVFP4 约 21.8 GiB，精度下降写成 2.0% 和 1.3%，对照是 16 个基准的准确率平均。表注写运行时和激活缓冲大约另要 2.5 到 3.5 GiB，24 GiB 显卡放下 512K，视觉编码器卸到 CPU 才能放 1M。没有 API 目录价。Hugging Face 仓库名和 safetensors 合计这次没打开，待核实。

Artificial Analysis 文章也是 December 18, 2026。Intelligence Index v5.1 是 31，写成 40B 以下开源权重里最高，下一名 Qwen4 35B A3B（xhigh）是 24。参数写成 30B 稠密。许可证 Apache 2.0，在 Hugging Face。文章写 Meta 首发不在自己的 API 上提供，价格取决于第三方。模型页的输入输出价和每任务费用都是空的，也写没有公开 API。模型页写上下文 1M，默认努力档 xhigh，输入文本和图像，输出文本。博客的视频输入和模型页这句没有对齐。模型页末尾的对照表把 Weights 写成 Not available，同一页的说明又写权重公开、Apache 2.0。两处没有对齐。

分数：文章写 Terminal-Bench 4.1 从 Muse Glimmer（high）的 0.5% 到 34.8%，FrontierCode-AA 2.0 从 1.3% 到 26.2%，AA-Briefcase 从 487 到 1545 Elo。模型页的 Terminal-Bench 4.1 是 34.8%，FrontierCode-AA 2.0 是 26.2%，AA-Briefcase v1.1 是 1545，AA-Omniscience 准确率 20.90%，非幻觉率 66.08%，每个任务输出 74.5k token。博客自测表把 Terminal-Bench 4.1-AA 写成 34.9，AA-Briefcase v1.1 Elo 写成 1,547，和文章的 34.8、1545 没有对齐。FrontierCode-AA 2.0 两边都是 26.2。博客的散点图标题是 Intelligence Index v5.0.2，把 Muse Glimmer 1.5（xhigh）标成 34，输出 token 88.7M。文章和模型页的 v5.1 是 31。不把 34 并进 v5.1。文章写 AA-Omniscience 准确率从 28% 降到 21%，拒答从 5% 升到 51%，幻觉率从 84% 降到 34%。模型页的 20.90% 和 21% 没有对齐；非幻觉率 66.08% 对应的幻觉率大约 33.92%，和文章的 34% 也差一位小数。

文章还写，30B 的 31 分高于 MiMo-V2.6-Pro 的 27（1.02T）和 Mistral Large 4 的 24（1.05T），低于 Amazon Ergo 的 35（1.1T）。FrontierCode-AA 2.0 的 26.2% 接近 Kimi K3.1 Pro 的 25.5%（2.8T）和 Inkling 2 Small 的 25.4%（594B）。

猜测挂靠：模型身份、规格和「没有一方目录价」在 G。这是新的开源权重模型，第三方价格还空着，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-19：新建，status=open。
