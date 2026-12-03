---
title: Mistral 在 API 上提供可选的生成内容标记
captured: 2026-12-03
from: intel
module: F
business: true
status: open
review_after:
entry:
sources:
  - name: Mistral 新闻室内容真实性
    url: https://mistral.ai/news/content-authenticity/
    tier: 一手
---

## 是什么

Mistral 新闻室有一篇日期是 2026-12-02 的公告：生成内容的标记和检测进入产品和推理层。两层互相独立，一层是嵌在输出里的不可察觉水印，一层是文件上的 C2PA 元数据，带数字签名和时间戳。能同时做就同时做；某一层做不到时，另一层仍可能留下。有些输出出于法律或技术原因完全不标记。检测走他们的 API，也走公开页 `mistral.ai/verify`。

API 和 Studio 默认关闭。企业用户可以在 Studio 里为组织打开。API 用请求参数逐次打开，参数名这次没打开技术文档，待核实。Vibe 默认一直打开，覆盖里面托管的 Mistral 和第三方模型，OCR 和语音转写除外。SaaS 客户当天就能用标记和检测。Private Cloud 还在铺开，要联系客户团队。自托管客户要用自己的水印密钥和证书，公告没有写具体步骤。公告没有写单独标价。同日的 Keyrings / TextOrca 研究帖没有抄检测率，不并进来。

猜测挂靠：厂商在推理输出上加标记，在 F。这是友商推理服务的行为变化，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-03：新建，status=open。
