---
title: 方舟 Coding Plan 从 12 月 22 日起停止向新用户提供 glm-5.3，1 月 5 日下线
captured: 2026-12-23
from: intel
module: F
business: true
status: open
review_after:
entry:
sources:
  - name: 火山方舟 Coding Plan 模型下线公告
    url: https://ark.volcengine.com/region:cn-beijing/docs/coding-plan-personal-model-deprecation
    tier: 一手
  - name: 火山方舟 Coding Plan 套餐概览
    url: https://ark.volcengine.com/region:cn-beijing/docs/coding-plan-personal-plan-overview
    tier: 一手
---

## 是什么

火山方舟 Coding Plan 模型下线公告的更新时间是 2026-12-22。新增一节「2026.12.22 启动模型下线说明」，对象是 `glm-5.3`。启动和通知时间是 2026-12-22 10:00:00（UTC+8）。同一时刻起停止对新用户提供服务。新用户的定义是：购买了 Coding Plan、但没有用过该模型的用户。模型服务下线时间是 2027-01-05 14:00:00（UTC+8）。建议迁移到 `glm-5.4`。到期未迁移会影响业务。公告没有写到期后是否自动改路由。

套餐概览的更新时间也是 2026-12-22。支持模型表里 `glm-5.3` 标了「即将下线」，上下文 1024K，最大输出 128K，输入只有文本。同一张表的 `glm-5.3-flash` 和 `glm-5.4` 都支持文本、图片和视频，没有下线标记。`glm-latest` 当前指向 `glm-5.4`。Coding Plan 的套餐单价这次没有打开活动页，待核实。Agent Plan 是否同步下线，打开的这份个人版公告没有写，待核实。

猜测挂靠：供应商套餐里的模型上下架在 F。这是在售渠道的停售安排，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-23：新建，status=open。
