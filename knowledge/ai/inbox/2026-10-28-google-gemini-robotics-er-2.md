---
title: Gemini Robotics ER 2 在 Google Cloud 进入预览
captured: 2026-10-28
from: intel
module: G
business: true
status: merged
review_after:
entry: registry/models/gemini-robotics-er-2.md
sources:
  - name: Google Cloud 文档 Gemini Robotics ER 2
    url: https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/gemini/robotics-er-2
    tier: 一手
  - name: Google Cloud 博客 Gemini Robotics ER 2
    url: https://cloud.google.com/blog/products/ai-machine-learning/gemini-robotics-embodied-reasoning-2-is-now-available-on-google-cloud
    tier: 一手
---

## 是什么

Google Cloud 文档把 `gemini-robotics-er-2-preview` 的发布日期标为 2026-10-27，阶段是 Preview。它是面向机器人环境推理的视觉语言模型，文档写明基于 Gemini 3.5 Flash。输入可以是文本、图像、视频和音频，输出是文本。token 上限：输入 131,072，输出 65,536。支持标准按量付费（Standard PayGo），区域为 `global`。默认配额是每个项目每分钟 250 次请求，并注明会随项目配额档落在 200 到 300 RPM。

Google Cloud 博客同日称，该模型在 Gemini 平台公开预览，可从 Model Garden 开始用。价格这次没打开定价页，标 **待核实**。

猜测挂靠：G（模型档案）。供应商新上的预览模型，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写入模型档案。

## 处置记录

- 2026-10-28：新建，status=open。
