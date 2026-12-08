---
title: 百炼上架 HappyWan 和优速版，按输出分辨率对输入和输出视频按秒计费
captured: 2026-12-08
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
  - name: 阿里云百炼限流
    url: https://help.aliyun.com/zh/model-studio/rate-limit
    tier: 一手
---

## 是什么

百炼中文和英文上架页都有 2026-12-07 一节。这次打开时，两页页首的更新时间都没有保留下来。页首这一节没有写服务部署范围。`happywan`：中文写 HappyWan 一体化参考生视频模型标准版，支持文生视频、图生视频（首帧、尾帧、首尾帧）、参考生视频与视频延长，输出 480P、720P、1080P，最长 45 秒。英文写 all-in-one reference video，能力相同，并写 video extension。`happywan-prime`：中文写是 happywan 的优速版，任务完成更快，能力与标准版对齐。英文写 prime version，完成更快，能力与标准版相同。后面的地域页签里，有一节把服务部署范围写成国际视频生成，另几节写成全球视频生成。中文页最后一节能看到中国香港的其他模型，这一节的 HappyWan 写成全球视频生成。

中文价格页「视频生成」下有「HappyWan-视频生成」。计费规则写输入视频和输出视频都按秒计费，失败不计费。公式是 `费用 = 输入视频时长 × 输入单价 + 输出视频时长 × 输出单价`。没有输入视频时只按输出时长计。输入和输出单价都按输出分辨率确定。以下模型所有地域都没有免费额度。页首更新时间这次没有保留下来，也没有写出生效日。

华北 2（北京）没有部署范围列。`happywan-prime`：480P 输入 0.27 元/秒、输出 0.45 元/秒；720P 输入 0.54、输出 0.9；1080P 输入 1.08、输出 1.8。`happywan`：480P 输入和输出都是 0.3；720P 都是 0.6；1080P 都是 1.2。单位都是元/秒，免费额度无。

新加坡的部署范围是国际。`happywan-prime`：480P 输入 0.297503 元/秒、输出 0.495838；720P 输入 0.612506、输出 1.020844；1080P 输入 1.225012、输出 2.041687。`happywan`：480P 输入和输出都是 0.37471；720P 都是 0.74942；1080P 都是 1.49884。日本（东京）、德国（法兰克福）、美国（弗吉尼亚）、中国香港的部署范围都是全球，两款的三档单价与北京相同。

限流页把 `happywan` 和 `happywan-prime` 写成异步动态限流：不按 TPM，按并发额度，额度等于基础并发加浮动并发。超出后任务仍提交成功，状态先是 PENDING，开始处理后是 RUNNING。该功能写于 2026 年 12 月 8 日至 12 月 15 日灰度，灰度期间以实际请求为准。支持地域是华北 2（北京）、新加坡，以及全球地域里的日本、德国、美国、中国香港。基础并发表标明是功能规划值，上线后以控制台为准。个人账号基础并发为 1。月消费不超过 10 万元、10 万到 100 万、以及超过 100 万这三档，`happywan` 都是 5；`happywan-prime` 是 5、7、10。浮动并发只写给 Prime，目前是 `happywan-prime`，按近 7 天使用和平台资源每日调整。同一节后面的 HappyHorse 文生视频是另一套只对输出按秒计费的规则，不并进这两款。

猜测挂靠：渠道上的模型身份和目录价在 G。这是供应商上架和标价，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-08：新建，status=open。
