---
title: 百炼在 12 月 5 日上架可灵 V4 图像生成和长图，并标出北京积分价
captured: 2026-12-06
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: 阿里云百炼模型上架与更新
    url: https://help.aliyun.com/zh/model-studio/newly-released-models
    tier: 一手
  - name: 阿里云百炼模型上架与更新（英文）
    url: https://help.aliyun.com/en/model-studio/newly-released-models
    tier: 一手
  - name: 阿里云百炼模型价格
    url: https://help.aliyun.com/zh/model-studio/model-pricing
    tier: 一手
  - name: 可灵图像生成 API 参考
    url: https://help.aliyun.com/zh/model-studio/kling-image-generation-api-reference
    tier: 一手
---

## 是什么

百炼中文和英文上架页都有 2026-12-05 一节，两款都出现在页首的华北 2（北京）/ China (Beijing) 内容里。这一节没有写服务部署范围。`kling/kling-v4-image-generation`：中文写支持文生图和参考图生图，可生成单图或组图，支持 2K、4K 和 8K。英文写 text-to-image 和带参考图生成，单图或组图，分辨率相同。`kling/kling-v4-long-image-generation`：中文写支持生成电商详情页和网页设计长图，支持 1K 和 2K。英文写 e-commerce product detail pages 和 web design，分辨率相同。中文上架页更新时间写成 2026-12-04 03:31:07，英文写成 2026-12-04 03:31:04，页上没有时区。打开的正文里没有另一处 2026-12-05 节。

中文价格页更新时间是 2026-12-04 03:31:06，页上没有时区，也没有写出这两款的生效日。「图像生成-第三方模型」下的「可灵-图像生成」写，输入的参考图、参考主体和输出图像都计费，单位是积分。1 个参考主体按 1 张参考图计，单图与组图分开计费。积分从 API 返回的 `usage.credits_consumed` 取得。计费公式写 `1 积分 = 0.025 元人民币`，`费用（元）= 总积分 × 0.025`。`kling/kling-v4-image-generation` 的总积分是（输入参考图数量 + 输入参考主体数量）乘输入单价，再加输出张数乘输出单价。`kling/kling-v4-long-image-generation` 的总积分是输入参考图数量乘输入单价，再加输出张数乘输出单价。

价格表只标了华北 2（北京）。`kling/kling-v4-image-generation` 免费额度无：输入参考图 0.8 积分/张，输入参考主体 0.8 积分/个；输出单图和输出组图都是 2K 16 积分/张、4K 24 积分/张、8K 40 积分/张。`kling/kling-v4-long-image-generation` 免费额度无：输入参考图 0.8 积分/张；网页设计 1K 140 积分/张、2K 152 积分/张；电商详情页短（short）1K 60、2K 72，中（medium）1K 120、2K 140，长（long）1K 200、2K 220，单位都是积分/张。同一节后面的可灵 V3 是另一套按元/张、输入不计费的规则，不并进这两款。弗吉尼亚、新加坡、法兰克福、东京、中国香港的表里，这次没有看到这两个模型 ID。

图像生成 API 参考的更新时间是 2026-12-03 18:53:26，早于上架节的日期，不把接口页的时间改写成 12 月 5 日。该页写图像生成通常要 1 到 2 分钟，只支持异步，请求头要带 `X-DashScope-Async: enable`。示例地址是华北 2（北京）：`POST https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/api/v1/services/aigc/image-generation/generation`。`kling/kling-v4-image-generation` 支持多张参考图和官方多图主体，不支持视频主体。分辨率可选 `2k`、`4k`、`8k`，默认 `2k`。单图用 `n`，范围 1 到 9，默认 1。组图用 `series_amount`，默认 4，可以是 2 到 10，或 `auto`（提交时在 2 到 9 张里确定）。输出格式是 png。参考图与主体合计不超过 10。长图生成 API 这次没有另开。

猜测挂靠：渠道上的模型身份和目录价在 G。这是供应商上架和标价，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-06：新建，status=open。
