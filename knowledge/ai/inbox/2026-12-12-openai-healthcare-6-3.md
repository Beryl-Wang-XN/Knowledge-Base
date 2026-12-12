---
title: 三款新的医疗模型配置进入 Responses API
captured: 2026-12-12
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: OpenAI API changelog
    url: https://developers.openai.com/api/docs/changelog
    tier: 一手
  - name: OpenAI 模型发布说明
    url: https://help.openai.com/en/articles/9624314-model-release-notes
    tier: 一手
  - name: OpenAI API 定价页
    url: https://developers.openai.com/api/docs/pricing
    tier: 一手
  - name: Healthcare model configurations
    url: https://help.openai.com/en/articles/20001656-healthcare-model-configurations-in-the-openai-api
    tier: 一手
---

## 是什么

OpenAI API changelog 的 Dec 11 另有一节：合格客户可以在 Responses API 使用 `gpt-6.3-astra-healthcare`、`gpt-6.1-terra-healthcare` 和 `gpt-6-luna-healthcare`。这些模型使用网页搜索时，搜索的是专用医疗来源索引。帮助中心模型发布说明的 December 11, 2026 写的是同一批配置，并写可以引用医学证据。

定价页标准档短上下文，每百万 token，列顺序是输入、输出、缓存读、30 分钟写入、12 小时写入：

- `gpt-6.3-astra-healthcare`：$8.00 / $40.00 / $0.40 / $10.00 / $20.00
- `gpt-6.1-terra-healthcare`：$1.00 / $5.00 / $0.05 / $1.25 / $2.50
- `gpt-6-luna-healthcare`：$0.10 / $0.50 / $0.01 / $0.125 / $0.25

同一页的长上下文数据，列顺序相同：

- `gpt-6.3-astra-healthcare`：$16.00 / $60.00 / $0.80 / $20.00 / $40.00
- `gpt-6.1-terra-healthcare`：$2.00 / $7.50 / $0.10 / $2.50 / $5.00
- `gpt-6-luna-healthcare`：$0.20 / $0.75 / $0.02 / $0.25 / $0.50

定价页写，这里列出的 Healthcare model configurations 有促销价，至少到 2026-12-31。区域驻留端点对 2026-03-05 及之后发布的模型加 10%。Fast 短上下文那一行把这三款的输入、输出和缓存读写成标准短上下文的 2 倍，写入价不在这一行。

帮助中心文章的示例模型 ID 仍是 `gpt-6.2-astra-healthcare`。要把网页搜索限制在医疗索引、关掉外部网页，工具写成 `{"type": "web_search", "external_web_access": false}`。文章写，能用这些配置本身并不授权处理受保护健康信息；处理 PHI 之前，组织要有适用的 Business Associate Agreement，并满足账户和工具配置要求。

11 月 24 日已经记下的四款医疗配置不并进去。

猜测挂靠：模型档案在 G。这是友商的新模型 ID 和标价，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-12：新建，status=open。
