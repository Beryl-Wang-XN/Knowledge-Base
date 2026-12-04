---
title: OpenAI 放出 Health alerts，可按错误率、缓存命中、限流和 Fast 溢出告警
captured: 2026-12-04
from: intel
module: D-serving
business: true
status: open
review_after:
entry:
sources:
  - name: OpenAI API changelog
    url: https://developers.openai.com/api/docs/changelog
    tier: 一手
  - name: OpenAI Health alerts 指南
    url: https://developers.openai.com/api/docs/guides/health-alerts
    tier: 一手
---

## 是什么

OpenAI API changelog 在 December, 2026 下有一节日期是 Dec 3。Feature：放出 Health alerts。平台用户可以在某些指标越过阈值，或某些事件被触发时，经已配置的通知方式收到通知。changelog 这一节没有列出指标、窗口或标价。

指南页这次打开了，页上没有单独的发布日期。自定义规则有四类。Error rate 看选定 HTTP 错误码的请求占全部匹配请求的比例是否上升。Prompt cache hit rate 看缓存输入 token 占全部输入 token 的比例是否下降，按 token 计，不是按有缓存命中的请求占比计。Approaching rate limit 看是否持续接近组织或项目的速率限制。Service tier spillover 看有资格走 Fast 的尝试里，有多少因为容量退回标准档。

指南写的窗口和门槛：Error rate 可选 5、15 或 30 分钟，滚动窗口至少 100 个匹配请求。Prompt cache hit rate 固定 15 分钟，至少 100 个匹配请求，并且至少 1,000 个有可用缓存测量的输入 token。Approaching rate limit 选 RPM 或 TPM，按连续 1 到 60 分钟里每分钟的峰值利用率评估，不设最少请求数；专用模型不支持。Service tier spillover 窗口 5 分钟，至少 100 次有资格的尝试。API 里这个条件叫 `service_tier_fallback_rate`，来源档是 `fast`。控制台上的阈值是百分比，API 用小数，指南写 0.05 表示 5%。错误率、缓存命中和溢出每分钟评估一次滚动窗口，连续两次越阈才触发，连续两次健康才解除。限流告警按配置的连续分钟数触发，解除仍是连续两次健康。指南写通知通常在状态变化后几分钟到达，不保证送达时间。

邮件可以通知对应的 owner，再加最多 20 个地址。Webhook 要同时订阅 `health.alert.triggered` 和 `health.alert.resolved`。载荷里只有通知 ID，测量值、阈值和维度要用组织 Admin API key 再取。组织规则走 `/v1/organization/health/alert_rules`，项目规则走 `/v1/organization/projects/{project_id}/health/alert_rules`。更新要带 `expected_version`。创建后不能改条件类型。通知可检索 30 天。

自定义规则额度按整个组织计，停用的规则仍占名额。默认 3 条，不含 webhook。累计合格预付费至少 $100 为 10 条，仍不含 webhook。至少 $500，或销售管理的组织、合格的后付费或定制账单，为 100 条并包含 webhook。指南没有写告警本身另收费。

同一页还写了默认的 spend alert 和 API key 到期提醒。Spend alert 只发通知，不截停请求。指南没有把这两项写成 12 月 3 日新放出，也不占自定义规则额度。指南里的 5%、15 分钟 HTTP 500，以及 $1,000 月限额的 80%，是创建示例，不是默认阈值。

猜测挂靠：错误、限流、Fast 退回和缓存命中都是服务运行中的信号，在 D-serving。这是友商的平台能力，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-04：新建，status=open。
