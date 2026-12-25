---
title: 火山方舟公布应用实验室和 Bot API 下线，12 月 31 日起停建停改，2027 年 2 月 24 日停服
captured: 2026-12-25
from: intel
module: F
business: true
status: open
review_after:
entry:
sources:
  - name: 火山方舟应用实验室及 Bot API 下线公告
    url: https://ark.volcengine.com/region:cn-beijing/docs/app-lab-bot-api-deprecation
    tier: 一手
  - name: 火山方舟产品更新公告
    url: https://ark.volcengine.com/region:cn-beijing/docs/product-update-announcements
    tier: 一手
---

## 是什么

火山方舟「应用实验室及 Bot API 下线公告」的更新时间是 2026-12-24。公告写，随着智能体开发能力升级，应用实验室和 Bot API 将按计划下线，并会通过短信、站内信通知受影响用户。

下线计划分三步，时间都是 UTC+8。启动和通知是 2026-12-24 10:00，当天公布下线时间和迁移指南。禁止应用创建和编辑是 2026-12-31 10:00，此后应用实验室不再支持新建或修改应用，创建和更新接口同步停用；已发布的应用仍可通过 Bot API 调用。正式下线是 2027-02-24 10:00，应用实验室和 Bot API 停止服务，届时不能再通过 Bot API 调用应用实验室里的应用。

下线范围包括：控制台首页推荐应用里的应用实验室入口、在线推理接入点详情页的关联应用入口和概览卡片，以及 Bot API 本身，和应用的创建、更新、删除接口。迁移目标是方舟已提供的 Managed Agents。零代码应用可在控制台一键迁移，高代码应用暂不支持一键迁移，需要在 Managed Agents 里手动重建。迁移后还要把业务代码从 Bot API 改到 Managed Agents API，并在切换前核对调用耗时和费用变化。公告没有写新的模型单价。产品更新公告的更新时间也是 2026-12-24，打开后最新一节仍是 202611，没有单独列出这次下线。

猜测挂靠：供应商平台能力的停服安排在 F。这是在售渠道的产品下线，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-25：新建，status=open。
