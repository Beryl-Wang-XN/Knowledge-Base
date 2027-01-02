---
title: River-1 Base 在 1 月 1 日上架 OpenRouter，刊例 $0.50 / $2.50，仍是基座补全而不是对话模型
captured: 2027-01-02
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: OpenRouter River-1 Base
    url: https://openrouter.ai/river/river-1-base
    tier: 一手
  - name: OpenRouter Models API
    url: https://openrouter.ai/api/v1/models
    tier: 一手
  - name: OpenRouter River-1 Base endpoints
    url: https://openrouter.ai/api/v1/models/river/river-1-base/endpoints
    tier: 一手
  - name: River AI 博客 Introducing River-1-Base
    url: https://river.ai/river-1-base
    tier: 一手
  - name: Artificial Analysis River-1-Base 模型页
    url: https://artificialanalysis.ai/models/river-1-base
    tier: 一手
---

## 是什么

OpenRouter 模型页把 River-1 Base 的 Released 写成 Jan 1, 2027。调用名是 `river/river-1-base`。页上写这是预训练基座，不是对话或指令模型：它续写原始文本或代码，按通常的 chat 格式提问或跟系统提示，都不会稳定照做。调用示例走 OpenAI 兼容的 `/api/v1/completions`，提示写成待补全文档的开头，并设置 `max_tokens` 或 `stop`，因为模型很少自己停。页上写不接受 `tools`，也不支持用 `response_format` 强制 JSON。

刊例是每百万 token 输入 $0.50、输出 $2.50、缓存读 $0.05。上下文写成 1.0M。FAQ 写上下文 1,048,576，最多 131,072 个 completion token。供应商只有 River，页上写 OpenRouter 转发请求、不做路由。Models API 的 `created` 换成 UTC 是 2027-01-01T13:53:18Z。按 newest 排序时，这是当前列表里最新的一条；上一条仍是 2026-12-25T13:57:46Z 的 Kimi K3.2 Flash。Endpoints 接口的 `created` 是 1798811598，`max_completion_tokens` 是 131072，价格字段与模型页一致。Endpoints 里 `supports_tool_choice` 的 none / auto / required / function 都写成 true，和模型页「不接受 tools」不一致，以模型页和 FAQ 为准，这一处差异待核实。

模型页仍写 2.66T 总参数、每个 token 激活 52.8B、原生 1M 上下文、训练 15.42T token，权重按 River Open Model License 开放。这些规格与 1 月 1 日已记的 River 博客和 Hugging Face 仓库一致。River 博客这次仍没有可引用的官方推理单价表，River API 自有推理价待核实。

这次再打开 Artificial Analysis 的 `river-1-base` 模型页，仍返回 404。1 月 1 日的 inbox 已记开源权重，并写当时 OpenRouter 还没有这款。这一条只记 1 月 1 日的 OpenRouter 上架和转售价。

猜测挂靠：已记开源基座的新调用入口和目录价，在 G。有转售刊例，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2027-01-02：新建，status=open。
