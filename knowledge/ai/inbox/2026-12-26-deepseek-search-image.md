---
title: DeepSeek Search API 增加图片搜索，单价与文本搜索相同
captured: 2026-12-26
from: intel
module: F
business: true
status: open
review_after:
entry:
sources:
  - name: DeepSeek 英文更新日志
    url: https://api-docs.deepseek.com/updates
    tier: 一手
  - name: DeepSeek 中文更新日志
    url: https://api-docs.deepseek.com/zh-cn/updates
    tier: 一手
  - name: DeepSeek 英文网页搜索指南
    url: https://api-docs.deepseek.com/guides/search/
    tier: 一手
  - name: DeepSeek 中文网页搜索指南
    url: https://api-docs.deepseek.com/zh-cn/guides/search/
    tier: 一手
  - name: DeepSeek 英文定价页
    url: https://api-docs.deepseek.com/quick_start/pricing
    tier: 一手
  - name: DeepSeek 中文定价页
    url: https://api-docs.deepseek.com/zh-cn/quick_start/pricing
    tier: 一手
---

## 是什么

DeepSeek 英文更新日志新增一节，日期是 2026-12-25。正文写 Search API 现在支持图片搜索，由 DeepSeek 自研搜索引擎提供：可以用文本搜图，也可以用查询图找相似图，并可附带文字描述，或只搜图片中的指定区域。结果包含图片和文字，计费与文本搜索相同。中文更新日志同一天同一节，文字对应。

网页搜索指南写接口仍是 `POST https://api.deepseek.com/v1/tools/search`。文本搜索的 `type` 默认 `text`。图片搜索的 `type` 是 `text_to_image` 或以图搜图的 `image_to_image`。以文搜图必须带 `query`，不接受 `image`，传入会返回 400。以图搜图必须带 `image`，`url` 和 `base64` 只能传一个；`query` 可选；`image.region` 用相对坐标裁一块再搜。查询图支持 JPEG、PNG、GIF 首帧和 WebP，单张不超过 32 MiB，单边 10 到 8192 像素。`count` 默认 10，范围 1 到 50。图片搜索返回的 `content` 是文字和图片片段组成的数组；文本搜索的 `content` 仍是字符串。`image.url` 和 `image.thumbnail_url` 是临时链接，7 天后过期，访问这些链接不计费。

英文定价页把 Search API 写成文本与图片搜索，每 1,000 次成功请求 $0.75。中文定价页同一行是每 1,000 次成功请求 5 元。指南写只有 HTTP 200 且 `results` 非空才计费；失败、无结果、超时，以及图片搜索在发起搜索前失败，都不计费。`count` 不影响单次价格。文本搜索和图片搜索共用账号级 QPS 100。模型经服务端工具做的搜索仍不计搜索次数，只计模型 token。客户端直接调 Search API 才按上表计费。模型 token 价这次打开的定价页没有改：`deepseek-flash` 仍是 DeepSeek-V4.1-Flash-1214。

猜测挂靠：供应商搜索能力和按次价格在 F。这是在售 API 的能力与计费项，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-26：新建，status=open。
