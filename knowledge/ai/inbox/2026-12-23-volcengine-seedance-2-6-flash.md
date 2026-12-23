---
title: 方舟正式上架 Seedance 2.6 Flash，刊例价限时 8 折
captured: 2026-12-23
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: 火山方舟模型发布公告
    url: https://ark.volcengine.com/region:cn-beijing/docs/model-release-announcement
    tier: 一手
  - name: 火山方舟模型价格
    url: https://ark.volcengine.com/region:cn-beijing/docs/model-pricing
    tier: 一手
  - name: Doubao-Seedance-2.6 与 2.5 系列教程
    url: https://ark.volcengine.com/region:cn-beijing/docs/seedance-2-5-and-2-6
    tier: 一手
  - name: 创建视频生成任务
    url: https://ark.volcengine.com/region:cn-beijing/docs/create-video-generation-task-api
    tier: 一手
  - name: OpenRouter Seedance 2.6 Flash
    url: https://openrouter.ai/bytedance/seedance-2.6-flash
    tier: 一手
---

## 是什么

火山方舟模型发布公告的更新时间是 2026-12-22。202612 节新增一行：`doubao-seedance-2-6-flash-261215`，视频生成，版本说明是新发布。说明写成面向高频、批量视频生产的轻量模型，延续 Seedance-2.6 的核心创作能力。12 月 19 日那条已经记下价格页上的 flash 单价，当时发布公告和模型列表没有模型 ID。这一条只记正式上架、480p 行和限时 8 折。同一公告里的 `doubao-seedance-2-6-261215` 已在 12 月 19 日记过，不并进。

价格页更新时间也是 2026-12-22。Doubao-Seedance-2.6-flash 的在线推理刊例价，单位元/百万 token，列顺序是输入不含视频、输入包含视频：480p 为 31.00 / 19.00，720p 为 28.00 / 17.00，1080p 为 25.00 / 15.00。三档都标了「原价」和「限时8折」。不含视频、16:9、输出 5 秒的示例是每条 1.49 / 3.02 / 6.08 元，折合 0.30 / 0.60 / 1.22 元/秒，4K 写成不支持。含视频、输入 2 到 30 秒、输出 5 秒的范围是 480p 1.64 到 6.39 元、720p 3.30 到 12.85 元、1080p 6.56 到 25.52 元。页上写 480p 最低约 0.24 元/秒。活动时间按 UTC+8：企业用户 2026 年 12 月 22 日 21:00 至 2027 年 1 月 31 日 24:00，个人用户同一起点至 2027 年 1 月 14 日 24:00。示例价是否已经乘上 8 折，页上没有单独标明，待核实。同一页 Doubao-Seedance-2.6 的 720p / 1080p / 4K 仍是 70.00 / 42.00、77.00 / 46.00、31.00 / 19.00，与 12 月 19 日记下的一致。

教程更新时间是 2026-12-22。模型 ID 写成 `doubao-seedance-2-6-flash-261215`。支持文生视频、首帧、首尾帧、全模态参考、编辑、延长和有声视频，不支持样片模式。参考上限是 10 张图、5 个视频、5 段音频。输出 480p 和 720p 为 8bit，1080p 为 10bit，时长 4 到 30 秒，帧率 24 fps，格式 mp4 和 mov。创建任务页写 Seedance-2.6-flash 默认 720p，可选 480p、720p、1080p。教程里的限流表按分辨率分，没有按 flash 单列：非 4K 企业 RPM 600、并发 10，个人 RPM 180、并发 3。flash 是否另有额度，这次没有打开模型列表，待核实。

OpenRouter 模型页把 Released 写成 Dec 22, 2026。调用名 `bytedance/seedance-2.6-flash`。页上写 720p 和 1080p，没有 480p。标价从 $0.1015/秒起。托管方只有 Seed。这些是 OpenRouter 转售行，不是方舟刊例价。页上的延迟和可用率是监测值。

猜测挂靠：模型 ID 和目录价在 G。这是供应商上架和限时折扣，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-23：新建，status=open。
