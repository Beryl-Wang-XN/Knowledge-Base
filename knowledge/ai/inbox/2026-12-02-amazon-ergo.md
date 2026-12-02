---
title: Amazon Ergo-1.0 在 Bedrock 一般可用，开源权重并列出目录价
captured: 2026-12-02
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: AWS What's New Amazon Ergo
    url: https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/
    tier: 一手
  - name: Amazon Bedrock Ergo-1.0 模型卡
    url: https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html
    tier: 一手
  - name: Amazon Ergo 定价
    url: https://aws.amazon.com/products/ergo/pricing/
    tier: 一手
  - name: AWS 新闻博客 ambitious agents
    url: https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/
    tier: 一手
  - name: Artificial Analysis changelog
    url: https://artificialanalysis.ai/changelog
    tier: 一手
---

## 是什么

AWS What's New 的发布日是 2026-12-01。Amazon Ergo 作为开源权重基础模型进入 Amazon Bedrock，面向软件工程和智能体工作流。模型卡把型号写成 Amazon Ergo-1.0，发布日同样是 2026-12-01，状态 Active。停用至少提前 45 天通知。它是混合专家 Transformer，总参数 1.1 万亿，每个 token 激活 550 亿。上下文 1M token，最大输出 128K token（131,072）。知识截止是 2026 年 5 月。输入和输出都是文本。接口是 Responses、Chat Completions、Converse 和 InvokeModel，端点是 `bedrock-runtime`。

模型 ID 是 `amazon.ergo-1.0`。不支持区域内推理。美国地理跨区域 ID 是 `us.amazon.ergo-1.0`，源区域是弗吉尼亚北部、俄亥俄、北加州和俄勒冈。全球跨区域 ID 是 `global.amazon.ergo-1.0`。What's New 写美国跨区域只在这四个美国区域之间路由，数据留在美国；全球跨区域可以路由到已启用该模型的区域，包括欧盟和亚太，并写中国不可用。模型卡的 Geo: US 表里，四个美国源区域的目的地列这次只显示 `us-east-2`（俄亥俄）。和 What's New 的四区域说法没有对上，实际目的地待核实。模型卡的全球列里，香港、阿联酋、沙特和巴林这几行没有勾选。许可证名称是 Amazon Ergo Open-Weights License，许可证正文这次没打开。权重页写可以在 Hugging Face 下载后自托管，仓库页这次没打开。

定价页和模型卡的按量价一致，单位是每百万 token。全球跨区域：输入 $1.00，输出 $3.00，缓存读取 $0.03，30 分钟缓存写入 $1.25。美国跨区域：输入 $1.10，输出 $3.30，缓存读取 $0.033，30 分钟缓存写入 $1.375。Standard、Flex 和 Batch 同价。模型卡写支持流式、隐式和显式提示缓存、客户端工具、服务端网页搜索、结构化输出、系统提示、调用日志、Guardrails、摘要式推理、批量推理和应用推理配置。同一张表写不支持知识库、Intelligent prompt routing、Count tokens 和水印。示例代码里的 `reasoning_effort` 是 `low`、`medium`、`high`、`xhigh`、`max`，并写 `none` 会返回 400。

模型卡写 Bedrock 上输出超过每秒 400 token，并带零数据保留和零操作员访问。新闻博客同日写 Turbo 模式每秒 2,200 个输出 token，限量预览，价格以后再公布。同一篇博客把内部留出评测写成：比 Kimi K3.1 Pro 快 50%、成本低 10%；相对 Opus 5.5，速度是 3.5 倍、成本是十分之一。这是 Amazon 自己的留出评测，不是独立复测。公开基准只点了名字：DeepSWE、AutomationBench-AA、Terminal-Bench Science 0.1，博客没有给分数。Artificial Analysis changelog 在 2026-12-01 给 Amazon Ergo 的 Intelligence Index 是 38，并写 Bedrock 的性能结果已经可用。分数位移和速度没有另抄。

猜测挂靠：新模型的规格、渠道、目录价和榜单分在 G。这是云厂商自有模型和标价，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-02：新建，status=open。
