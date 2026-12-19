---
title: Artificial Analysis 发布 TinkerBench-AA，Astra 的 Pareto Lift Score 为 30.5
captured: 2026-12-19
from: intel
module: G
business: false
status: open
review_after:
entry:
sources:
  - name: Artificial Analysis 文章
    url: https://artificialanalysis.ai/articles/tinkerbench-aa
    tier: 一手
  - name: Artificial Analysis changelog
    url: https://artificialanalysis.ai/changelog
    tier: 一手
  - name: Artificial Analysis 方法页
    url: https://artificialanalysis.ai/methodology/intelligence-benchmarking
    tier: 一手
---

## 是什么

Artificial Analysis 文章和 changelog 都是 December 18, 2026。TinkerBench-AA 是他们和 Thinking Machines 一起做的榜，测智能体用 Tinker 给现成小模型做微调之后，能把推理成本对效果的帕累托前沿推多远。不计入同日发布的 Intelligence Index v5.1。

文章写数据集共 20 题，10 道公开、10 道私有留出，和 Proximal 一起做。例子点了时间序列预测和图像描摹。发布时 GPT-6.3 Astra（max）的 Pareto Lift Score 是 30.5，Claude Fable 5.2（max）27.2，Gemini 4 Neon（xhigh）23.4。文章写 Astra 微调出来的模型平均比未训练起点便宜约 25 倍，0 到 100 的质量标尺上大约高 25 分。

方法页写每题跑 2 次。智能体用 Stirrup，最多 2,000 轮、22 小时，沙箱只能碰到 Tinker API。每次运行的 Tinker 预算是 $250。交不出有效检查点记 0。质量信用和效率信用都从 0 到 1。帕累托提升分是训练后的模型在起点模型矩形之外多盖住的面积比例；0 是没有超出现成模型，100 是达到该题上限并且成本不高于限额的千分之一。模型总分是 20 题的平均，每题再平均各次运行。被供应商安全策略拦住的运行不进平均；一题全部被拦则该题记 0。

文章写，开源权重模型有 40% 的运行交出来的检查点质量低于自己选的未训练底座、但更便宜，其中 88% 仍得到正分。前五名只有大约 10% 的运行质量低于未训练底座。OpenAI、Anthropic、Google 的领先模型在 70% 的运行里从 Inkling 2 Mini 起步。预算用量从 Grok 4.7 的每题 23% 到 Gemini 4 Neon 的平均 92%。Astra 每题在 Tinker 上比 Neon 少花大约 $63，帕累托提升分高 7 分。SVG 那一节写一次将近 10 小时的运行，相对 Inkling 2 Mini 大约便宜 20 倍、SVG 质量高 62%，并写成拿到将近一半的可能信用。各模型的完整名次表留在原文。

猜测挂靠：新的模型评测在 G。预算和任务费用是评测设置，不是目录价，`business: false`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-19：新建，status=open。
