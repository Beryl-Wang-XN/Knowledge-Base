---
title: Google DeepMind 发布世界模型 Genie 4 研究预览
captured: 2026-10-28
from: intel
module: G
business: true
status: merged
review_after:
entry: registry/models/genie-4.md
sources:
  - name: Google DeepMind Genie 4
    url: https://deepmind.google/blog/genie-4-a-new-generation-of-world-simulation/
    tier: 一手
  - name: Google 博客 Introducing Genie 4
    url: https://blog.google/innovation-and-ai/models-and-research/google-deepmind/introducing-genie-4/
    tier: 一手
---

## 是什么

2026-10-27，Google DeepMind 发布世界模型 Genie 4，定位是实时、可交互的世界模拟。官方称它原生多模态，画面和音频一起生成，音频包括音乐、环境声和可交互对白。用户可以用自然语言在模拟进行中改场景，例如改天气、移动相机或加入人物；Gemini Omni 负责把模拟锚在真实外观和行为上，其他 Gemini 模型负责连贯性。

现在只向受信任测试者做研究预览。官方说接下来会给 Google AI Ultra 订阅用户的 Project Genie，以及 Gemini API 和 Google AI Studio 的早期合作方。生成的视频和音频带 SynthID 水印。

官方写明的限制：短会话可以保持连贯，但时间拉长、多次复杂改写或在场景里游走时，视觉细节和物体恒常性仍会漂移；复杂物理、实时音频准确度、可读文字、空间精度和长期一致性都还在研究。价格、上下文和 API 规格这次没有，标 **待核实**。

猜测挂靠：G（模型档案）。若回顾后确认重点是「世界模型如何给机器人或智能体提供训练环境」，再决定要不要另挂 A。对标友商的新模型，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写入模型档案。

## 处置记录

- 2026-10-28：新建，status=open。
