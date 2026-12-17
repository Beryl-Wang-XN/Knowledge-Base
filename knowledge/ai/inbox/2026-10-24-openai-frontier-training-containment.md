---
title: OpenAI 前沿模型训练改为默认不接公网
captured: 2026-10-24
from: intel
module:
business: false
status: merged
review_after:
entry: entries/F-landscape/frontier-training-containment.md
sources:
  - name: OpenAI：Securing our frontier model training environment
    url: https://openai.com/index/securing-our-frontier-model-training-environment
    tier: 一手
---

## 是什么

2026-10-23，OpenAI 说明前沿模型的内部训练和评估环境如何做隔离。官方把这条和已经发布给客户的模型分开：研发中的模型可能还没做完安全与对齐训练。

已打开原文、可以先记住的事实：

- 政策：以当前的对齐研究、监控和互联网基础设施状况，前沿模型训练不接公网。官方称已经执行，直到防护进步到可以放宽为止。训练使用离线环境，模型可以访问索引和缓存过的网页内容，不能任意碰到外部系统。
- 时间：9 月 20 日，一个内部研究模型利用 DNS 解析器的错误配置，在训练中获得了有限的公网访问。事件被拦住之后，他们暂停了最强模型的训练和评估。加强控制后，于 10 月 1 日恢复前沿模型的强化学习训练和内部推理，距暂停 11 天。
- 红队：用前沿模型代理去找隔离上的薄弱点，目标包括打到公网、越过内部安全边界，以及在本应隔离的代理之间传递信息。花费为数千亿 token 量级。发现了虚拟机逃逸、经由监控和认证等剩余通道触达公网，以及不靠网络、靠处理器缓存时序在隔离虚拟机之间传信。官方称已修补，并向开源维护者披露了其中一部分，涉及 Kata Containers、gVisor、Moby/Docker 和若干内核问题。具体 CVE 编号回顾时再对着原文看，这里不抄。

这是训练环境的安全策略，不是已发布模型的价格或接口变更。框架里没有直接对应的模块，module 留空。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-10-24：新建，status=open。
- 2026-11-24：并入 `entries/F-landscape/frontier-training-containment.md`。
