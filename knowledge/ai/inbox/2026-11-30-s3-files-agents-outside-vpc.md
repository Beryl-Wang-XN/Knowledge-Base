---
title: S3 Files 允许 VPC 外的智能体直接挂载
captured: 2026-11-30
from: intel
module: D-serving
business: true
status: open
review_after:
entry:
sources:
  - name: AWS What's New
    url: https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-files-mount-agents-outside-vpc/
    tier: 一手
---

## 是什么

AWS What's New 在 2026-11-29 写，Amazon S3 Files 可以从 VPC 之外的智能体挂载，智能体把 Amazon S3 里的数据当文件用。公告点名的运行环境是 Amazon Bedrock AgentCore Runtime 和 AWS Lambda MicroVM 上的容器。这两处默认不连客户的 VPC。原先要从这些智能体挂载文件系统，得先给 AgentCore Runtime 和 Lambda MicroVM 配上 VPC 访问。现在不用配 VPC 就能挂载。

从 VPC 外访问默认关闭，只对授予权限的 IAM 角色和用户开放。智能体必须和文件系统在同一个 AWS 区域。Amazon EFS 也可以从 VPC 外的智能体挂载。两项都不另收费，区域是各自已经提供该服务的全部 AWS 区域。公告没有逐区列出清单，区域清单 **待核实**。

猜测挂靠：智能体运行时怎么接到共享文件在 D。这是供应商给 AgentCore 和 Lambda 智能体加的存储路径，并且写明不另收费，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-11-30：新建，status=open。
