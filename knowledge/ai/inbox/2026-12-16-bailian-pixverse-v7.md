---
title: 百炼上架 PixVerse V7 三款视频模型，北京按秒计费
captured: 2026-12-16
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
  - name: 阿里云百炼模型价格
    url: https://help.aliyun.com/zh/model-studio/model-pricing
    tier: 一手
---

## 是什么

百炼中文上架页的 2026-12-15 有三款 PixVerse V7：`pixverse/pixverse-v7-t2v`、`pixverse/pixverse-v7-it2v`、`pixverse/pixverse-v7-r2v`。页首更新时间是空的。这一段没有写服务部署范围。文生视频用提示词，图生视频在图片上加提示词，参考生视频用参考图片、参考视频和参考音频。三款都写支持 3～60 秒、有声视频，以及 480P～2K。后面几段 2026-12-15 只有 DeepSeek，没有这三款。

价格页页首更新时间也是空的，三款只在华北 2（北京）看到。输入不计费的规则只写在文生视频和图生视频：按成功生成的秒数计费，失败不计费，不消耗免费额度。V7 有声和无声单价相同。三款的秒价都是 480P 0.235 元、720P 0.469 元、1080P 0.939 元、2K 1.76 元。免费额度写无。

参考生视频另写，参考视频和输出视频都按秒计费，公式是两者计费时长之和乘以单价。参考视频时长先加总再向上取整到整数秒；没有参考视频时只算输出。参考图片和参考音频不计费。单价按输出分辨率，参考视频和输出用同一单价。其他地域的价格表这次没有看到这三款。

猜测挂靠：视频模型 ID 和按秒标价在 G。这是供应商上架和标价，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-16：新建，status=open。
