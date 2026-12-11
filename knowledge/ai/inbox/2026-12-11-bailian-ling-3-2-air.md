---
title: 百炼华北 2 上架 antdigital/ling-3.2-air
captured: 2026-12-11
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: 百炼模型上架与更新
    url: https://help.aliyun.com/zh/model-studio/newly-released-models
    tier: 一手
  - name: 百炼模型调用价格
    url: https://help.aliyun.com/zh/model-studio/model-pricing
    tier: 一手
  - name: 百炼 Ling 调用文档
    url: https://help.aliyun.com/zh/model-studio/antdigital
    tier: 一手
---

## 是什么

百炼中文上架页有 2026-12-10 一节，模型 ID 是 `antdigital/ling-3.2-air`，标签是文本生成、视觉理解、深度思考。页首更新时间这次是空的，这一节没有写地域名。正文写它是蚂蚁数科直供，延续 Ling-3.0-flash-VL，支持文本和图片，总参数 124B，每个 token 激活 5.5B，上下文上限 1M，默认开启思考模式。11 月 23 日的开源权重不并进去。英文上架页这次打开超时。

价格页更新时间也是空的。Ling 表只在华北 2（北京）看到这一行：输入 2 元、输出 6 元（每百万 token，输出含思维链和回答），免费额度无。同一张表里 `antdigital/Ling-3.1-flash` 写着限时 2.5 折，`ling-3.2-air` 这一行没有折扣。价格表没有单独的缓存单价列。页首说明输入单价不含缓存单价。

调用文档写该系列仅在华北 2（北京）可用。`antdigital/ling-3.2-air` 是混合思考，默认开启，可用 `enable_thinking: false` 关掉。上下文长度写成 1048576 token。思考模式下思维链按输出 token 计费。隐式缓存命中按输入价格的 20% 计费。图片用 `image_url`，链接和 Base64 都可以，单次可传多张。Function Calling 支持流式工具入参，不支持 `parallel_tool_calls`。结构化输出只写了 `json_object`。不支持联网搜索。限流数字这次没有打开限流页。

猜测挂靠：模型档案在 G。这是供应商上架和目录价，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-11：新建，status=open。
