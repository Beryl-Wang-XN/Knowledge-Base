---
title: Gemini Interactions API 预览支持会话中途改系统指令且不使缓存失效
captured: 2026-12-04
from: intel
module: B-inference
business: true
status: open
review_after:
entry:
sources:
  - name: Gemini API changelog
    url: https://ai.google.dev/gemini-api/docs/changelog
    tier: 一手
  - name: Google 博客会话中途指令
    url: https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/
    tier: 一手
---

## 是什么

Gemini API changelog 有一节日期是 December 3, 2026。Interactions API 公开预览支持 `system_input` 步骤，版本是 `v1beta`。可以在会话中途发送新的系统指令，或用 `added_tools` 和 `removed_tools` 更新函数工具，而不使 prompt cache 失效。changelog 写这适用于 `gemini-4-carbon`、`gemini-4-neon` 和 `gemini-4-hydrogen`。指南链接这次没有另开。

Google 博客同日写，预览走 Gemini API 的 Interactions API。`system_input` 与顶层系统指令同一权限，并优先于用户消息；更早的轮次仍留在缓存里。每轮只能有一个 `system_input`，要紧挨在 `user_input` 前面。它会作为自己的一步留在历史里，并在本次会话剩余时间里和顶层 `system_instruction` 一起生效。冲突时模型偏向更新的那条。博客建议顶层 `system_instruction` 和顶层工具列表在各轮保持不变，工具增减只走 `added_tools` 和 `removed_tools`。目前只支持函数工具，不支持 MCP server 工具。同一步里先处理 `removed_tools`，再处理 `added_tools`。

博客写这项不另收费。`system_input` 里的 token 按所调用模型的标准输入价计，更早的轮次在规则或工具变化后仍可按缓存 token 价计。具体单价这次没有打开定价页，待核实。博客写公开预览覆盖 Interactions API（`v1beta`）里的全部 Gemini 4 模型，和 changelog 点名的三个 ID 没有对齐，不把 Argon 或其他 Gemini 4 ID 补进支持名单。Gemini Enterprise Agent Platform 写即将支持。

11 月 5 日那节里的 Gemini Omni 1.1 自动路由仍写着 2026-12-03 起生效，措辞还是将来时。11 月 6 日那条已经记下，不另开。

猜测挂靠：不使 prompt cache 失效是推理缓存行为，在 B-inference。这是友商接口和缓存计费方式，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-04：新建，status=open。
