---
title: AWS Quick 接入 Kiro，席位额度并入共享池
captured: 2026-12-01
from: intel
module: E-economics
business: true
status: open
review_after:
entry:
sources:
  - name: AWS What's New
    url: https://aws.amazon.com/about-aws/whats-new/2026/11/aws-quick-kiro-integration-shared-license/
    tier: 一手
---

## 是什么

AWS What's New 在 2026-11-30 写，AWS Quick 和 Kiro 的集成加深。知道团队要做什么软件的人可以在 Quick 桌面应用里规划，再把 Kiro 叫来写，不用把上下文重讲一遍。公告举的例子是：运营负责人在 Quick 里研究一个报表缺口，Quick 把研究收成任务说明，并在这个人的电脑上启动 Kiro 会话。可以同时开几个 Kiro 会话，并从 Quick 里分别指挥。Kiro 有问题时，Quick 先起草回答；超出权限设置的动作，Kiro 会先请求批准。

共享许可把 Kiro 的额度池扩到 Quick。每个每月 $20 的 Kiro 席位，向该 AWS 账户和该区域共用的池里增加 500 个当月额度。管理员在 Kiro 控制台设额度上限，Quick 的仪表板同时显示两边的用量。一个额度折合多少钱，公告没有写，**待核实**。

区域是美国东部（弗吉尼亚北部）和欧洲（法兰克福）。共享许可面向两类客户：AWS 账户使用 IAM Identity Center 的新 Quick 客户，以及已经在用 Kiro 额度池的客户。管理员要申请预览才能用。公告没有写 Quick 或 Kiro 除此之外的新单价。

猜测挂靠：席位月费和共享额度是 E。这是供应商的打包和额度规则，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-01：新建，status=open。
