---
title: Sand AI 公开 MAGI-2 权重，许可禁止未授权商用
captured: 2026-12-29
from: intel
module: F
business: true
status: open
review_after:
entry:
sources:
  - name: Hugging Face sand-ai/MAGI-2
    url: https://huggingface.co/sand-ai/MAGI-2
    tier: 一手
  - name: Hugging Face sand-ai/MAGI-2 API
    url: https://huggingface.co/api/models/sand-ai/MAGI-2
    tier: 一手
  - name: Hugging Face sand-ai/MAGI-2 提交记录
    url: https://huggingface.co/sand-ai/MAGI-2/commits/main
    tier: 一手
  - name: MAGI Model Community License
    url: https://huggingface.co/sand-ai/MAGI-2/blob/main/LICENSE
    tier: 一手
  - name: Hugging Face sand-ai/MAGI-2-TurboVAED API
    url: https://huggingface.co/api/models/sand-ai/MAGI-2-TurboVAED
    tier: 一手
  - name: GitHub SandAI-org/MAGI-2
    url: https://api.github.com/repos/SandAI-org/MAGI-2
    tier: 一手
  - name: Sand AI MAGI-2 博客
    url: https://sand.ai/blog/magi-2/
    tier: 一手
---

## 是什么

Hugging Face 仓库 `sand-ai/MAGI-2` 现在公开、未设 gated。API 的 `createdAt` 是 2026-12-20T10:55:29.000Z，`lastModified` 是 2026-12-28T15:57:01.000Z。提交记录只有一条，标题是 MAGI-2 model weights，页面写 Dec 28。safetensors 合计 482,259,460,480，其中 BF16 481,975,861,248、F32 283,599,232；`usedStorage` 是 965,086,216,848 字节。模型卡写 482B 总参数、每 token 约 27B 激活，40 层、隐层 6144；第 2 到第 37 层是 MoE，每头 256 个专家、每 token 激活 8 个。输出写成 540p 或 720p，25 或 12.5 fps，立体声 44.1 kHz。采样 16 步，不用 classifier-free guidance。精度 bf16。推理写成需要 8 张各约 240 GB 显存的 GPU。

配套视频解码器 `sand-ai/MAGI-2-TurboVAED` 的 `createdAt` 是 2026-12-25T10:01:21.000Z，`lastModified` 是 2026-12-28T15:57:03.000Z。safetensors 合计 107,122,892，`usedStorage` 是 428,501,176 字节。模型卡把这份解码器写成约 0.4 GB。

LICENSE 标题是 MAGI Model Community License Agreement v1.0，Release Date 写成 December 29, 2026。非商用可下载、运行、修改和分发。商用需要另行书面许可，营利组织的内部评估也算商用。未经书面许可，不得用 MAGI-2 及其输出训练、微调或蒸馏其他模型。

GitHub 仓库 `SandAI-org/MAGI-2` 的 `created_at` 是 2026-12-28T14:07:39Z，`pushed_at` 是 2026-12-28T14:07:54Z。说明写成 MAGI-2 的推理代码，覆盖 T2V、I2V、R2V。Sand AI 研究列表最新一篇仍是 November 24, 2026 的 MAGI-2 发布稿，当时写开源权重和技术报告随后放出。这篇 11 月稿写约 480B 总参数、约 28B 激活，并写 1080p、最长 30 秒。模型卡这次写 482B、约 27B 激活，输出 540p 或 720p。两处数字不合成。11 月发布日本身不补记。

猜测挂靠：视频生成模型的开源权重和商用限制，在 F。这是供应商公开供给，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-29：新建，status=open。
