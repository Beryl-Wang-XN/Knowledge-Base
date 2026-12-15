---
title: 腾讯云 TokenHub 新增 MiniMax-M4-Highspeed
captured: 2026-12-15
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: 腾讯云 TokenHub 产品动态
    url: https://cloud.tencent.com/document/product/1823/130675
    tier: 一手
  - name: 腾讯云 TokenHub 模型列表
    url: https://cloud.tencent.com/document/product/1823/130051
    tier: 一手
  - name: 腾讯云 TokenHub 模型价格
    url: https://cloud.tencent.com/document/product/1823/130055
    tier: 一手
  - name: MiniMax 定价总览
    url: https://platform.minimax.io/docs/pricing/overview
    tier: 一手
  - name: MiniMax 文本生成说明
    url: https://platform.minimax.io/docs/guides/text-generation
    tier: 一手
  - name: MiniMax 模型对照
    url: https://platform.minimax.io/docs/guides/text-models-matrix
    tier: 一手
---

## 是什么

腾讯云 TokenHub 产品动态最近更新时间是 2026-12-14 11:34:00。2026 年 12 月表里新增一行：新增支持 MiniMax-M4-HighSpeed，发布时间 2026-12-14。模型列表最近更新时间是 2026-12-14 22:00:54。调用参数 `minimax-m4-highspeed`。能力写的是深度思考、Function Calling、Cache 和多模态理解。上下文 1M，最大输入 1M，最大输出 256k。

价格页最近更新时间是 2026-12-14 22:01:11，没有单独的生效日。按 Token 后付费表的单位是元/百万 tokens。广州页签：推理输入 10、推理输出 40、缓存命中 0.6，缓存写入 5 分钟和 1 小时两列是「-」。新加坡页签：11.5145、44.6186、0.7197，缓存写入两列也是「-」。同一张广州表里 MiniMax-M4 是 5、20、0.3。两页没有写折扣期限。

MiniMax 文本生成说明把 `MiniMax-M4-Highspeed` 写成 M4 的高速版，性能相同，输出大约 2 到 3 倍，只按量。对照页写输入是文本、图像和视频，上下文 1M，默认输出 128K，最大 256K；思考始终打开，默认 `effort` 是 `max`，不能关掉。定价总览这次能看到输入 $1.60、输出 $6.20、缓存读 $0.10，同一表里 M4 是 $0.80、$3.10、$0.05。这三页都没有发布日期，不把原厂单价写成 12 月 14 日新标出的价。12 月 5 日记下的是百炼上的 M4，不并进这一条。

猜测挂靠：云上模型档和目录价在 G。这是供应商上架，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-15：新建，status=open。
