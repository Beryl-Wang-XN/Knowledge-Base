---
title: 百炼北京上架可灵 V4.5 Preview 和两款 V4 Flash 视频模型
captured: 2026-12-26
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: 百炼中文模型上架与更新
    url: https://help.aliyun.com/zh/model-studio/newly-released-models
    tier: 一手
  - name: 百炼中文模型价格
    url: https://help.aliyun.com/zh/model-studio/model-pricing
    tier: 一手
  - name: 可灵 V4.5 Preview 模型信息
    url: https://help.aliyun.com/zh/model-studio/kling-v4-5-preview-video-generation
    tier: 一手
  - name: 可灵 V4 Flash 模型信息
    url: https://help.aliyun.com/zh/model-studio/kling-v4-flash-video-generation
    tier: 一手
  - name: 可灵 V4 Flash Omni 模型信息
    url: https://help.aliyun.com/zh/model-studio/kling-v4-flash-omni-reference-video-generation
    tier: 一手
---

## 是什么

百炼中文「模型上架与更新」页在 2026-12-25 另有一节，三款可灵视频模型一起出现。推理服务供应商都写成可灵 AI。三款模型信息页都只列出华北 2（北京）。

`kling/kling-v4.5-preview-video-generation`：上架页写支持文生视频、首帧生视频和首尾帧生视频，可直接生成 1080P 正片，也可先生成 480P 样片。时长 3～45 秒，固定有声。模型信息页写输入图像和文本，输出视频；提示词改写、全模态参考、视频延长和视频编辑都不支持；首尾帧生视频支持。价格页和模型信息页都写 480P 0.4 元/秒、1080P 1.5 元/秒，无免费额度。生成 480P 样片和每次转为 1080P 正片分别计费，转正片按 1080P 单价。

`kling/kling-v4-flash-video-generation`：上架页写支持文生视频和首帧生视频，生成 3～20 秒的 720P 有声视频。模型信息页写首尾帧、全模态参考、视频延长和视频编辑都不支持。价格是 720P 0.6 元/秒，无免费额度。

`kling/kling-v4-flash-omni-reference-video-generation`：上架页写支持文生视频、首帧或尾帧生视频、参考生视频和视频编辑，输出 3～20 秒的 720P 视频，支持保留输入视频原声。模型信息页写输入图像、文本和视频；首尾帧、全模态参考（图像、视频和主体）和视频编辑支持；视频延长不支持。无视频输入时 0.6 元/秒，有视频输入时 0.4 元/秒。有视频输入时，计费时长是 max（输入视频总时长，生成视频时长）加生成视频时长。

三款模型信息页的限流都是 RPS 5、并发 10，并写同一 API Key 下可灵图像和视频模型共享并发，合计最多 10 个任务。价格页同一节还列出已有的 `kling/kling-v4-video-generation` 和 `kling/kling-v4-omni-reference-video-generation`，上架页 2026-12-25 这一节没有这两款。国际站英文上架页这次看到的 2026-12-25 节是 Macaron，没有这三款可灵视频模型。

猜测挂靠：新的可调用模型 ID 和按秒价格在 G。这是供应商上架和刊例价，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-26：新建，status=open。
