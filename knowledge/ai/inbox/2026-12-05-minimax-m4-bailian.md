---
title: 百炼在 12 月 4 日上架 MiniMax-M4，并标出按量目录价
captured: 2026-12-05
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
  - name: MiniMax 模型发布记录
    url: https://platform.minimax.io/docs/release-notes/models
    tier: 一手
  - name: MiniMax 定价总览
    url: https://platform.minimax.io/docs/pricing/overview
    tier: 一手
  - name: Artificial Analysis changelog
    url: https://artificialanalysis.ai/changelog
    tier: 一手
---

## 是什么

百炼中文和英文上架页都把 `MiniMax/MiniMax-M4` 写在 2026-12-04，只出现在华北 2（北京）这一节。新加坡、弗吉尼亚、法兰克福、东京和中国香港的 2026-12-04 节这次只看到 `qwen4-35b-a3b`，没有这个 ID。上架页写它是原生多模态旗舰，总参数 2.74 万亿，单 token 激活 660 亿，上下文 100 万 token，输入是文本、图片和视频。思考始终开启，支持五档思考深度和结构化输出。档位名称这次没有打开调用指南。

中文价格页更新时间是 2026-12-04 03:31:06，页上没有时区。「MiniMax-稀宇科技」表里有一行 `MiniMax/MiniMax-M4`，仅思考模式，输入 5 元、输出（思维链和回答）20 元，单位是每百万 token，免费额度无，并写上下文缓存享有折扣。这一行没有缓存单价，也没有写出地域。同表的 M3.1-Flash、M3 和更早型号不并进去。价格页开头的 125% 和 10% 是缓存计费的举例，没有写成这一行的单价。

MiniMax 自己的模型发布记录把 MiniMax M4 写在 Dec. 3, 2026，标题是新的 Open-Weight 旗舰。这早于这次窗口，不把原厂首发日改写成 12 月 4 日。定价总览这次打开了，页上没有生效日。`MiniMax-M4` 输入 $0.80、输出 $3.10、缓存读取 $0.05，单位都是每百万 token。这张表没有缓存写入价。

Artificial Analysis changelog 在 04 Dec 2026 给出 MiniMax-M4 的 Intelligence Index 47。changelog 这一节没有单价、上下文或参数量。

猜测挂靠：渠道上的模型身份和目录价在 G。这是供应商上架和标价，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。原厂发布记录的日期在上一窗口，这一条只留下百炼上架、已打开的标价和当天的 Intelligence Index。

## 处置记录

- 2026-12-05：新建，status=open。
