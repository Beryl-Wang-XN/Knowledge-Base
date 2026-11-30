---
title: WorkSpaces 预览里人和智能体共用桌面，模型走 Bedrock
captured: 2026-11-30
from: intel
module: D-serving
business: true
status: open
review_after:
entry:
sources:
  - name: AWS What's New
    url: https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-workspaces-agentic-preview/
    tier: 一手
---

## 是什么

AWS What's New 在 2026-11-29 写，Amazon WorkSpaces 的智能体能力进入预览。每个用户的 WorkSpace 里带一个按角色配置、受组织策略约束的 AI 智能体，用户从第一次登录就能用，不必再单独安装 AI 工具。人和智能体通过聊天、终端或完整桌面一起工作。智能体跑在用户的 WorkSpace 里，只用该任务需要的文件和已批准工具，并在沙箱中运行。

管理员在控制台按角色分配预配置的 WorkSpace，里面包含该角色要用的模型、连接器、技能和策略，之后仍可调整。管理员选择每个角色可用的 Amazon Bedrock 模型，把智能体接到已批准的工具（公告点名 GitHub 和 Asana），并把组织标准发布成可复用的技能和工作流。策略管智能体的互联网、文件和工具。

模型调用走客户自己 AWS 账户里的 Amazon Bedrock，出现在现有账单和账户控制里。智能体的模型和连接器凭证不存在 WorkSpace 上。模型用量日志送到客户的 Amazon CloudWatch、Amazon S3 或 Amazon Data Firehose。请求在美国区域经跨区域推理处理。

预览在美国东部（俄亥俄）。预览期间这项能力不另收费，客户按 WorkSpaces 和 Amazon Bedrock 的标准价付费。公告没有写可选的模型 ID，也没有写这两项的具体单价，单价 **待核实**。

猜测挂靠：智能体运行时和 Bedrock 调用路径在 D。这是供应商的新预览，并且写明了预览期不计附加费、用量走 Bedrock 标准价，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-11-30：新建，status=open。
