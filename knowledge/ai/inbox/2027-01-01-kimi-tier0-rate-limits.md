---
title: Kimi 开放平台提高 Tier0 限速，并发改为 3、RPM 改为 10
captured: 2027-01-01
from: intel
module: F
business: true
status: open
review_after:
entry:
sources:
  - name: Kimi 国内平台新功能发布记录
    url: https://platform.moonshot.cn/docs/changelog
    tier: 一手
  - name: Kimi 国际 Platform Changelog
    url: https://platform.kimi.ai/docs/platform-changelog
    tier: 一手
  - name: Kimi 国内充值与限速
    url: https://platform.moonshot.cn/docs/pricing/limits
    tier: 一手
  - name: Kimi 国际 Recharge and Rate Limiting
    url: https://platform.kimi.ai/docs/pricing/limits
    tier: 一手
---

## 是什么

Kimi 国内开放平台的「平台新功能发布记录」在 2026 年 12 月最上方新增一条：Tier0 速率限制提升。正文写 Tier0 账户的并发额度由 1 提升至 3，RPM 由 3 提升至 10，TPD 调整为 Unlimited；TPM（500,000）、联网搜索 QPS（1）和充值门槛保持不变。新用户与存量 Tier0 用户同时生效。这一节没有单独日历日，只挂在 2026 年 12 月。同月下一条仍是已记录的 Kimi K3.2 Flash 上线。

国际站 Platform Changelog 在 December 2026 最上方有对应条目 Higher Tier0 rate limits，数字相同：并发从 1 到 3，RPM 从 3 到 10，TPD 改为 Unlimited；TPM 500,000、Web Search QPS 1 和充值要求不变。国际 changelog 同样没有单独日历日。

国内充值与限速页的限速表这次从页面脚本读到：Tier0 行是累计充值 ¥0、并发 3、RPM 10、TPM 500,000、TPD Unlimited、联网搜索 QPS 1。国际站同一张表读到 Tier0 为累计充值 $1、并发 3、RPM 10、TPM 500,000、TPD Unlimited、Web Search QPS 1。国内外充值门槛不同，限速数字一致。

12 月 31 日拉取时，国内 changelog 最新可见条目仍是 Kimi K3.2 Flash 上线，当时没有这条 Tier0 记录。这次是定时窗口内新出现在官方 changelog 上的平台限速变更。

猜测挂靠：供应商开放平台的调用配额变化，在 F。这是供应商侧的使用门槛，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2027-01-01：新建，status=open。
