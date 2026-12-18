---
title: Perplexity for Engineering 上线，博客写 Coding Agent Index 60.2
captured: 2026-12-18
from: intel
module: F
business: true
status: open
review_after:
entry:
sources:
  - name: Perplexity 博客
    url: https://www.perplexity.ai/hub/blog/introducing-perplexity-for-engineering
    tier: 一手
  - name: Artificial Analysis 文章
    url: https://artificialanalysis.ai/articles/perplexity-cli-ties-github-copilot-fusion-to-lead-the-coding-agent-index
    tier: 一手
---

## 是什么

Perplexity 博客的日期是 Dec 17, 2026，发布 Perplexity for Engineering。它在 Mac 应用或 Perplexity CLI 里切换各家前沿模型，任务走同一个叫 Code Mode 的 harness。Connected Devices 可以把任务放到笔记本、工作站或远程 Linux / GPU 服务器。Teammates 是持久代理。博客目录写当天可在 Pro 和 Max 方案使用。正文没有展开到订阅单价，待核实。

博客写 Artificial Analysis Coding Agent Index 上 Perplexity CLI 排第一，分数 60.2。这组配置是 Gemini 4 Carbon 写代码、Claude Opus 5.5 审阅。博客的表把配置标成 Gemini 4 Carbon（high）加 Claude Opus 5.5 critic（max），三项是 FrontierCode-AA 2.0 的 46.3、Terminal-Bench 4.1 的 67.7、SWE-Atlas-QnA-AA 的 66.7。同一张表里 GitHub Copilot 的 Copilot Fusion 是 60.1。博客写两家自家工具里 Gemini 4 Carbon 是 55、Claude Opus 5.5 是 58。

Artificial Analysis 同日文章写两边都是 60，Perplexity CLI 与 GitHub Copilot Fusion（max）并列领先，不是 60.2 对 60.1。文章写 Perplexity CLI 每个 Coding Agent Index 任务 $10.92，其中 critic 约占 $2.79；Gemini 4 Carbon（high）单独在 Antigravity CLI 是 $9.75，Claude Opus 5.5（max）单独在 Claude Code 是 $12.61，Copilot Fusion（max）同样 60 分但是 $4.13。文章的三项是 46%、68% 和 67%，和博客表上的一位小数没有对齐。

博客另有一节写 Perplexity Computer 在 Terminal-Bench 4.1 上的通过率与自家工具相差不超过两个百分点，API 成本与 Antigravity 持平，比 Codex 低 21%，比 Claude Code 低 28%。同一页的表对不上这句：GPT-6.2 Astra 中档是 Computer 58% 对 Codex 62%，Claude Opus 5.5 低档是 31% 对 Claude Code 28%。页上单独标出的高档一行是 Claude Opus 5.5：Computer 56%、约 $3.04，Claude Code 55%、约 $4.31。这一节比的是 Computer 和自家 harness，不是上面 Coding Agent Index 里 Perplexity CLI 对 Copilot Fusion 的任务费用。

猜测挂靠：编程代理产品和它调用的模型组合在 F。这是对标产品，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-18：新建，status=open。
