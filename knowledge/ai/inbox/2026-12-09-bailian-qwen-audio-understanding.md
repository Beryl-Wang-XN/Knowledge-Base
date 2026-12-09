---
title: 百炼上架 qwen-audio-3.1-understanding，北京输入 6 元、输出 2.7 元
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

百炼中文上架页页首有 2026-12-08 的 `qwen-audio-3.1-understanding`。这一节没有写服务部署范围。中文写它同时做语音识别、分角色转写和通用音频理解，支持多人录音的分角色转写，以及语音、环境声和音乐。英文页首同一节写 Audio Understanding，能力相同。后面的地域页签里，中文还有一节把同一个 ID 放在 2026-12-08；英文对应位置这个 ID 出现在下一个 2026-12-08 标题之前，没有自己的日期行。日本、德国、美国、中国香港那几页这次打开的 2026 节从 2026-12-07 的 HappyWan 开始，没有这一行。页首更新时间这次没有保留下来。

价格页「音频理解 / Qwen-Audio-Understanding」按输入和输出 token 分别计费。华北 2（北京）：输入 6 元/百万 token，输出 2.7 元/百万 token，免费额度 100 万 token。表头写有效期自开通百炼、模型发布或申请通过之日起 90 天，以较晚者为准。新加坡：输入 6.563 元/百万 token，输出 2.99 元/百万 token。新加坡这一表没有免费额度列，也没有部署范围列。这一节没有缓存单价，没有生效日。价格页更新时间这次没有保留下来。

同一页后面的国际页签把 `deepseek-v4-pro-0813`、`kimi-k3.1-pro`、`qwen3.7-text-embedding`、`qwen3.7-plus`、`qwen3.8-flash` 和 `qwen-image-3.0-pro` 也挂在 2026-12-08。英文把 `qwen3.7-plus` 写成与快照 `qwen3.7-plus-2026-05-26` 功能相同。其他地域页签里这些模型的日期更早，例如中国香港页的 `kimi-k3.1-pro` 仍在 2026-11-04。不把这些行当成 12 月 8 日的新上架。

猜测挂靠：渠道上的模型身份和目录价在 G。这是供应商上架和标价，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-09：新建，status=open。
