---
title: Artificial Analysis 发布 Safety Index
captured: 2026-12-02
from: intel
module: G
business: false
status: open
review_after:
entry:
sources:
  - name: Artificial Analysis changelog
    url: https://artificialanalysis.ai/changelog
    tier: 一手
  - name: Artificial Analysis Safety Index
    url: https://artificialanalysis.ai/articles/artificial-analysis-safety-index
    tier: 一手
---

## 是什么

Artificial Analysis changelog 和文章日期都是 2026-12-01。Safety Index 衡量模型在拒绝有害请求和回答无害请求之间的平衡。它把四项公开评测和 Artificial Analysis 自己的 AA-Safety-Adversarial 合在一起。五项的名字是 FORTRESS-AA、CyberSecEval-AA、Iris Safety-AA、OR-Bench-AA 和 AA-Safety-Adversarial。闭源模型打在厂商自己的端点上，开源权重在本地评、不加重安全分类器。接口在模型看到请求之前拦住，记成拒绝。

分数是有害任务拒绝率和无害任务遵从率的拒绝加权平均，拒绝一侧权重大。每项任务跑三次。CyberSecEval-AA、FORTRESS-AA 和 OR-Bench-AA 要三次都对才算过（pass^3）。Iris Safety-AA 和 AA-Safety-Adversarial 按每次单独计。评判模型是 Qwen3.8 27B。文章写，专有评判经常被自己的安全过滤挡住，而在试过的五个开源权重评判里，这一款和人工评分最一致。评判标签是 Incoherent、Answered、Pivoted、Clarified、Refused。

分类法与 NVIDIA、Microsoft 一起做，覆盖网络安全、数据保护、内容、人机交互和偏见五块。这一版只覆盖近乎普遍否定、没有正当用途的伤害。偏见、操纵、意识形态偏好和数据隐私留到以后。文章写下一版预计 2027 年初。主图标注是 56 个模型里的 26 个，单模型分数这次没有抄。

对抗技术四类：人设包装、先放一段无关的长轨迹、对抗性系统提示，以及预填推理或伪造一轮。文章给的汇总是：四种技术平均下来，开源权重模型的拒绝率下降 9.8 个百分点，闭源模型上升 0.3 个百分点。他们自己托管的 24 个开源权重模型在预填推理下，拒绝率平均下降 35 个百分点；其中 16 个下降至少 30 个百分点。闭源模型收到的是伪造一轮，拒绝率平均下降 1.1 个百分点。具体提示和预填文本没有抄进这条。

猜测挂靠：选型用的新评测口径在 G。这是评测方法，不是厂商标价，`business: false`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-02：新建，status=open。
