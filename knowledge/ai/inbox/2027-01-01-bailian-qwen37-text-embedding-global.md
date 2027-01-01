---
title: 百炼在 12 月 31 日把已有的 qwen3.7-text-embedding 扩到全球文本向量部署
captured: 2027-01-01
from: intel
module: F
business: true
status: open
review_after:
entry:
sources:
  - name: 百炼中文模型上架与更新
    url: https://help.aliyun.com/zh/model-studio/newly-released-models
    tier: 一手
  - name: Model Studio 英文 Model releases and updates
    url: https://www.alibabacloud.com/help/en/model-studio/newly-released-models
    tier: 一手
  - name: 百炼中文 qwen3.7-text-embedding 模型页
    url: https://help.aliyun.com/zh/model-studio/qwen3-7-text-embedding
    tier: 一手
  - name: Model Studio 英文 qwen3.7-text-embedding 模型页
    url: https://www.alibabacloud.com/help/en/model-studio/qwen3-7-text-embedding
    tier: 一手
  - name: 百炼中文模型价格
    url: https://help.aliyun.com/zh/model-studio/model-pricing
    tier: 一手
  - name: Model Studio 英文模型价格
    url: https://www.alibabacloud.com/help/en/model-studio/model-pricing
    tier: 一手
  - name: Hugging Face Qwen 作者列表
    url: https://huggingface.co/api/models?author=Qwen&sort=createdAt&direction=-1&limit=5
    tier: 一手
  - name: OpenRouter Models API
    url: https://openrouter.ai/api/v1/models
    tier: 一手
---

## 是什么

百炼中英文「模型上架与更新」在若干地域页签把 `qwen3.7-text-embedding` 记在 2026-12-31，部署范围写成全球文本向量。英文上架页 Updated at 是 2026-12-31 02:02:11。中英文说明一致：这是通义实验室基于 Qwen3.7 训练的多语言文本向量模型，相对 text-embedding-v4 提升检索、聚类和分类；在 MTEB 多语言、中英、Code 检索等评测上效果提升 20%；支持 256 到 2560 维自定义向量。20% 是厂商自己的对照说法。

这不是这款模型第一次出现在百炼。中文上架页北京相关记录里，`qwen3.7-text-embedding` 已出现在 2026-07-15；国际文本向量记录出现在 2026-07-31。12 月 9 日的 inbox 也写过：上架页部分页签曾把这款挂在更早日期，当时不把它当成 12 月 8 日的新上架。这次要记的是 12 月 31 日页签上的全球部署行。北京页签这次可见的最新日期仍是 2026-12-30 的 Qwen-Audio-4 和 Qwen-Image-3.5，没有把这款向量模型再记成 12 月 31 日的北京新上架。

中文模型页写推理服务供应商是阿里云百炼，输入和输出都是文本。华北 2（北京）支持批量推理；新加坡、美国、德国、日本和中国香港的全球或国际部署不支持批量推理。最大输入长度和上下文长度都是 131072。北京：文本输入 0.5 元/百万 tokens，向量输入（Batch File）0.25 元/百万 tokens，RPM 24000，TPM 1,000,000。新加坡国际部署：0.525 元/百万 tokens，RPM 2000，TPM 1,000,000。新加坡全球部署及其他已列出的全球地域：0.5 元/百万 tokens。

英文模型页 Updated at 是 2026-12-31 02:02:12。新加坡国际部署 $0.07/百万 tokens，全球部署 $0.069/百万 tokens。北京价格写成 $0.069/百万 tokens，Batch 为 $0.035/百万 tokens。英文价格页 Updated at 是 2026-12-31 02:02:11，新加坡表同样是国际 $0.07、全球 $0.069。中文价格页北京表写 `qwen3.7-text-embedding` 输入 0.5 元/百万 Token，免费额度 100 万 Token，并注明 Batch 调用半价。中文价格页国际 0.525 元、全球 0.5 元，与模型页一致。

这次按创建时间查看 Hugging Face 的 Qwen 作者列表，最新仍是 2026-12-03 的 Qwen4-35B-A3B，没有这款向量模型仓库。OpenRouter Models API 这次没有这款。Qwen 博客 `qwen3.7-text-embedding` 页这次没有抽出正文。

猜测挂靠：已有向量模型扩到全球部署并给出分区单价，在 F。这是供应商公开供给和价格，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2027-01-01：新建，status=open。
