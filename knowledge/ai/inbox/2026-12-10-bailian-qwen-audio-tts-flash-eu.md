---
title: 百炼在欧盟上架 qwen-audio-3.1-tts-flash
captured: 2026-12-10
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: 百炼模型上架与更新（中文）
    url: https://help.aliyun.com/zh/model-studio/newly-released-models
    tier: 一手
  - name: Model Studio newly released models
    url: https://help.aliyun.com/en/model-studio/newly-released-models
    tier: 一手
  - name: 百炼模型调用价格（中文）
    url: https://help.aliyun.com/zh/model-studio/model-pricing
    tier: 一手
  - name: 百炼国际站模型价格
    url: https://www.alibabacloud.com/help/zh/model-studio/model-pricing
    tier: 一手
---

## 是什么

中文上架页和英文上架页都有 2026-12-09 一节，服务部署范围是欧盟语音合成，模型 ID 是 `qwen-audio-3.1-tts-flash`。两页页首的更新时间这次都没有保留。同一 ID 在中文上架页更早的一节是 2026-09-18，国际一节是 2026-10-12。这一条只记欧盟，不把首发日改写成 12 月 9 日。

中文价格页页首更新时间也没有保留。德国（法兰克福）一节把 `qwen-audio-3.1-tts-flash` 写成服务部署范围欧盟，输入 1.677 元、输出 13.636 元，每百万 token，没有免费额度列。同一节说明写，只有华北 2（北京）有免费额度。新加坡那一行也是 1.677 元和 13.636 元，同样没有免费额度列。北京一行是输入 1.5 元、输出 12 元，免费额度 100 万 token，有效期写自开通百炼或模型发布之日起 90 天内、以较晚者为准。计费规则写这个 ID 按输入和输出 token 分别计费。

国际站价格页更新时间是 2026-12-09 05:56:42。欧盟行是输入 0.23 美元、输出 1.87 美元，每百万 token，没有免费额度列。带 100 万 token 免费额度的那一行也是 0.23 美元和 1.87 美元；说明写只有新加坡有免费额度。另一行是 0.212 美元和 1.696 美元，抓取文本里没有地域名，不把它写成北京或欧盟。中文页的元和国际站的美元没有按汇率换算。速率限制页没打开。

猜测挂靠：模型地域和目录价在 G。这是供应商上架和标价，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-10：新建，status=open。
