---
title: OpenAI 发布 GPT-6.2 Cyber，Daybreak Red 短上下文输入 $40、输出 $200
captured: 2026-12-22
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: OpenAI 新闻室
    url: https://openai.com/index/introducing-gpt-6-2-cyber
    tier: 一手
  - name: OpenAI API changelog
    url: https://developers.openai.com/api/docs/changelog
    tier: 一手
  - name: GPT-6.2 Cyber 模型页
    url: https://developers.openai.com/api/docs/models/gpt-6.2-cyber
    tier: 一手
  - name: OpenAI API 定价页
    url: https://developers.openai.com/api/docs/pricing
    tier: 一手
  - name: OpenRouter 模型页
    url: https://openrouter.ai/openai/gpt-6.2-cyber
    tier: 一手
---

## 是什么

OpenAI 新闻室日期是 December 21, 2026。当天发布 GPT-6.2 Cyber，放在 Daybreak 的网络安全渠道里，面向获批后的授权安全研究。API changelog 同日写，获批组织可以用 Responses API 调用 `gpt-6.2-cyber`。若已经在用 GPT-6 Cyber，切换前要先确认新模型权限。

模型页写：组织需要 Daybreak Red，并且要单独获批 GPT-6.2 Cyber。Responses API 里把 `model` 设成 `gpt-6.2-cyber`，并把 `access_programs.cyber` 设成 `daybreak_red`。上下文 1,050,000，最大输入 922,000，最大输出 128,000，支持 reasoning token。输入和输出都是文本。ZDR 需要 PSP。GPT-6.2 Cyber 与 GPT-6 Cyber 的速率限制分开。

模型页和定价页的 Standard 短上下文单价一致，单位是每百万 token，短上下文指输入不超过 272,000。输入 $40.00，缓存输入 $2.00，输出 $200.00。30 分钟缓存写 $50，12 小时缓存写 $100。输入超过 272,000 后，输入 $80，缓存输入 $4，输出 $300；缓存写分别是 $100 和 $200。同一张专用模型表里，`gpt-6-cyber` 的短上下文是输入 $20、输出 $100、缓存输入 $2。新闻室没有写这些单价。

新闻室还写：全部 Daybreak Red 客户可以在更少拒绝的设置下使用 GPT-6.3 Astra，但部分进攻性安全任务仍有限制。Daybreak Blue 扩大邀请，测试 GPT-6 Astra 和 GPT-6.1 Sol 的更少拒绝版本。新闻室的 ExploitBench Plus 等分数是厂商自测，不并进 Artificial Analysis。这次没有把系统卡里的评测表逐项核对。

OpenRouter 模型页把 Released 写成 Dec 21, 2026。调用名 `openai/gpt-6.2-cyber`。标价输入 $40 / 百万 token、输出 $200 / 百万 token，缓存读 $2。只接受已获批组织的自带 OpenAI key，请求里要把 `access_programs.cyber` 设成 `daybreak_red`，或让 key 默认带上。上下文页头写成 1.1M。

猜测挂靠：模型身份、准入和目录价在 G。这是新模型和专用渠道标价，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-22：新建，status=open。
