---
title: Gemini Helium 一般可用，付费输入 $1.50、输出 $7.50，与 Hydrogen 相同
captured: 2026-12-19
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
  - name: Gemini Helium 模型页
    url: https://ai.google.dev/gemini-api/docs/models/gemini-helium
    tier: 一手
  - name: Gemini API 定价页
    url: https://ai.google.dev/gemini-api/docs/pricing
    tier: 一手
  - name: Google 博客
    url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/
    tier: 一手
  - name: Artificial Analysis 文章
    url: https://artificialanalysis.ai/articles/gemini-helium
    tier: 一手
  - name: Artificial Analysis changelog
    url: https://artificialanalysis.ai/changelog
    tier: 一手
---

## 是什么

Gemini API changelog 的 December 18, 2026 节写，`gemini-helium` 在 Google AI Studio 和 Gemini API 的免费档、付费档一般可用，Interactions API 和 `generateContent` 都能用，接在 `gemini-4-hydrogen` 后面。统一上下文 1M token，单次请求默认 64K。五个思考档是 `minimal`、`low`、`medium`、`high`、`xhigh`，默认 `high`，`minimal` 写成接近关掉思考。视频默认 `"auto"`。PDF 默认只抽 `page_image`；`content_layers` 设成 `["page_image", "page_text"]` 才连同抽出的文字，只传 `["page_text"]` 则不给渲染后的页图，显式要 `page_text` 时抽出的文字 token 会计费。

同一节的第二条是自动视频处理：`generateContent` 上 `media_processing="AUTO"`，短片走静态处理，长视频走 agentic 处理，客户端不必先判断时长。支持的 Google GenAI SDK 在 `gemini-helium` 上默认 `"auto"`，更早的、支持 agentic 视频的模型要显式打开。

模型页的模型代码是 `gemini-helium`，稳定版也是这个 ID，最近更新写成 December 2026。输入是文本、图像、视频、音频和文档，输出是文本。上下文 1,048,576。最大输出默认 65,536，上限可以到 1,048,576，和统一的 1M 窗口共用。changelog 的「64K」和这里的 65,536 是同一档的两种写法。不支持音频生成、图像生成、Live API 和显式缓存。支持代码执行、计算机使用、上下文缓存、文件搜索、函数调用、Google 地图与搜索接地、结构化输出、思考、工具检索和 URL 上下文。Batch、Flex、Priority 都写成支持。

定价页和模型页的 Standard 表一致，单位是每百万 token。免费档输入、输出（含思考）和上下文缓存都是 Free of charge。付费档输入 $1.50，输出 $7.50，缓存 $0.075，只写隐式缓存。同一页 `gemini-4-hydrogen` 的 Standard 三档也是 $1.50 / $7.50 / $0.075。免费档写会用于改进产品，付费档写不会。搜索接地在免费档是 Not available；付费档是所有 Gemini 3 及更新模型共用的 5,000 次免费搜索请求，之后每 1,000 次 $14，每日上限 1,500 次。地图接地是每月 5,000 次免费，之后每 1,000 次搜索查询 $14。打开的表只有 Standard。Batch、Flex、Priority 的单价没在这张表里，待核实。Vertex 和 Cloud 的单价没打开。速率限制页没打开。

博客也是 Dec 18, 2026。标价写成每百万 token 输入 $1.50、输出 $7.50，上下文 1M，和定价页的付费输入、输出一致。博客没有写缓存价。它写默认思考档对齐 Hydrogen 的最高智能分，同时少用四成以上的输出 token；内部实时代码测试里，medium 的估计成本低 20% 到 30%，xhigh 的编码轮次最多快一倍。博客把 Zapier 更新后的 AutomationBench v1.5 写成 52.0%。同日 Artificial Analysis 的 Intelligence Index v5.1 文章把 AutomationBench-AA 1.5 的领先写成 Gemini 4 Neon（xhigh）89.3%、Hydrogen（xhigh）85.4%、GPT-6.3 Astra（max）82.4%，没有给出 Helium 的这一项。52.0% 不并进那张表。

Artificial Analysis 文章也是 December 18, 2026。Helium（xhigh）在 Intelligence Index v5.1 上是 55，Hydrogen（xhigh）50，GPT-6.2 Sol（max）54，Claude Opus 5.5（max）55。任务费用写成 Helium 约 $3.80、Opus 约 $11.99，大约是 Opus 的 32%。默认 high 是 50，和 Hydrogen（xhigh）的 50 相同，任务费用 $2.28 对 $3.61。changelog 另写 medium 40、low 25、minimal 21。文章写 xhigh 的输出 token 大约 166K 对 Hydrogen 的 169K，和博客「默认档少四成以上输出 token」不是同一组对照。AA-Briefcase 上 Helium（xhigh）1753 Elo，Hydrogen（xhigh）1563，GPT-6.3 Astra（max）1751。Presentation Elo 1884，Astra（max）1802。博客把同一 1,753 Elo 写成总排名第四，并写 presentation 比 Hydrogen 高 262、analytical 高 239，对照对象和这篇文章的 Presentation Elo 差距不是同一句。Terminal-Bench 4.1 是 62% 对 Hydrogen 的 55%，Terminal-Bench-Science 是 59% 对 50%，文章写 Opus 5.5（max）两项都是 59%。AA-Omniscience 上 Hydrogen 的幻觉率 8%，Helium（xhigh）18%，准确率 56% 对 50%；low 的幻觉率 30%，minimal 59%。文章写上下文 1M，输入是文本、图像、视频和语音，输出是文本。模型页还列出文档输入，文章这句没有。文章写缓存输入打九五折，单价 $0.075，和定价页一致。

同日 Intelligence Index v5.1 的发布文把领先写成 Claude Fable 5.2（max）62、GPT-6.3 Astra（max）61、Gemini 4 Neon（xhigh）59、Claude Opus 5.5（max）55，名单里没有 Helium。55 分留在 Helium 这篇文章，不并进那份发布快照。

博客还有一批自测，不并进 AA：SWE-sweep 在 mini-SWE harness 上 xhigh 是 9.1% 对 Hydrogen 的 5.3%，Antigravity CLI 加并行子智能体是 18.9% 对 13.5%；Arena Code Arena WebDev 是 1,755 对 1,699；HLE-Diamond xhigh 是 64.7% 对 58.8%。这些数字只在博客。

猜测挂靠：模型身份、规格和目录价在 G。这是新模型和与 Hydrogen 相同的标准 token 价，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-19：新建，status=open。
