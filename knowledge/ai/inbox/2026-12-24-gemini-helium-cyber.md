---
title: Google Cloud 上架 Gemini Helium for cyber，模型 ID 为 gemini-helium-cyber-permissive，Standard 价与 Helium 相同
captured: 2026-12-24
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: Gemini platform release notes
    url: https://docs.cloud.google.com/gemini-enterprise-agent-platform/docs/release-notes
    tier: 一手
  - name: Gemini Helium 模型页
    url: https://docs.cloud.google.com/gemini/platform/models/gemini/helium
    tier: 一手
  - name: Gemini Helium 开发者指南
    url: https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium
    tier: 一手
  - name: 模型版本与生命周期
    url: https://docs.cloud.google.com/gemini/platform/models/model-versions
    tier: 一手
  - name: Gemini platform 定价页
    url: https://cloud.google.com/vertex-ai/generative-ai/pricing
    tier: 一手
  - name: Gemini API changelog
    url: https://ai.google.dev/gemini-api/docs/changelog
    tier: 一手
  - name: Gemini API 定价页
    url: https://ai.google.dev/gemini-api/docs/pricing
    tier: 一手
---

## 是什么

Gemini platform release notes 在 December 23, 2026 有一节：Gemini Helium for cyber（`gemini-helium-cyber-permissive`）一般可用，属于短期供应，走 Fairwind Program 允许名单。只通过 Gemini platform API 的 `global` 和 `us` 端点提供，机器学习处理的数据驻留在 `us`。不支持静态数据驻留、CodeMender、显式上下文缓存、监督微调和 Gemini Live API。模型页、开发者指南、版本页和 Helium 模型页的 Last updated 都是 2026-12-23 UTC。版本页把 `gemini-helium-cyber-permissive` 的 Release date 写成 December 23, 2026，没有宣布退役日。

模型页写这是面向高流量防御性网络安全工作的 Helium 版本，用途包括持续扫漏洞、判断 CVE 是否可达、起草补丁、在授权测试里核实网页安全发现，以及并行安全子代理。它是 Google Frontier Cyber Model，受服务特定条款第 31 节约束。申请入口是客户团队或 Fairwind Program。获批 Fairwind 档后，同时拿到 Helium for cyber、Gemini Neon for cyber、Gemini Carbon for cyber 和 Gemini Argon Cyber Permissive。Gemini 3.8 Flash Cyber 不在 Fairwind 档里，已有 3.8 Flash Cyber 权限不会自动带过来。不通过 CodeMender、经销商、Google AI Studio 或 Gemini Developer API 提供。

对照表：Helium 的访问是部分区域的已验证企业客户，Helium for cyber 只走允许名单。思考档两边都是 `MINIMAL`、`LOW`、`MEDIUM`、`HIGH`（默认）、`XHIGH`，传 `thinking_budget` 返回 HTTP 400。两边都支持 computer use。Helium 支持 CodeMender，cyber 不支持。Helium 的 Batch 可走 API、SDK 和控制台，cyber 只走 API 和 SDK。位置两边都是 `global`、`us`，机器学习处理驻留 `us`，不支持 `eu` 和静态数据驻留。知识截止都是 March 2026。开发者指南写上下文窗口 1,048,576，单次默认最大输出 65,536，long decode 可到 1,048,576。

模型页自己的公开基准：SEC-bench Pro 的 Pass@1 是 77.2%，Collinear CWE-bench v2 的 Pass@1 是 70.5%，WebExploitBench v1.2 的平均漏洞召回是 48.9%。这些是厂商页数字，不并进 Artificial Analysis。Artificial Analysis 没有这款模型页。Gemini API changelog 最新仍是 December 18 的 Helium，没有 cyber 这一节。Gemini API 模型列表和定价页这次没有 `gemini-helium-cyber-permissive`。OpenRouter 按 newest 没有这款。

Gemini platform 定价页把这一行列成 Gemini Helium Cyber Permissive，单位每百万 token。Standard 表：Global 输入 $1.50、缓存读 $0.075、输出 $7.50；Non-global 输入 $1.65、缓存读 $0.0825、输出 $8.25。Priority 表：Global 输入 $2.70、缓存读 $0.135、输出 $13.50；Non-global 输入 $2.97、缓存读 $0.1485、输出 $14.85。Batch / Deferred 表：Global 输入 $0.75、缓存读 $0.0375、输出 $3.75；Non-global 输入 $0.825、缓存读 $0.04125、输出 $4.125。同一页 Helium 三档数字与此相同。缓存写入价脚注写 2027 年 1 月 12 日起生效，Standard Global 是 $1.875。促销的 50% 积分返还不适用于 Helium Cyber Permissive。12 月 19 日 inbox 已记过 Gemini API 上 Helium 的 Standard 价，Cloud 侧 Helium 单价当时没打开，这一条只补 cyber 变体和 Cloud 定价页上的这一行。

猜测挂靠：模型身份、可用范围和目录价在 G。这是新的供应商模型和标价，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-24：新建，status=open。
