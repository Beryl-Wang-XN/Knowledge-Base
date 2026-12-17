---
title: Gemini Live 1 一般可用，Live Duplex 1 按会话时长计费
captured: 2026-12-17
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: Gemini API changelog
    url: https://aistudio.google.com/docs/changelog
    tier: 一手
  - name: Gemini API 定价
    url: https://ai.google.dev/gemini-api/docs/pricing
    tier: 一手
  - name: Google 博客
    url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/
    tier: 一手
---

## 是什么

Gemini API changelog 的日期是 December 16, 2026。`gemini-live-1` 一般可用，免费档和付费档都有，走 Live Interactions API（WebRTC 和 WebSocket）以及 `BidiGenerateContent`（WebSocket）。changelog 写 70 多种语言、2000 多种预设声音。`gemini-4-live` 继续可用，没有宣布给已有 `BidiGenerateContent` 集成的关闭日。

同一节放出 `gemini-live-duplex-1`，在 `v1beta` 上只走 Live Interactions API（WebRTC 和 WebSocket），免费档和付费档都有，并发会话按档有上限，不用于常开应用。它听、看 1 FPS 的摄像头或屏幕，异步思考，在一条全双工时间线上说话。Live Interactions API 增加了 `/v1beta/interactions/{id}:webrtc` 和 `wss://generativelanguage.googleapis.com/v1beta/interactions/live`，以及按交互发放的临时 `auth_tokens`。速率限制页没打开。上下文长度在 changelog 和下面打开的定价页上都没有写，待核实。

定价页的 `gemini-live-1` 付费档，单位是每百万 token：文本输入 $0.75，音频输入 $3.00 或 $0.005/分钟，图像/视频输入 $1.00 或约 $0.015/分钟（1 FPS）。输出含思考 token：文本 $4.50，音频 $12.00 或 $0.018/分钟。上下文缓存只写隐式缓存，显式缓存不支持，并写成 95% 折扣：文本 $0.0375，音频 $0.15，图像/视频 $0.05。免费档输入、输出和缓存都写 Free of charge。Google 搜索接地：免费档写 Supported；付费档与页上其他 Gemini 3 及更新模型共用每月 5,000 次免费，之后每 1,000 次 $14，每日上限 1,500 次。免费档「用于改进产品」是 Yes，付费档是 No。同一页的 `gemini-4-live` 图像/视频输入写成 $1.00 或 $0.002/分钟，和 Live 1 的约 $0.015/分钟不是同一个分钟价。

`gemini-live-duplex-1` 在定价页分成会话时长和思考 token。付费档音频会话 $0.09/分钟，按秒计；音频加 1 FPS 视频 $0.105/分钟，写成 $0.09 音频加 $0.015 视频。待机 $0.02/分钟标成即将推出，现在 Not available。思考输入（文本）$1.50/百万 token，思考输出（含思考和函数调用）$7.50/百万 token，思考输入的上下文缓存 $0.075/百万 token，只写隐式缓存和 95% 折扣。会话从连上计到断开，静音也计，按整秒向下取整；有活跃 1 FPS 视频帧的秒用音视频价。WebRTC 会话若没有对话，每个 `interaction.id` 最少计 15 秒；WebSocket 按整秒、没有最低时长。建连失败是 $0。页上的例子：10 分钟纯音频会话时长 $0.90，另加用掉的思考 token。待机上线前，开着的会话即使没人说话也按全价。定价页写空闲或已断开的 Duplex 会话在 60 秒 `session_idle_timeout` 后也会自动结束。

博客也是 Dec 16, 2026。缓存折扣写成两款都是缓存输入 token 的 95%，和定价页一致。博客把 Duplex 写成主要优化英语，changelog 这一节没有这句。博客写 Artificial Analysis Speech-to-Speech Index 上 Duplex 第 1、Live 1 第 3，Full-Duplex-Bench v1.5 平均 88.4%，Tau-Bench 3.0 Voice 任务完成率 88.0%、上一款 79.2%。这次打开的 Artificial Analysis changelog 在 16 Dec 2026 没有对应文章，这些分数留在博客。Gemini app 里的 Live 是客户端，不另开。Google Cloud 的发布说明这次没打开，Cloud 上的单价待核实。

猜测挂靠：两款实时模型的身份和目录价在 G。这是对标模型和标价，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-17：新建，status=open。
