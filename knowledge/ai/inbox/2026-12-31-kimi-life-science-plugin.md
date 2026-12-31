---
title: Kimi 发布 Life Science Plugin 早期版本，并写上 Hosted Agents 可用
captured: 2026-12-31
from: intel
module: F
business: true
status: open
review_after:
entry:
sources:
  - name: Kimi 官方新闻
    url: https://www.kimi.ai/news/open-model-for-science
    tier: 一手
  - name: Kimi Hosted Agents Plugins
    url: https://platform.kimi.ai/docs/hosted-agents/plugins
    tier: 一手
  - name: Kimi Hosted Agents Pricing
    url: https://platform.kimi.ai/docs/pricing/hosted-agents
    tier: 一手
  - name: Kimi 国内托管智能体定价
    url: https://platform.moonshot.cn/docs/pricing/hosted-agents
    tier: 一手
  - name: Kimi 国内平台发布记录
    url: https://platform.moonshot.cn/docs/changelog
    tier: 一手
---

## 是什么

Kimi 官方新闻日期是 2026-12-30，标题是 Open Models for Science: How Researchers Use Kimi。页上另有一条 Update - December 30, 2026，写 Kimi Life Science Plugin 现已可在 Kimi Hosted Agents 上使用，并可通过 Kimi API 访问。正文写今天推出 Kimi Life Science Plugin，可在 Kimi Work 和 Kimi.ai 安装。一次安装提供 20 项科研技能，并连接 10 个以上生物医学数据库，覆盖靶点评估、多组学分析、从头蛋白设计、论文图和稿件起草。官方写这是 early release。新闻没有模型 ID，也没有这款插件的单价。

新闻列出的数据库包括 PubMed、Open Targets、ClinicalTrials.gov、ChEMBL、RCSB PDB、AlphaFold DB、UniProt。技能分组写成生物信息与科学计算、靶点评估与结构分析、蛋白设计与筛选、科学可视化与学术写作。蛋白设计演示用了 BoltzGen、Chai-1、Boltz-2 和 ChimeraX，这是厂商自己的演示。新闻还写 Benchling 与 Applied Compute、NVIDIA 一起，用 2,000 个湿实验任务后训练 Kimi K3，BenchBench-Protocol 从 46.9% 升到 71.8%。这是合作方后训练结果，不是这个插件自己的评测。

插件文档写官方插件单独计费，单价见 Hosted Agents Pricing。这次打开国际站和国内站的托管智能体定价页，都能看到总费用公式：沙箱按时长，国际站 $0.02/小时，国内站 ¥0.072/小时；模型推理按所选模型计价；插件按调用次数乘单价。两页的插件价目表这次都没有抽出具体行，Life Science Plugin 的每次调用单价待核实。国内平台发布记录最新仍是 2026 年 12 月的 Kimi K3.2 Flash 上线，没有单独的插件条目。

猜测挂靠：供应商产品供给，在 F。插件按次计费，但这次没有核对到单价，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-31：新建，status=open。
