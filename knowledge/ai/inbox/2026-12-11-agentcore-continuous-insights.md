---
title: Bedrock AgentCore 用持续洞察跟踪同一类失败
captured: 2026-12-11
from: intel
module: D-serving
business: true
status: open
review_after:
entry:
sources:
  - name: AWS 机器学习博客
    url: https://aws.amazon.com/blogs/machine-learning/track-agent-failures-with-continuous-insights-in-amazon-bedrock-agentcore/
    tier: 一手
---

## 是什么

AWS 机器学习博客的日期是 10 DEC 2026，宣布 Amazon Bedrock AgentCore 优化里的 continuous insights。它在在线评估打过分的会话上，给同一类失败保持稳定的名字和 ID，而不是每批重新分组。新失败能对上时并进已有洞察；对不上的先留在未分配池，足够多的相似失败再形成新洞察。

打开需要两步：给在线评估加上 Failure Analysis 评估器；对账户和区域调用 UpdateAgentInsightStore，把 `enablementStatus` 设为 `ENABLED`。存储默认关闭，默认用 AWS 拥有的密钥加密，第一次打开时可以改用客户管理的 KMS 密钥。之后自动生成洞察，可用 Agent Insight API 按应用名或批量评估 ID 过滤，也可以归档后再恢复。

博客写洞察在推出时不另收费。产生洞察的 Failure Analysis 评估按 AgentCore Evaluations 的用量计费，费用随评估的会话数增长。可用区域没有写成一份清单。文中的演练区域是美国东部（弗吉尼亚北部）。同一篇里的理赔示例是作者自己跑的样本，不把它写成服务指标。What's New 这次没有对上同日的一条。

猜测挂靠：上线后的失败怎么归并、怎么跟着版本看，在 D。供应商给出了计费边界，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-11：新建，status=open。
