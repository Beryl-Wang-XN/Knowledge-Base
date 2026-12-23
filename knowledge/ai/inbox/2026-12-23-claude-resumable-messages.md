---
title: Claude Platform 推出 Resumable Messages beta，长回复可以凭 token 续写
captured: 2026-12-23
from: intel
module: D
business: false
status: open
review_after:
entry:
sources:
  - name: Claude Platform 发布说明
    url: https://platform.claude.com/docs/en/release-notes/overview
    tier: 一手
  - name: Resumable Messages
    url: https://platform.claude.com/docs/en/build-with-claude/resumption
    tier: 一手
  - name: Resumable Messages requests and limits
    url: https://platform.claude.com/docs/en/build-with-claude/resumption-requests
    tier: 一手
---

## 是什么

Claude Platform 发布说明的 December 22, 2026 有一节：Resumable Messages 进入 beta，beta header 是 `resumption-2026-10-08`。回复停在 `max_tokens`、服务器超时或 `pause_turn` 时，可以返回 resumption token。客户端把完整块和 token 送回去，Claude 从停下的地方继续。文档写这是 beta。

请求要带上述 header，并设 `"resumption": {"type": "enabled"}`。文档建议对流式请求使用。SDK 可以自动续写，文档举例 `max_resumes=3`，并写每一次被服务的请求都计费，包括重试。普通 resumption token 在返回后 24 小时过期；`available_on_other_model` token 5 分钟过期。只有拿到 token 的组织和工作区能用。服务器超时默认 60 分钟，可以把 `server_timeout_minutes` 设成 15 到 60。打开该能力后，碰到服务器超时会以 HTTP 200 和 `stop_reason: "server_timeout"` 结束。

Claude API 上，Claude Opus 4.8 以及 Claude 5 和之后的模型支持 Resumable Messages。文档列出的最新模型包括 Claude Fable 5.2、Mythos 5.2、Opus 5.6、Sonnet 5.6 和 Haiku 5.5。更早的模型可以接受请求，但只能在服务器工具调用或结果之后暂停。Amazon Bedrock 的 `bedrock-runtime` 要用 InvokeModel，不能用 Converse；batch 任务拿不到 token。Claude Models on Google Cloud（Anthropic managed）上，请求可能在 30 分钟结束且没有 token，文档建议把 `server_timeout_minutes` 设在 15 到 29。Google managed 一侧要求每次请求都流式，并把 `resumption` 放在 `messages` 之后。没有新的 token 单价。

猜测挂靠：一次请求如何暂停和续上，靠近调度与服务，先挂 D。没有目录价变化，`business: false`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-23：新建，status=open。
