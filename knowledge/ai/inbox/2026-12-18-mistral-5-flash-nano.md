---
title: Mistral 5 Flash 与 Nano 公开预览，Flash 输入 $0.21、输出 $0.60
captured: 2026-12-18
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: Mistral 新闻室
    url: https://mistral.ai/news/mistral-5/
    tier: 一手
  - name: Mistral 5 Flash 模型文档
    url: https://docs.mistral.ai/models/mistral-5-flash
    tier: 一手
  - name: Mistral 5 Nano 模型文档
    url: https://docs.mistral.ai/models/mistral-5-nano
    tier: 一手
  - name: Mistral 5 Flash 文档摘录
    url: https://docs.mistral.ai/llms/models/mistral-5-flash/llms.txt
    tier: 一手
  - name: Mistral 5 Nano 文档摘录
    url: https://docs.mistral.ai/llms/models/mistral-5-nano/llms.txt
    tier: 一手
  - name: NemoChonk Flash 许可证
    url: https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/blob/main/LICENSE.md
    tier: 一手
  - name: Hugging Face Flash 模型接口
    url: https://huggingface.co/api/models/mistralai/NemoChonk-Flash-422B-A24B-Preview
    tier: 一手
  - name: Hugging Face Nano 模型接口
    url: https://huggingface.co/api/models/mistralai/NemoChonk-Nano-95B-A7B-Preview
    tier: 一手
  - name: Artificial Analysis 文章
    url: https://artificialanalysis.ai/articles/mistral-5-flash-and-nano
    tier: 一手
---

## 是什么

Mistral 新闻室的日期是 December 17, 2026，预览两款开源权重 MoE：Mistral 5 Flash 和 Mistral 5 Nano，和 NVIDIA、Nemotron Coalition 一起预训练，后训练由 Mistral 做。新闻稿把许可证写成 Mistral Ecosystem Open-Weight 5；模型文档写成 Mistral Ecosystem Open-Weight；权重卡上的许可证文件标题是 Mistral 5 Ecosystem Open-Weight License。三个名字没有对齐。

模型文档的发布日都是 2026-12-17，状态是 Public Preview，版本 `v5.0`。Flash 的 API ID 是 `mistral-5-flash` 和 `mistral-5-0-flash`，仓库是 `mistralai/NemoChonk-Flash-422B-A24B-Preview`。Nano 是 `mistral-5-nano` 和 `mistral-5-0-nano`，仓库是 `mistralai/NemoChonk-Nano-95B-A7B-Preview`。两边上下文都是 1M，最大输入 1M，最大输出 256K。输入是文本和图像，输出是文本和推理。文档列出 Chat Completions、Function Calling、Structured Outputs、Agents、Connectors、Prefix 和 Batching。定价表只有输入、缓存输入和输出，没有单独的批量价。

文档摘录里的美元价，单位是每百万 token。Flash：输入 $0.21、缓存输入 $0.025、输出 $0.6，对应 0.1785€、0.0213€、0.51€。Nano：输入 $0.105、缓存输入 $0.0125、输出 $0.3，对应 0.0892€、0.0106€、0.255€。新闻稿的美元价与此相同，输出写成 $0.60 和 $0.30。新闻稿写预览从当天起可以在 Hugging Face 下载，也可以在 OpenRouter 或 Mistral 平台使用，并写 Mistral Vibe 的付费用户都能用。OpenRouter 上的转售价这次没打开，待核实。

参数：文档表写 Flash 合计 422.1B、激活 24.1B，Nano 合计 95.2B、激活 6.7B，两边视觉编码器都是 1.6B，BF16 到 FP4 的显存写成 N/A。新闻稿写 Flash 422B（24B 激活）、Nano 95B（7B 激活）。Artificial Analysis 文章用的也是 422B / 24B 和 95B / 7B。仓库名里的 A7B 和文档的 6.7B 激活没有对齐。safetensors 的参数合计这次没有打开索引核对，待核实。Hugging Face 接口：Flash 的 `createdAt` 是 2026-12-16T13:27:53Z，`lastModified` 是 2026-12-17T22:03:11Z；Nano 的 `createdAt` 是 2026-12-16T13:29:19Z，`lastModified` 是 2026-12-17T22:03:08Z。不把权重创建日改写成 12 月 17 日。

许可证正文是改过的 MIT。自己或关联方经营 Model as a Service，或者任一连续 12 个月合计收入超过 10 亿美元（或其他货币的等值），使用模型或其衍生作品前要另签 Mistral 的商业许可。Model as a Service 写成把模型或衍生作品的推理或后训练开放给第三方，并让对方对输入、参数或训练数据有实质控制；嵌在具体功能里的终端产品，以及只转发到别人托管的模型，不算。内部临时测试、评估和跑分，以及通过 Mistral 官方产品使用，不适用这一条。打开许可证时，联系表单的链接是空的。

Artificial Analysis 文章也是 December 17, 2026。Flash（max）Intelligence Index 40，Nano（max）36。新闻稿把 Flash 写成 40.4，和这篇文章的 40 没有对齐。文章写努力档是 low、high、max，默认 high；模型文档这次没有看到努力档。文章还写 Flash（max）Cyber Index 65，Nano（max）和 Kimi K3.1 Pro 都是 64。Coding Agent Index 上，Mistral Vibe 里的 Flash（max）是 43，Nano（max）是 31。这些分数留在文章，不并进新闻稿的自测。

猜测挂靠：两款模型的身份、规格和目录价在 G。这是新模型和标价，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-18：新建，status=open。
