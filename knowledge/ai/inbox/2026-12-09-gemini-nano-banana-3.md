---
title: Gemini API 一般可用 Nano Banana 3，图像输出按每百万 token 30 美元计
captured: 2026-12-09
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
  - name: Gemini API 定价
    url: https://ai.google.dev/gemini-api/docs/pricing
    tier: 一手
  - name: Google 博客 Nano Banana 3
    url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/
    tier: 一手
  - name: Google Cloud 博客
    url: https://cloud.google.com/blog/products/ai-machine-learning/announcing-nano-banana-3
    tier: 一手
  - name: Gemini 平台模型指南
    url: https://docs.cloud.google.com/gemini/platform/models/guides/gemini-nano-banana-3
    tier: 一手
---

## 是什么

Gemini API changelog、Google 博客和 Google Cloud 博客都是 December 8, 2026。模型 ID `gemini-nano-banana-3`。changelog 写一般可用，只在付费档，没有免费档。接口是 Interactions API 和 `generateContent`。`gemini-nano-banana-2.1` 继续可用，没有公布停用日。

changelog 列出的新能力：原生透明 RGBA PNG；一次拆成 3 到 6 层全画布光栅 PNG；单物体或多物体抠到透明 PNG，可带视觉标记；像素对齐的实例分割、米制深度和三维表面法线；把已有图直接放大到 `2K`、`4K` 或 `8K`；可编辑的 `image/svg+xml`，并附一张压平的 PNG 预览。changelog 里的分组标签名这次没有保留下来。用二值 PNG 蒙版可以把编辑限制在白色区域。输出 `1K`（默认）、`2K`、`4K` 或 `8K`。思考档 `minimal`、默认 `medium`、`high`。可用 Google Web 和 Image Search grounding。博客写每张生成或编辑过的图带 SynthID 水印和 C2PA。消费端铺开范围写在博客里，部分产品限 18 岁以上。

Gemini API 定价页这一节标成 Standard。免费档不可用。付费档每百万 token：输入（文本、图像、视频）$1.50；文本和思考输出 $7.50；图像输出 $30.00。脚注把图像输出折成张：1K（1024×1024）1,120 token，$0.0336；2K（2048×2048）1,680 token，$0.0504；4K（4096×4096）3,780 token，$0.113；8K（8192×8192）11,340 token，$0.3402。Batch 的图像输出是每百万 token $15：对应 $0.0168、$0.0252、$0.0567、$0.1701。分层 SVG（`svg_layering` / `SVG_LAYERING`）不单开一档，文本走 Standard $7.50 / Batch $3.75，图像走 Standard $30 / Batch $15。Grounding 与 Gemini 3 及更新模型共用每月 5,000 次免费搜索，之后每 1,000 次 $14，每日上限 1,500 次。检索回来的上下文不计输入 token。付费档不用于改进产品。Flex、Priority 的具体单价不在这一节。速率限制页没打开。

Google Cloud 博客写企业 API 上 1K 每张 $0.034，与 Nano Banana 2.1 相同，并写可以选 Standard、Priority、预留吞吐，以及有折扣的 Batch、Off-peak 和上下文缓存。$0.034 和 Gemini API 定价页的 $0.0336 没有对齐。Off-peak、Priority 和缓存的具体数字没在打开的 Gemini API 这一节里。

Cloud 模型指南写 Last updated 2026-12-08 UTC。只接受 `locations/global`，区域端点返回 HTTP 404。输入最多 131,072 token，输出最多 65,536，参考图最多 14 张。思考档 `MINIMAL`、`MEDIUM`、`HIGH`，默认 `MEDIUM`，和 changelog 一致。8K 大约 67 MP。Gemini API changelog 没有写上下文长度，不把 Cloud 指南的 131,072 改写成 Gemini API 的上下文。

猜测挂靠：模型身份和目录价在 G。这是供应商上架和标价，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-09：新建，status=open。
