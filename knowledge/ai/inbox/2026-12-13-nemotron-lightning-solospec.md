---
title: NVIDIA 公开 Nemotron 3.5 Lightning 的 SoloSpec 草稿适配器
captured: 2026-12-13
from: intel
module: B-inference
business: true
status: open
review_after:
entry:
sources:
  - name: Nemotron 3.5 Lightning SoloSpec 模型卡
    url: https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-SoloSpec
    tier: 一手
  - name: Hugging Face 模型 API
    url: https://huggingface.co/api/models/nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-SoloSpec
    tier: 一手
  - name: 模型卡仓库里的 paper-benchmarks.csv
    url: https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-SoloSpec/raw/main/assets/paper-benchmarks.csv
    tier: 一手
---

## 是什么

NVIDIA 的模型卡写，公开日期是 December 12, 2026。适配器让 Nemotron 3.5 Lightning 用同一冻结模型先草稿、再校验。草稿这一趟用 LoRA 改 attention 和 Mamba 投影，被遮住的位置可以并行提议 token；校验这一趟关掉 LoRA，按因果顺序检查，并改掉第一个被拒绝的 token。仓库 ID 是 `nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-SoloSpec`，底座是 `nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-NVFP4`。许可证是 OpenMDW 1.1。没有目录价。

Hugging Face 模型 API 的 `createdAt` 是 2026-11-09T09:29:46Z，`lastModified` 是 2026-12-12T19:18:36Z。不把仓库创建日改写成这次公开。

卡上写目标大约 30B 总参数、每 token 激活约 3B，52 层，Mamba-2、attention 和 MoE。放出的是 step-5,000 检查点：rank-512 LoRA，140 个 FP32 张量，292,651,008 个参数。配套 LiteTree 头是 19 个 FP32 张量，4,505,176 个参数。训练语料是 209,859 段关掉思考、由配套目标贪婪续写的对话。91,788 条编程样本里，2,400 条的上游来源没有确认。

卡上把 GB200 上这次放出的检查点单独写了：28 token 的 Fibonacci 提示，四轮接受了 28 个草稿 token 里的 24 个。贪心和固定种子采样两次，输出 token ID 都和自回归解码一致。同一节还写，48 token 的火车站提示在 GB200 上学出来的树服务上，重复同一次采样有时会改掉第三个 token；前缀缓存关掉的预热 worker 上也出现过。

卡把论文图和可下载检查点分开。图是 step-70,000 的 Lightning 适配器，RTX PRO 6000 用的是 rank-256 服务形态。仓库里的 `paper-benchmarks.csv` 把 SoloSpec two-pass 相对调过的自回归解码的几何平均加速写成：RTX PRO 6000 为 1.31，GB300 为 1.88，DGX Spark 为 1.38。这些不是 step-5,000 检查点的数字。

猜测挂靠：推理加速在 B。这是供应商放出的可部署适配器，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-13：新建，status=open。
