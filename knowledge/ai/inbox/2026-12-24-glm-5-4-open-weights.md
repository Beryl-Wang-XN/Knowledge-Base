---
title: 智谱在 Hugging Face 公开 GLM-5.4 权重，许可证对年收入超过 10 亿美元的 MaaS 要求安全审查
captured: 2026-12-24
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: Hugging Face zai-org/GLM-5.4
    url: https://huggingface.co/zai-org/GLM-5.4
    tier: 一手
  - name: Hugging Face GLM-5.4 LICENSE
    url: https://huggingface.co/zai-org/GLM-5.4/blob/main/LICENSE
    tier: 一手
  - name: Hugging Face GLM-5.4 提交记录
    url: https://huggingface.co/zai-org/GLM-5.4/commits/main
    tier: 一手
  - name: Hugging Face zai-org/GLM-5.4-BF16
    url: https://huggingface.co/zai-org/GLM-5.4-BF16
    tier: 一手
  - name: 智谱 GLM-5.4 博客
    url: https://z.ai/blog/glm-5.4
    tier: 一手
  - name: 智谱发布记录
    url: https://docs.bigmodel.cn/cn/update/new-releases
    tier: 一手
  - name: Z.AI 定价页
    url: https://docs.z.ai/guides/overview/pricing
    tier: 一手
  - name: vLLM GLM-5.4 recipe
    url: https://recipes.vllm.ai/zai-org/GLM-5.4
    tier: 一手
  - name: SGLang GLM-5.4 cookbook
    url: https://cookbook.sglang.io/autoregressive/GLM/GLM-5.4
    tier: 一手
  - name: Artificial Analysis 模型页
    url: https://artificialanalysis.ai/models/glm-5-4
    tier: 一手
  - name: OpenRouter GLM 5.4
    url: https://openrouter.ai/z-ai/glm-5.4
    tier: 一手
---

## 是什么

Hugging Face 上 `zai-org/GLM-5.4` 现在公开、未设 gated。API 的 `createdAt` 是 2026-12-01T12:44:53.000Z，`lastModified` 是 2026-12-23T15:32:13.000Z。公开提交记录只有两条，都在 Dec 23：Initial commit 的时间是 2026-12-23T11:21:22.000Z，Update LICENSE 是 2026-12-23T15:32:13.000Z。`zai-org/GLM-5.4-BF16` 的 Initial commit 是 2026-12-23T11:21:19.000Z，LICENSE 更新是 2026-12-23T15:32:49.000Z。两边 `gated` 都是 false。集合页标题是 Toward Generalized Coding with Our First Loop Transformer。

默认仓库的模型卡把规模写成 754B params，标签有 `mxfp8` 和 `license:other`。API 里 safetensors 合计 753,985,860,610，`usedStorage` 是 780,272,037,940 字节。BF16 仓库同样写 754B，safetensors 合计也是 753,985,860,610，`usedStorage` 是 1,508,000,378,526 字节。模型卡没有基准分数表，也没有单独写激活参数。介绍仍是第一款 Loop Transformer 旗舰，智能水平可比 2T–3T 参数模型。部署名单有 SGLang、vLLM、TokenSpeed 和 Transformers。

打开的 `config.json` 写 `architectures` 为 `GlmLoopForConditionalGeneration`，`model_type` 为 `glm_loop`。文本侧 `num_hidden_layers` 78，`loop_prelude_layers` 26，`loop_layers` 28，`loop_coda_layers` 24，`loop_cycles` 2，`loop_swa_window` 128，`max_position_embeddings` 1,048,576。MoE 是 `n_routed_experts` 256、`num_experts_per_tok` 8、`n_shared_experts` 1。视觉塔 `depth` 24。默认量化 `quant_method` 是 `mxfp8`。

LICENSE 标题是 GLM-5.4 License。允许使用、复制、修改、分发、部署和微调。若被许可方或其关联方做 Model as a Service，且任意连续 12 个月合计收入超过 10 亿美元，商业使用前须通过 Z.AI 的安全审查。终端产品和单纯转发他人托管模型不在这条里。中英文条款都写 10 亿美元。二手稿把门槛写成 10 亿美元或 100 亿美元，以这份 LICENSE 原文为准。

智谱博客日期仍是 2026-11-23，文末仍写权重将在安全加固后开源，这次没有改成已发布。智谱发布记录最新一节仍是 2026-12-02 的 API 上线。Z.AI 英文发布记录最新仍是 2026-08-26。11 月 24 日和 12 月 3 日的 inbox 已记过发布和 API，这一条只记权重公开和许可证。Z.AI 定价页 GLM-5.4 仍是输入 $1.4、缓存输入 $0.26、输出 $4.4，每百万 token，缓存存储限时免费。没有因为开源改目录价。

vLLM recipe 写 754B（含视觉编码器和 MTP）、约 32B 激活、1M 上下文，默认 4× GB300、MXFP8，并写目前没有正式 vLLM 版本支持 GLM-5.4，要用 `vllm/vllm-openai:glm54` 镜像。vLLM Releases 页首正式版仍是 12 月 8 日的 v0.35.0。SGLang cookbook 把规模写成约 744B 目标参数、含 MTP 约 754B，物理激活约 42B。Artificial Analysis 模型页现在标 Open weights model，License 写成 GLM-5.4 License，总参数 754B，激活参数 40B，Intelligence Index 仍是 37。激活参数三处不一致，不合成一个数。OpenRouter 上 GLM 5.4 的 Released 仍是 Dec 2, 2026，没有因为这次开源改发布日。Z.ai 自家行仍是 $1.40 / $4.40 / 缓存 $0.26。

猜测挂靠：模型身份、权重和许可证在 G。这是友商旗舰开源和 MaaS 许可门槛，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-24：新建，status=open。
