---
title: 决策模型与生成式模型的结构差别
module: A-model
tags: [决策模型, 生成式, jev, decisions-api, 采样]
level: 核心
sources:
  - name: TypeSafe《Introducing System One Models & Jev》
    url: https://typesafe.ai/blog/introducing-system-one-models-and-jev
    tier: 一手
    verified: 2026-11-24
  - name: OpenAI《Build more responsive apps with the Decisions API》
    url: https://openai.com/index/decisions-api/
    tier: 一手
    verified: 2026-11-24
  - name: OpenAI Decisions API 开发指南
    url: https://developers.openai.com/api/docs/guides/decisions
    tier: 一手
    verified: 2026-11-24
created: 2026-11-24
updated: 2026-11-24
status: 已消化
---

## 背景 / 为什么重要

结构差别不在名字，在依赖关系放在哪。生成式模型把一句话拆成一串条件概率：第 t 个 token 的分布依赖已经写出来的前 t−1 个。下一步必须等上一步，所以 Decode 一步只能新增 1 个 token，成本和延迟随写出来的长度涨。分类、路由、打分如果也走这条路，模型得先把标签写成字，程序再解析，账单按输出 token 付。

决策接口把这段依赖收掉。答案空间在请求前写死，交回来的是概率、选项或分数。Jev 公开说这些结果一次并行打出。Decisions API 公开的是同一类接口，但没有公开采样器。参数量和网络图两边都没有给。

## 核心概念详解

生成式模型的采样是顺序的。TypeSafe 2026-09-15 的对照表写：现有 LLM 一个 token 一个 token生成，后一个条件于前一个；输出是字符串，给软件用还得解析和校验，而且可能写出类型对不上的值。这和本库已有的 Decode 是同一件事的两面。Prefill 可以把整段输入并行算完；一开始往外写，每一步只处理 1 个新 token，还要把全部权重和已经留下的 KV Cache 再读一遍。字符串有多长，这条链就有多长。用它做三分类，模型仍然可能先写理由再写标签，长度事先不知道。

Jev 换的是这条链，不是把字符串截短。同一张表把采样写成 Parallel：一次查询给出全部输出，并称这种采样对硬件更合适。博文的对照演示写得更直：Jev 并行打出全部概率，而不是按 token 自回归生成。输出和结构事先规定，所以他们说类型错误在数学上不会发生；图上的 0% 不是跑出来的实测，是模式匹配被保证之后填上去的。每次输出带校准过的概率和置信度。选择基数上限是 255。再高时结构就变了：先把选项独立打分，再做一次显式选择。Wiki 寻路那个演示里，他们自己把变慢归因于这第二段。

训练目标也换了名字。表上把 RLHF / RLVR 对照成他们命名的 Reinforcement Learning for Calibrated Decisions（RLCD）：优化的是校准过的概率，不是人更喜欢的长回答，也不是可程序验证的长文本。损失、网络图和「是不是一个更小的 LLM」的答案，这篇没有展开。新模型结构只被宣称，没有被画出来。

Decisions API 公开的是槽位，不是采样器。2026-10-22 一般可用，底座写明是 **GPT-6 Luna**。一份 input 上可以挂多个问题。问题有三种：

- predicate：一个 0 到 1 的概率，表示条件成立的估计。
- choice：无序类别上的概率分布，再加一个单独的 confidence。
- score：有序等级上的分布。分数是等级下标的概率加权平均，所以可以落在两档之间。指南里的例子是 0.1、0.7、0.2 合成 1.1。

多个问题共享同一份 input。提示缓存的可复用前缀是这份 input，问题内容不在前缀里，而且前缀至少要 1024 token 才缓存。这是生成式模型已经在用的前缀缓存形状。指南写 output token 不计费。它没有写 Luna 内部改成了和 Jev 一样的并行采样。缓存前缀、按 input 计费，一个仍在内部逐 token 解码的模型也可以做成这样的账单。

所以能对齐的是接口：答案空间事先写死，结果是分布，程序直接读，不必再解析一段话。不能对齐的是计算图。只有 Jev 写了「一次查询、并行、不再按 token 自回归」。Decisions API 写的是 GPT-6 Luna 上的有界问题。两边肚子里是不是同一类网络，没有一手说明。

## 关键机制 / 原理

1. **依赖在前一个 token 上，成本就随长度涨。** 生成式模型不能先写第 50 个 token。Decode 因此串行，输出单价通常高于输入。决策接口如果真的一次打出全部槽位，长度这条链就断了，账单可以只看 input。
2. **答案空间在请求之前就定好。** Jev 由接入方写问题和可选项。Decisions 由开发者写问题名和允许的答案，终端用户只提供要判断的内容。模型写不出选项表以外的字。
3. **基数是结构，不是文案。** Jev 写明 255 以内可以一次选择。超过之后改成两段：独立打分，再显式选择。选项表一大，它自己的「一次并行」就不成立。
4. **工作流图和模型图不是一张图。** TypeSafe 的评测假定外面已经有一张写好的计算图，模型只是图上的节点，返回概率给代码分支。多个独立小问题叠在一张图里，不等于模型内部有一张公开的网络图。
5. **谁决定要不要调用。** function calling 是聊天模型自己请求工具。Jev 和 Decisions 都是程序先决定这里要做一个有界判断。指南写 Decisions 只返回结果，选中的动作由应用执行。
6. **训练目标只看到对照，没看到算法。** RLCD 对照的是「校准过的概率」，不是更讨喜的长回答。算法没有给。

## 关键数据与事实（已核实）

- Jev 公布牌价：input $0.042 / 百万 token，output 不加 token 费。他们写现在还不能证明这个价格没有补贴。端到端 70–500 毫秒、40–200 倍，是他们自己的口径。
- Jev 的选择基数上限 255。参数量、上下文、网络图：没有准确数据。
- Decisions API：GPT-6 Luna；predicate / choice / score；每百万 input $0.10，缓存 input $0.01，不收 output token 费。可缓存前缀是共享的 input，问题不在前缀里，前缀至少 1024 token。缓存写入的美元单价指南只写「与 GPT-6 Luna 的标准缓存写入价相同」，数字这次没有单列，仍没有准确数据。
- 「最多比 Responses API 快 10 倍」是 OpenAI 的说法，不是本库复现。

## 分类 / 对比

| | 生成式聊天模型 | Jev | Decisions API |
|---|---|---|---|
| 依赖放在哪 | 下一个 token 条件于已经写出的 token | 博文写一次查询打出全部槽位，不再按 token 自回归 | 没有写 |
| 输出 | 长度不固定的字符串，用之前要解析 | 事先定好类型的概率；类型错误他们说在数学上不会发生 | predicate 一个概率；choice / score 一组分布。score 是等级下标的加权平均 |
| 基数一大时 | 字符串可以继续写 | 超过 255 改成先独立打分，再显式选择 | 指南没有写上限 |
| 公开的底座 | 各家聊天模型 | 自称新结构，无图。RLCD 只看到名字 | GPT-6 Luna。问题不进可缓存前缀 |
| output token 费 | 通常另计，因为 Decode 随长度走 | 不加 | 不加。不能由此反推内部没有逐 token |

## 常见误区 / 注意点

- **误区一：两家都叫决策，就是同一种网络。** 只有 Jev 写了并行采样，并明确对照「按 token 自回归」。Decisions API 写的是 GPT-6 Luna 上的有界接口。
- **误区二：不收 output token 费，就证明内部没有逐 token 生成。** 账单可以藏掉输出 token。没有采样器说明时，不能从价格反推计算图。
- **误区三：并行就是把 batch 开大。** 这里的并行指一次查询里的各个输出不再互相等待。它不是连续批处理那种请求换入换出，也不是同一条 prompt 抽多条字符串。
- **误区四：用决策接口替代开放写作。** 答案空间事先写死。开放写作、写代码、开放问答仍是生成式模型的事。基数超过 Jev 的 255 时，连它自己都不再是一次打完。

## 对我的意义 ★

1. 报价先问依赖在哪。生成式的输出价对应 Decode 那条串行链。决策接口如果真是一次打出全部槽位，就按 input 和固定的头来估，不必为一段解释付钱。只看到「output 免费」时，成本模型仍可能是 Decode。
2. 选型拆成三句：结果能不能直接进代码；厂商有没有写采样是并行的；选项个数会不会撞上 255 那种两段结构。只有第一句被两边的文档都回答了。第二句只有 Jev 写了。
3. 一张业务流程图上有很多小判断，那是工作流图。不要把它当成厂商公开了模型结构。
4. 不把 Jev 的 40–200 倍或 Decisions 的 10 倍写进自己的 SLA。那是他们的评测。我方售价、成本和两边的网络参数都没有准确数据。

## 原文与参考

- [Introducing System One Models & Jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev)（TypeSafe，2026-09-15，2026-11-24 重开）
- [Build more responsive apps with the Decisions API](https://openai.com/index/decisions-api/)（OpenAI，2026-10-22，2026-11-24 重开）
- [Decisions API 开发指南](https://developers.openai.com/api/docs/guides/decisions)（OpenAI，2026-11-24 核实）
