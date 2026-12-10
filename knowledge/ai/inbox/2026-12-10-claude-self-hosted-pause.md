---
title: 自托管 Claude Managed Agents 可以暂停一个智能体
captured: 2026-12-10
from: intel
module: D-serving
business: true
status: open
review_after:
entry:
sources:
  - name: Claude Platform 发布说明
    url: https://platform.claude.com/docs/en/release-notes/overview
    tier: 一手
  - name: 在自托管服务器上暂停智能体
    url: https://platform.claude.com/docs/en/managed-agents/self-hosted/pause-an-agent
    tier: 一手
---

## 是什么

Claude Platform 发布说明的 December 9, 2026 另一句。自托管 Claude Managed Agents 可以暂停一个智能体。一次请求打断它正在跑的会话，并在取消暂停之前拒绝新工作。暂停期间仍可能有一部分工作继续。同日的自托管 workload authorization grants 不并进这一条。

操作文档写 `POST /v1/agents/{agent_id}/pause`，header 里有 `anthropic-version: 2026-10-21` 和 `anthropic-beta: managed-agents-2026-04-01`。SDK 和 `ant` CLI 没有暂停方法，示例是 HTTP。暂停会结束该智能体会话的沙箱，包括空闲的，也包括协调者会话里这个智能体正在跑命令的沙箱。取消暂停不会把进程、日志和 `/workspace` 卷以外的文件带回来。暂停过程中，新会话、新消息和新的工具确认返回 `400`，`error.details.error_code` 是 `agent_paused`。服务器仍然接受工具结果，除非这次请求同时还带了 interrupt。文档写 `paused` 只覆盖服务器已经记下的、这个智能体自己的会话；沙箱在会话已终止、worker 失联或有人强制停下工作项时，仍可能比 `paused` 活得更久。没有单价。

猜测挂靠：自托管智能体的启停在 D。这是友商产品变化，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-10：新建，status=open。
