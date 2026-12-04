---
title: 百炼上架 ViduQ4 Preview 的图生视频和参考生视频
captured: 2026-12-04
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: 阿里云百炼模型上架
    url: https://help.aliyun.com/zh/model-studio/newly-released-models
    tier: 一手
  - name: 阿里云百炼模型上架（英文）
    url: https://help.aliyun.com/en/model-studio/newly-released-models
    tier: 一手
  - name: 阿里云百炼模型价格
    url: https://help.aliyun.com/zh/model-studio/model-pricing
    tier: 一手
---

## 是什么

百炼中文和英文上架页都有 2026-12-03 一节，两款都是 ViduQ4 Preview。`vidu/viduq4-preview_img2video`：中文写输入图片与文本描述后生成视频，英文写接受一张输入图片和文本。`vidu/viduq4-preview_reference2video`：输入 1～15 张参考图片与文本描述后生成视频。两页都写这是预览版，视频 3～16 秒，分辨率最高 4K。这一节没有部署范围和单价。模型详情页这次没有对上。

中文价格页把它们放在「Vidu-图生视频-基于首帧」和「Vidu-参考生视频」。计费规则写输入不计费，输出按成功生成的视频秒数计费；请求失败不产生费用，也不消耗免费额度。两个模型 ID 都只出现在华北 2（北京）。免费额度都是无。两款单价相同：540P 0.28125 元/秒，720P 0.59375 元/秒，1080P 0.75 元/秒，2K 1.1875 元/秒，4K 2.4375 元/秒。价格页没有写出这两款的生效日。弗吉尼亚、新加坡、法兰克福、东京、中国香港的表里，这次没有看到这两个模型 ID。

12 月 2 日上架的 Vidu 图像模型不并进去。上架页现在还有 2026-12-05 的可灵图像两款，日期在这次窗口之后，不并进这一条。

猜测挂靠：渠道上的模型身份和目录价在 G。这是供应商上架和标价，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-04：新建，status=open。
