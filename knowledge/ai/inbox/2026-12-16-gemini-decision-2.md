---
title: Gemini Decision 2 上线，付费输入价与 Decision 1 同为每百万 token $0.10
captured: 2026-12-16
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: Gemini API changelog
    url: https://ai.google.dev/gemini-api/docs/changelog
    tier: 一手
  - name: Gemini Decision 2 模型页
    url: https://ai.google.dev/gemini-api/docs/models/gemini-decision-2
    tier: 一手
  - name: Gemini API 定价
    url: https://ai.google.dev/gemini-api/docs/pricing
    tier: 一手
  - name: Google 博客
    url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/
    tier: 一手
  - name: Gemini platform release notes
    url: https://docs.cloud.google.com/gemini-enterprise-agent-platform/release-notes
    tier: 一手
  - name: Artificial Analysis changelog
    url: https://artificialanalysis.ai/changelog
    tier: 一手
---

## 是什么

Gemini API changelog 的日期是 December 15, 2026。`gemini-decision-2` 和已有的 Gemini Decision 1 一起放在 Decisions API（`v1beta`）上。它评估文本、图像、视频、音频和 PDF，输出 token 为 0。yes/no 类型名仍是 `noul`，概率跨度写成 [0, 1]。`score` 的 confidence 写成反映预测聚在分数周围的程度。

模型页和定价页对得上。免费档输入写 Free of charge，付费档输入 $0.10 / 百万 token，覆盖文本、图像、视频、音频和 PDF。输出两档都写不适用，因为是 0 个输出 token。上下文缓存写 Not available。Batch API 写不支持。一次请求的共享输入只计一次，每道题再加自己的 instructions、criteria 和格式 token。模型页的输入上限是 262,144，一次最多 1,000 道题。`choice` 和 `score` 是 2 到 255 个选项或有序等级。免费档「用于改进产品」是 Yes，付费档是 No。速率限制页没打开。

博客也是 Dec 15, 2026，价格写成同样的 $0.10 / 百万输入 token、$0 输出 token。博客把上下文写成最多 256K，和模型页的 262,144 没有对齐。博客写端到端 API 延迟 120–170 毫秒，并写 Artificial Analysis Decision Index 是 79、比 Decision 1 高 13 分。这次打开的 Artificial Analysis changelog 在 15 Dec 2026 没有 Gemini Decision 2 这一行，79 分留在博客，不当成榜单页自己的新条目。11 月 11 日的 Decision 1 不并进去。

同一天的 Gemini platform release notes 把 Decisions API 和 `gemini-decision-2` 写成 Preview。端点是 `global`、`us`（`aiplatform.us.rep.googleapis.com`）和 `eu`（`aiplatform.eu.rep.googleapis.com`），`v1` 和 `v1beta1`。计费方式写成 Standard PayGo 和 Priority PayGo。Google Gen AI SDK 写 3.2.0 及更新，方法是 `decisions.create`。一次 1 到 1,000 道题，选项或等级 2 到 255，生成的输出 token 为 0。Cloud 上的具体单价没打开。同日的 Harbor 沙箱评测不并进这一条。

猜测挂靠：模型 ID 和目录价在 G。这是友商新模型和标价，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-16：新建，status=open。
