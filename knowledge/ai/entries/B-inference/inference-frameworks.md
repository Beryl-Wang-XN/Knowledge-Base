---
title: 主流推理框架对比（vLLM / SGLang / TensorRT-LLM）
module: B-inference
tags: [vllm, sglang, tensorrt-llm, 推理框架, 选型]
level: 核心
sources:
  - name: vLLM 官方文档
    url: https://docs.vllm.ai/en/latest/
    tier: 一手
    verified: 2026-08-31
  - name: SGLang 官方文档（LMSYS）
    url: https://docs.sglang.ai/
    tier: 一手
    verified: 2026-08-31
  - name: TensorRT-LLM 官方文档（NVIDIA）
    url: https://nvidia.github.io/TensorRT-LLM/
    tier: 一手
    verified: 2026-08-31
  - name: DeepInfer README 与部署问答
    url: https://github.com/deepseek-ai/DeepInfer
    tier: 一手
    verified: 2026-10-22
  - name: LMSYS《Announcing the SGLang AWS Trainium Plugin Beta》
    url: https://www.lmsys.org/blog/2026-10-22-sglang-trainium-beta/
    tier: 一手
    verified: 2026-11-05
  - name: vLLM 稳定版文档首页
    url: https://docs.vllm.ai/en/stable/
    tier: 一手
    verified: 2026-11-30
  - name: vLLM《Reinforcement Learning from Human Feedback》
    url: https://docs.vllm.ai/en/stable/training/rlhf/
    tier: 一手
    verified: 2026-11-30
  - name: SGLang 文档首页
    url: https://docs.sglang.ai/
    tier: 一手
    verified: 2026-11-30
  - name: TensorRT-LLM Overview
    url: https://nvidia.github.io/TensorRT-LLM/overview.html
    tier: 一手
    verified: 2026-11-30
created: 2026-08-31
updated: 2026-11-30
status: 已消化
---

## 背景 / 为什么重要

同一个模型 checkpoint，放进不同推理引擎，吞吐、延迟、显存利用率、硬件兼容性可能差很多。推理引擎决定了"模型能力如何转化为实际的服务性能和成本"，是自建推理服务时最关键的技术选型之一，直接影响每 token 成本。理解三大主流引擎的定位与能力边界，是我评估自建方案、也是判断供应商成本竞争力的基础。

## 核心概念详解（均据官方文档，2026-08-31 核实）

### vLLM
- 定位："让每个人都能进行简单、快速、低成本的 LLM 服务"。最初由 UC Berkeley Sky Computing Lab 开发，现为 2000+ 贡献者的开源社区项目。
- 招牌：**PagedAttention**（其发源地）。核心特性含 continuous batching、chunked prefill、prefix caching、PD 分离、投机解码（n-gram/EAGLE 等）。
- 硬件覆盖最广：NVIDIA/AMD GPU、x86/ARM/PowerPC CPU，及 TPU、Gaudi、昇腾、Apple Silicon 等插件。
- 支持 HuggingFace 上 **200+ 模型架构**，提供 OpenAI 兼容 API。

### SGLang
- 定位：面向**生产级部署**的推理框架，托管于非营利开源组织 **LMSYS**（Chatbot Arena/LMArena 的运营方）。
- 招牌：**RadixAttention**（前缀复用）+ 前缀缓存 + 多 GPU 并行，目标低延迟高吞吐。
- 生态：广泛支持 Llama/Qwen/DeepSeek，兼容 HuggingFace 和 OpenAI API；与主流 RL 框架集成（后训练场景）。
- 规模验证：官方称每天在全球 **超过 40 万块 GPU** 上生成数万亿 tokens。

### TensorRT-LLM
- 定位：NVIDIA 官方的 LLM 推理优化库，深度绑定 NVIDIA GPU。
- **重要架构变化**：官方文档明确 **TensorRT 后端已被移除，目前主要使用 PyTorch 后端**（旧项目需按迁移指南调整）——说明其从"纯编译式极致优化"转向更灵活的路线。
- 核心：In-flight Batching、Paged Attention、KV Cache 复用/卸载、FP8/INT4-AWQ 量化、张量/专家并行（含 Wide-EP）、投机解码（Eagle3/Medusa/MTP）等。
- 深度优化 Blackwell/Hopper 架构，提供 `trtllm-serve` 的 OpenAI 兼容 API。

## 关键机制 / 对比

```mermaid
flowchart TD
    Q{"选型决策"} --> A{"硬件限定 NVIDIA<br/>且要极致性能?"}
    A -->|是，能吃部署复杂度| TRT["TensorRT-LLM<br/>N卡极致性能"]
    A -->|否| B{"需要极致吞吐/<br/>Agent/结构化输出?"}
    B -->|是| SG["SGLang<br/>生产级·大规模"]
    B -->|否/通用起步| VL["vLLM<br/>通用首选·上手最快·硬件最广"]
```

| 维度 | vLLM | SGLang | TensorRT-LLM |
|------|------|--------|--------------|
| 归属 | 社区（起于 UC Berkeley） | LMSYS | NVIDIA 官方 |
| 招牌技术 | PagedAttention | RadixAttention | In-flight Batching + 深度 GPU 优化 |
| 硬件 | 最广（多种 GPU/CPU/NPU） | 多平台 | 仅 NVIDIA |
| 后端 | 多 | 多 | PyTorch 后端（TensorRT 后端已移除） |
| 定位直觉 | 通用首选、上手最快 | 生产级、大规模、Agent/结构化 | N 卡极致性能 |
| 共性 | 三者均支持连续批处理、Paged KV、量化、张量并行 | | |

## 关键数据与事实（已核实）

- TensorRT-LLM 官方性能亮点（其文档博客，2026-08-31 核实）：H100 相比 A100 **4.6× 性能提升**；H200 上 Llama2-13B 近 **12,000 tokens/sec**；XQA 内核让 Llama-70B 同延迟预算下吞吐 **2.4×**；INT4-AWQ 下 Llama-70B 相比 A100 快 **6.7×**。
- SGLang：每天 40 万+ GPU 生成数万亿 token（官方数据）。
- vLLM：支持 HuggingFace 200+ 模型架构。

> ⚠️ 鲜度提示：三者迭代极快（SGLang/TensorRT-LLM 官方博客均更新至 2026 年 8 月）。上表为官方文档定性描述；具体性能对比数字须以最新一手 benchmark 为准，不采信二手博客的绝对数值。

## 分类 / 对比（选型建议）

| 场景 | 推荐 | 理由 |
|------|------|------|
| 快速起步 / 多种硬件 / 模型广 | vLLM | 上手最快、生态最活、硬件覆盖最广 |
| 大规模生产 / Agent / 结构化输出 | SGLang | RadixAttention 前缀复用、生产验证规模大 |
| 全 NVIDIA 栈 / 追求极致低延迟 | TensorRT-LLM | 深度 GPU 优化，但绑定 N 卡、部署较复杂 |

## 常见误区 / 注意点

- **误区一**：以为 TensorRT-LLM 还是"纯 TensorRT 编译"。其官方已移除 TensorRT 后端、改用 PyTorch 后端，认知需更新。
- **误区二**：只看单一 benchmark 数字选型。性能随模型、batch、序列长度、硬件、版本剧烈变化，须以自己的目标负载实测为准。
- **注意**：三者能力在快速趋同（都在补前缀缓存、投机解码、PD 分离等），选型时更要看生态、硬件匹配和运维成本。

### DeepInfer（2026-10-22 核实）

[DeepInfer README](https://github.com/deepseek-ai/DeepInfer) 把这次开源写成 DeepSeek 大规模线上服务用的推理框架，许可证是 Apache 2.0。当前支持的模型是 **DeepSeek-V4.1-Flash**。硬件写的是 NVIDIA SM100 和华为昇腾 950。README 写明这次给的是离线推理和一批核心能力，**完整在线服务还缺三块，没有放出来**：KV cache 系统、视觉编码 / Prefill / Decode 分离（引擎里大部分相关功能已经实现）、以及 Prefill 和 Decode 两侧数据并行副本的负载均衡。

同仓库的 [部署问答](https://github.com/deepseek-ai/DeepInfer/blob/main/doc/inference_deployment_qa.md) 是 DeepSeek 自己的口径，不是第三方审计。里面写：单个集群每天服务 **155 万亿 token**，谷值定价下整体收入 **每 GPU 小时 38 美元**；设计目标包括多厂商加速卡、Prefill 用普通 8 卡机器、Decode 用 64–128 卡超节点，以及把 KV cache 保留 **超过 72 小时**。问答还写，实践里最小的高效部署单元大约是 **64 卡 Prefill 加 64 卡 Decode**。同批开源的 **deepseek-recipe** 负责 API 协议和 token 序列的转换，官方称处理逻辑与 DeepSeek API 对齐。

这和「把 DeepSeek 的线上引擎整套搬进现有服务」不是一回事。能拿来的是离线推理和已开源的引擎能力。KV cache 怎么管、请求怎么在副本之间均衡，官方写明还绑在他们自己的基础设施上。

## 三套引擎处在哪一层（2026-11-30 核实）

一次请求穿过四层。Agent 和工作流负责要做什么。引擎负责把 checkpoint 跑起来，并按 OpenAI 兼容的 HTTP 把结果交出去。卡负责算力和显存。模型权重是另一层，从 checkpoint 装进引擎。

2026-11-30 打开的现行文档把这三层写成：

- **vLLM 稳定版**写自己接 Hugging Face 模型，对外是 OpenAI 兼容的 API server，也能跑在 NVIDIA、AMD 和 x86 / ARM / PowerPC CPU 上。首页仍写支持 200 多种 Hugging Face 架构。
- **SGLang** 写兼容 Hugging Face 与 OpenAI API，并写自己已经和主要强化学习框架集成。每天超过 40 万块 GPU、数万亿 token 仍是官方口径。
- **TensorRT-LLM** 写自己加速的是 NVIDIA GPU 上的大语言模型，架构建在 PyTorch 上。权重可以从 Hugging Face、NeMo 或自定义 checkpoint 装入。`trtllm-serve` 仍是给 OpenAI 客户端用的服务入口。

后训练把引擎用在 rollout 这一步。vLLM 的 RLHF 文档写，一批开源强化学习库用 vLLM 做快速 rollout，名单按字母排列并写明并不穷尽，其中有 TRL、verl、OpenRLHF。训练进程和推理进程之间的权重同步另写在 Weight Transfer：多卡用 NCCL，同一张卡用 IPC。SGLang 首页只写「与主要强化学习框架集成」，没有在首页点名清单。已经在 2026-11-05 核实过的例子仍有效：Trainium3 上由 SGLang 出 rollout，Miles 用 Megatron 在单台 H200 上做 GRPO。

PagedAttention、RadixAttention、in-flight batching 各是各家文档里的机制名。上面 8 月 31 日的性能数字仍停在当天核实的文档，overview 正文今天没有再给出那组 H100 / H200 倍数，不把它们改记成 11 月 30 日的新测量。

### SGLang 上 AWS Trainium（2026-11-05 核实）

[LMSYS 2026-10-22 的博文](https://www.lmsys.org/blog/2026-10-22-sglang-trainium-beta/)宣布 SGLang 的 AWS Trainium 插件进入 beta，建在 AWS 的 PyTorch 后端 TorchNeuron 上。beta 覆盖 Trainium2 和 Trainium3 的两类负载：LLM 推理服务，以及后训练时的 RL rollout。

首批模型是 Qwen3 稠密、Qwen3-MoE-30B-A3B、DeepSeek-V2-Lite、GLM-4，以及 GLM-5.2 / 5.3。写出的特性是数据并行、张量并行、专家并行、Radix Cache、BF16 / FP8 和异步调度。文中的异构 RL 例子是：SGLang 在 Trainium3 上为 Qwen3-MoE-30B-A3B 生成 rollout，Miles 用 Megatron 在单台 H200 上训练 GRPO 策略。博文没有给吞吐或单价。beta 目前只对少量团队开放，需要申请。更广的可用时间写成今年稍后。

## 对我的意义 ★

- 推理引擎"决定吞吐、延迟、显存利用率、硬件兼容性"——**同一模型换引擎，成本和性能可能差很多**。这是自建推理服务最关键的技术选型之一，直接影响每 token 成本。
- 评估 DeepSeek 自建时，先问开源包里有没有 KV cache 和负载均衡。2026-10-22 的官方 README 写明这两块还没完整开源。155 万亿 token / 天和每 GPU 小时 38 美元是他们自己的线上口径，不能当成我方能复现的收益。
- 三者定位清晰：通用/快速起步→vLLM；生产级大规模/Agent→SGLang；NVIDIA 卡极致性能→TensorRT-LLM。理解它们，能让我在和技术团队讨论选型时有判断力，也能评估供应商用的方案及其成本竞争力。
- **TensorRT-LLM 转向 PyTorch 后端**是重要信号（灵活性 vs 极致性能的路线调整），选型认知需持续更新。
- SGLang 由 LMSYS（LMArena 运营方）主导，值得关注——它同时连接着"推理引擎"和"权威评测"两个我们关心的领域。
- 2026-10-22 的 Trainium beta 把 rollout 和训练拆到不同硬件上：Trainium3 生成，单台 H200 训练。吞吐和相对 GPU 的价差这篇没有给，不能写进成本模型。要看的是 SGLang 的接口能不能让同一套服务在 GPU 和 Trainium 之间搬。
- 报价和排障先问请求停在哪一层。Agent 看到的是 OpenAI 兼容接口。引擎决定 KV、批处理和权重怎么放上卡。卡和 checkpoint 换一家，接口可以不变，成本和能跑的模型会变。强化学习要另算 rollout 用的是哪套引擎、新权重怎么同步回去。

## 原文与参考

- [vLLM 文档](https://docs.vllm.ai/en/latest/)、[SGLang 文档](https://docs.sglang.ai/)、[TensorRT-LLM 文档](https://nvidia.github.io/TensorRT-LLM/)。
- 关键术语对照：Inference Engine（推理引擎）、PagedAttention、RadixAttention、In-flight Batching（飞行中批处理）、Tensor/Expert Parallelism（张量/专家并行）、PD Disaggregation（PD 分离）。
