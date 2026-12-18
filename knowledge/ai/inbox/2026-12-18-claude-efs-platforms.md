---
title: 获批公司可以向自己的客户提供 Claude Enterprise Frontier Safeguards，beta
captured: 2026-12-18
from: intel
module: F
business: true
status: open
review_after:
entry:
sources:
  - name: Claude 平台发布说明
    url: https://platform.claude.com/docs/en/release-notes/overview
    tier: 一手
  - name: Claude 产品更新
    url: https://claude.com/changelog/enterprise-frontier-safeguards-for-platforms-beta
    tier: 一手
  - name: Enterprise Frontier Safeguards 概述
    url: https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/overview
    tier: 一手
  - name: 向客户提供 EFS 的设置说明
    url: https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms-set-up
    tier: 一手
---

## 是什么

Claude 平台发布说明有一节 December 17, 2026。获批的公司可以向自己符合条件的客户提供 Enterprise Frontier Safeguards（EFS）。提供这套能力处于 beta。同日的产品更新写，这些客户可以在该公司的产品里用 zero data retention（ZDR）使用 Claude，并带自动安全监测。产品更新列出的 beta 平台是 Claude Platform、Claude Platform on AWS、Amazon Bedrock 和 Claude on Google Cloud。Microsoft Foundry 写成即将支持。

11 月 10 日和 11 月 24 日的 inbox 已经记下 EFS 本身进入 beta。这一条只记获批公司可以向自己的客户提供，不把那天的范围再写一遍。

概述页写 Anthropic 不对 EFS 收费，EFS 也不改变模型行为、API 定价或速率限制；存储由客户自己的云厂商按读写和出站计费。发布说明和产品更新没有另写单价。概述页还写，EFS 不是 HIPAA 合格服务，不在 Business Associate Agreement 的覆盖里，不要把受保护的健康信息发到打开了 EFS 的工作区。带有 BAA 时，EFS 目前不能用在 Claude Models on Google Cloud（Google managed）和 Amazon Bedrock。设置页写，向客户提供要先由 Anthropic 批准，并在承载客户流量的组织里接受条款；beta 期间要等 Anthropic 完成设置，之后才登记存储桶或打开 EFS。客户流量和本公司自己使用 Claude 要放在不同组织，同一组织里的不同工作区不够。具体请求头名称不在这次打开的发布说明、产品更新和概述页上，待核实。

猜测挂靠：供应商把零数据保留开放给转售方的客户，在 F。这是供应商能力变化，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-18：新建，status=open。
