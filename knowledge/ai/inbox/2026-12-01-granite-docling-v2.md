---
title: IBM 发布 Granite Docling V2 两款文档模型
captured: 2026-12-01
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: Hugging Face 博客
    url: https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models
    tier: 一手
---

## 是什么

Hugging Face 博客在 2026-11-30 写，IBM 的 Docling 团队发布 Granite Docling V2。这是两款开放的小模型，一次读取整页，输出带阅读顺序的结构化文档，而不是把页面压成纯文本。输出格式是 DocLang，由 IBM、NVIDIA、Red Hat、ABBYY 和 HumanSignal 在 LF AI & Data 下发起的工作组维护。同一份输出可以用 Docling 转成 Markdown、HTML 或 JSON。也可以只要求表格、公式或正文。

Granite Docling V2 2B 被写成十项文档转换基准里最准的一款，版面也最好。Granite Docling V2 500M 紧随其后，在单张 GPU 上是每秒 18.49 页。GPU 型号没写，**待核实**。十分项基准的具体分数也没写在正文里。两款都用 Apache 2.0，可以用 Hugging Face Transformers、vLLM、Apple 芯片上的 MLX-VLM，以及 Docling 来跑。

另外有 Granite Docling V2 2B Flash 和 500M Flash，准确率相同、速度更快，放在 Docling for IBM watsonx 和 Docling for IBM watsonx Software 里。这两款的单价没写，**待核实**。

猜测挂靠：新的文档模型及规格在 G。这是友商放出的可部署模型，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-01：新建，status=open。
