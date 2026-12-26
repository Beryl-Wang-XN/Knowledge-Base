---
title: 百炼国际上架 mindlab/macaron-v1.1-venti-max 和 venti-ultra，单价都是 $4 / $20
captured: 2026-12-26
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: 阿里云 Model Studio 英文上架页
    url: https://www.alibabacloud.com/help/en/model-studio/newly-released-models
    tier: 一手
  - name: 阿里云 Model Studio 中文国际上架页
    url: https://www.alibabacloud.com/help/zh/model-studio/newly-released-models
    tier: 一手
  - name: venti-ultra 模型信息
    url: https://www.alibabacloud.com/help/en/model-studio/macaron-v1-1-venti-ultra-by-mindlab
    tier: 一手
  - name: venti-max 模型信息
    url: https://www.alibabacloud.com/help/en/model-studio/macaron-v1-1-venti-max-by-mindlab
    tier: 一手
  - name: Macaron-MindLab 调用说明
    url: https://www.alibabacloud.com/help/en/model-studio/macaron-mindlab
    tier: 一手
  - name: Model Studio 英文价格页
    url: https://www.alibabacloud.com/help/en/model-studio/model-pricing
    tier: 一手
---

## 是什么

阿里云 Model Studio 英文上架页 Updated at 是 2026-12-24 23:04:06，页上没有时区。第一节日期是 2026-12-25，两款模型是 `mindlab/macaron-v1.1-venti-ultra` 和 `mindlab/macaron-v1.1-venti-max`。英文页这一节没有写出服务部署范围。中文国际上架页更新时间写成 Dec 25, 2026，同一节里 `venti-max` 的服务部署范围写成国际文本生成、深度思考、视觉理解。两页都写深度优化编程场景，在推理速度和代码质量之间取平衡。阿里云帮助中心中文上架页这次没有这两款。

两款模型信息页的 Updated at 都是 2026-12-24 23:04:05。供应商都是 MindLab。能力表相同：输入文本、图像和视频，输出文本；支持函数调用、结构化输出、Partial mode 和缓存；不支持网页搜索、批量推理、Playground 和微调。上下文 1,048,576，最大输入 1,048,576，最大输出 131,072，思考模式下最大思维链 131,072。部署范围都是 International。单价相同：输入 $4、输出 $20、缓存命中 $0.2、显式缓存创建 $0.2、显式缓存命中 $0.2，单位都是每百万 token。限流都是 RPM 5000、TPM 50,000,000。英文价格页 Updated at 是 2026-12-24 23:04:05，MindLab 表里这两款都是 International、$4 / $20、无免费额度。同一张表里更早的 `mindlab/macaron-v1.1-venti` 仍是 $1.19 / $3.74，`venti-pro` 仍是 $2 / $10。

调用说明页 Updated at 是 2026-12-24 23:04:04，写这些模型只在新加坡地域可用。系列名单包括 `venti-max` 和 `venti-ultra`。`reasoning_effort` 可选 `low`、`medium`、`high`、`xhigh`、`max`。对 `venti-pro`、`venti-max` 和 `venti-ultra`，参数 `n` 和 `parallel_tool_calls=false` 不起作用。思考模式下的思维链按输出 token 计费。参数量这几页都没有写，待核实。

猜测挂靠：新的可调用模型 ID 和目录价在 G。这是供应商上架，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-26：新建，status=open。
