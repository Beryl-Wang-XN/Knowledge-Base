---
title: 百炼北京上架 happyshrimp-2.0，无参考音频 0.2 元一首，有参考音频 0.4 元一首
captured: 2026-12-26
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: 百炼中文模型上架与更新
    url: https://help.aliyun.com/zh/model-studio/newly-released-models
    tier: 一手
  - name: 百炼 HappyShrimp 调用指南
    url: https://help.aliyun.com/zh/model-studio/happyshrimp-guide
    tier: 一手
  - name: 百炼中文模型价格
    url: https://help.aliyun.com/zh/model-studio/model-pricing
    tier: 一手
  - name: 百炼 Happy 系列开通说明
    url: https://help.aliyun.com/zh/model-studio/model-activation-usage-and-refund
    tier: 一手
---

## 是什么

百炼中文「模型上架与更新」页有一节日期是 2026-12-25，模型 ID 是 `happyshrimp-2.0`，类型是音乐生成。上架页写支持文生音乐、参考生音乐和音乐编辑；参考生音乐和音乐编辑最多输入 3 条参考素材。生成时长 10 秒至 10 分钟，输出 44.1 kHz 的 MP3 和 WAV。这一节没有写服务部署范围。中文上架页的更新时间这一栏是空的。

调用指南写只支持华北 2（北京），并且只走业务空间域名 `{WorkspaceId}.cn-beijing.maas.aliyuncs.com`，不支持 `dashscope.aliyuncs.com`。同一个 `happyshrimp-2.0` 接口覆盖文生音乐、参考生音乐和音乐编辑。`prompt` 和 `lyrics` 各最多 5000 字符。参考音频 1 到 3 条，每条 10 秒至 10 分钟，320 KB 到 25 MB。输出默认在结尾加可听水印，可用 `parameters.enable_aigc_watermark` 关掉。下载链接有效期 24 小时。指南的计费规则写输入不计费，按输出首数计费，与时长无关；单价只取决于是否传入参考音频；同一首的 MP3 和 WAV 只按 1 首计费。

中文价格页「音乐生成 / HappyShrimp」一节写华北 2（北京）：未传入参考音频 0.2 元/首，传入参考音频 0.4 元/首。没有免费额度。页上举例：传入 2 条参考音频生成 1 首，费用 0.4 元。价格页更新时间这一栏是空的。开通说明把 `happyshrimp-2.0` 列进需要单独开通的 Happy 系列。国际站英文上架页这次看到的 2026-12-25 节是 Macaron，没有 HappyShrimp。

猜测挂靠：新的可调用模型 ID 和按首价格在 G。这是供应商上架和刊例价，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-26：新建，status=open。
