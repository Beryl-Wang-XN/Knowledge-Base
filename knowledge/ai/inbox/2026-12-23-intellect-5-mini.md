---
title: Prime Intellect 公布 INTELLECT-5-mini 预训练结果，87B 总参数、3.6B 激活
captured: 2026-12-23
from: intel
module: G
business: false
status: open
review_after:
entry:
sources:
  - name: Prime Intellect 博客
    url: https://www.primeintellect.ai/pretraining
    tier: 一手
  - name: Prime Intellect 博客列表
    url: https://www.primeintellect.ai/blog
    tier: 一手
  - name: Hugging Face Prime Intellect 组织页
    url: https://huggingface.co/PrimeIntellect
    tier: 一手
---

## 是什么

Prime Intellect 博客日期是 DEC 22ND, 2026。博客列表同一天有这篇，分类是 Research。文章写预训练团队成立不到两个月，已经从头训练完 INTELLECT-5-mini：总参数 87B，每个 token 激活 3.6B。训练用了 5.5 万亿 token，在 1,024 张 H100 上跑了五天半。文章把 INTELLECT-5 写成一组从头预训练的开放模型，并写更大的 INTELLECT-5 仍在训练，技术报告随后发布。

文章用 UncheatableEval 评估训练过程中的 82 个检查点，对照 27 个其他基座模型。过滤后留下 7,500 篇文档里的 5,525 篇。在 5.5 万亿 token 时，整体损失 0.5540 bits per byte，代码 0.3485。文章写，整体损失更低的十个模型里，有九个按他们的估算用了超过 12 倍的预训练算力。Hy4 Flash 的估算是 9.9 倍，前提是假设它的每激活参数训练 token 数与 INTELLECT-5-mini 相同。预训练算力按 `6 × active_parameters × training_tokens` 估算。内部代码榜的完整名次这次没有逐行核对。这些是厂商自己的损失和算力估算，不并进 Artificial Analysis 或 LiveBench。

文章写训练全程由 operator agent 盯着 1,024 张 H100，goodput 91.6%，基础设施侧没有人工介入。Hugging Face 组织页这次看到的最新模型仍是 INTELLECT-4 和 INTELLECT-4-BF16，没有 INTELLECT-5-mini 仓库。权重、许可证、上下文长度和目录价都没有出现在打开的页面上，待核实。OpenRouter 和 Artificial Analysis 这次没有打开对应模型页。

猜测挂靠：新模型身份和规格在 G。还没有上架和标价，`business: false`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-23：新建，status=open。
