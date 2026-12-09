---
title: 百炼美国地域新增 happywan-prime-us，单价与新加坡的 happywan-prime 相同
captured: 2026-12-09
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
---

## 是什么

百炼中文和英文上架页的美国页签都有 2026-12-08。中文写新增 `happywan-prime-us`，服务部署范围是美国，输入和输出价格对齐新加坡地域的 `happywan-prime`。英文写 Added happywan-prime-us，部署范围 United States，单价与新加坡的 happywan-prime 相同。页首的 2026-12-08 只有音频理解模型，没有这个 ID。12 月 7 日已经记下的 `happywan` 和 `happywan-prime` 不并进这一条。

价格页「HappyWan-视频生成」仍写输入视频和输出视频都按秒计费，失败不计费，单价按输出分辨率取。说明写以下模型所有地域都没有免费额度。没有生效日，页首更新时间这次没有保留下来。

美国（弗吉尼亚）现在有三行。`happywan-prime-us` 的部署范围是美国：480P 输入 0.297503 元/秒、输出 0.495838 元/秒；720P 输入 0.612506、输出 1.020844；1080P 输入 1.225012、输出 2.041687。这三组和新加坡「国际」部署范围的 `happywan-prime` 相同。同一张美国表里，`happywan-prime` 和 `happywan` 的部署范围仍是全球，单价仍与华北 2（北京）那一组相同：prime 为 0.27/0.45、0.54/0.9、1.08/1.8，标准版三档输入和输出都是 0.3、0.6、1.2。东京、法兰克福、中国香港的表里没有 `happywan-prime-us`。

猜测挂靠：渠道上的模型身份和目录价在 G。这是供应商上架和标价，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-09：新建，status=open。
