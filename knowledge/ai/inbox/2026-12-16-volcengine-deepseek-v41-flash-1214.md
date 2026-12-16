---
title: 方舟上架 DeepSeek-V4.1-Flash-1214 的标准版和经济版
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
  - name: 火山方舟 DeepSeek-V4.1-Flash
    url: https://docs.volcengine.com/docs/ark/deepseek-v4-1-flash?lang=zh
    tier: 一手
  - name: 火山方舟模型价格
    url: https://ark.volcengine.com/region:cn-beijing/docs/model-pricing
    tier: 一手
---

## 是什么

火山方舟模型发布公告的 202612 节把两个 ID 写成新发布：`deepseek-v4-1-flash-1214-261214` 和 `deepseek-v4-1-flash-1214-economy-261214`。标准版相对 `deepseek-v4-1-flash-261017` 加强 Agent，并写原生支持 Computer Use 和并行工具调用。经济版写成同一套权重，价格更低、生成更慢。公告页最近更新时间是 2026.12.16 00:22:37，没有时区。模型页最近更新时间是 2026.12.15 20:28:32，推荐版本写成 `deepseek-v4-1-flash-1214-261214`。12 月 14 日原厂的 1214 和 11 月 14 日的经济版不并进去。

价格页更新时间写成 2026-12-15。行名仍是 DeepSeek-V4.1-Flash 和 DeepSeek-V4.1-Flash经济版，没有印出 1214 的模型 ID。在线推理（常规），单位元/百万 token，另有缓存存储 元/百万 token/小时：标准版空闲输入 1.00、缓存命中 0.02、输出 4.00、存储 0.017，高峰 2.00、0.04、8.00、0.017。经济版空闲 0.80、0.016、3.20、0.017，高峰 1.60、0.032、6.40、0.017。音频输入两列都是「-」。

在线推理（低优）和批量推理只有 DeepSeek-V4.1-Flash 一行，输入 1.00、缓存命中 0.02、输出 4.00，没有高峰空闲分列，也没有经济版行。低优说明写：输入和输出大约是常规的 50%，缓存命中与常规相同；有高峰空闲的模型，空闲仍按常规空闲价，高峰再用低优价；低优只支持隐式缓存，没有额外缓存存储费。经济版这组数字和 11 月 15 日那条里的 1017 经济版相同，价格页没有写成这次改了单价。

猜测挂靠：云上的模型 ID 和目录价在 G。这是供应商上架，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-16：新建，status=open。
