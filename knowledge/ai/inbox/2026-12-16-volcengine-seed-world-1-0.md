---
title: 方舟邀测 Doubao-Seed-World-1.0，控制台单价待核实
captured: 2026-12-16
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: 火山方舟模型发布公告
    url: https://docs.volcengine.com/docs/ark/model-release-announcement
    tier: 一手
  - name: 火山方舟模型价格
    url: https://ark.volcengine.com/region:cn-beijing/docs/model-pricing
    tier: 一手
---

## 是什么

火山方舟模型发布公告的 202612 节把 `doubao-seed-world-1-0-preview-261215` 写成新发布（邀测）。说明是实时交互的世界模型，支持键鼠、自然语言和拖拽轨迹。调用 API 要联系客户经理申请。公告页最近更新时间是 2026.12.16 00:22:37，没有时区。

价格页更新时间写成 2026-12-15。Doubao-Seed-World-1.0 仍是邀测，具体单价写着到控制台的模型详情页查看。打开的单价表两格是「XX 元/次」和「XX 元/M token」，数字没有解析出来，待核实。计费项是世界初始化和实时交互，总费用是这两项相加。实时交互 token 用量约等于视频秒数乘宽度、高度和帧率再除以 1024。页上的例子是 1280×720、24 fps 时，1 秒大约 21,600 个 token。

猜测挂靠：邀测模型的计费项在 G。这是供应商的新模型，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-16：新建，status=open。
