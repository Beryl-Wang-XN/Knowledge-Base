---
title: AWS Greenlight 预览，在智能体外执行已批准的规则
captured: 2026-12-02
from: intel
module: D
business: true
status: open
review_after:
entry:
sources:
  - name: AWS What's New Greenlight
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview/
    tier: 一手
  - name: AWS Greenlight for Agents 文档
    url: https://docs.aws.amazon.com/greenlight/latest/userguide/what-is-greenlight.html
    tier: 一手
---

## 是什么

AWS What's New 的发布日是 2026-12-01。AWS Greenlight 进入预览。它用自动推理把规章、流程和专家知识起草成规则，供人复核；也可以从智能体的轨迹里补出没有写下来的规则。默认从一套安全配置开始，只开放已经批准的工具和网络访问。已批准的规则在智能体外执行，每个动作运行前做确定性检查。智能体增加工具或数据后，Greenlight 会根据新轨迹提议更新规则。

预览的入口是 Kiro 的一项能力，以及 Claude Code 和 Codex 的插件。策略部署到 Amazon Bedrock AgentCore Gateway 和 Strands Box。区域是弗吉尼亚北部、俄亥俄、俄勒冈、法兰克福、爱尔兰、斯德哥尔摩和悉尼。What's New 没有写单价。

文档写这是预览，受 AWS Service Terms 约束。策略语言是开源的 Dogwood。在客户批准并确认之前，它不改网关或 Box。强制执行发生在网关的策略引擎或 Strands Box 上，Greenlight 服务本身用来起草和检查。检查结果是 Verified、Not verified 或 Inconclusive。文档里的退款示例这次不当成正式限额。

猜测挂靠：智能体动作的策略和执行点在 D。这是云厂商的新管控服务，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-02：新建，status=open。
