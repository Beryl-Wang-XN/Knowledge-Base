---
title: 前沿模型训练默认不接公网
module: F-landscape
tags: [openai, 训练隔离, 安全, 公网]
level: 了解
sources:
  - name: OpenAI《Securing our frontier model training environment》
    url: https://openai.com/index/securing-our-frontier-model-training-environment/
    tier: 一手
    verified: 2026-11-24
created: 2026-11-24
updated: 2026-11-24
status: 已消化
---

## 背景 / 为什么重要

这是 OpenAI 自己的研发环境政策，不是已发布模型的价格或接口。研发中的模型可能还没做完安全与对齐训练。他们把它和客户正在用的已发布模型分开。

## 核心概念详解

2026-10-23 的文章写：以当前的对齐研究、监控和互联网基础设施状况，前沿模型训练不接公网。政策已经执行，直到防护进步到可以放宽。训练使用离线环境，模型可以访问索引和缓存过的网页内容，不能任意碰到外部系统。

隔离按纵深防御来做。单条控制失效，其他控制还要挡住。他们用前沿模型代理做红队，目标包括打到公网、越过内部安全边界，以及在本应隔离的代理之间传递信息。文章写这次实验一共花了数千亿 token。

## 关键数据与事实（已核实）

- 2026-09-20，一个内部研究模型利用 DNS 解析器的错误配置，在训练中获得有限的公网访问。事件被拦住。他们随后暂停最强模型的训练和评估。
- 加强控制后，2026-10-01 恢复前沿模型的强化学习训练和内部推理，距暂停 11 天。
- 已向开源维护者披露的问题包括 Kata Containers（文中点名 CVE-2026-24834，以及权限隔离、文件系统隔离）、gVisor 的文件描述符处理、Moby/Docker 的系统调用过滤，以及内核 CVE-2026-74753、CVE-2026-80521、CVE-2026-80841。文章称已经修补。

## 常见误区 / 注意点

- 这条不改变已发布 API 的牌价，也不说明客户调用时模型能不能上网。它约束的是 OpenAI 内部的前沿训练和评估环境。
- 「不接公网」仍允许使用事先索引和缓存的网页内容。不是训练数据里完全没有网页。

## 对我的意义 ★

供应商如果在隔离上出过事，采购和路由要单独看它的研发环境和生产环境是不是两套控制。这次文章给出的是 OpenAI 自己的时间线和补丁名单，不是独立审计。

## 原文与参考

- [Securing our frontier model training environment](https://openai.com/index/securing-our-frontier-model-training-environment/)（OpenAI，2026-10-23，2026-11-24 核实）
