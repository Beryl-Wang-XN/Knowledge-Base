---
title: TÜBİTAK 开放 Bilge 家族，Hugging Face 上有 Bilge-9B-base
captured: 2026-12-12
from: intel
module: G
business: true
status: open
review_after:
entry:
sources:
  - name: Bilim ve Teknik
    url: https://bilimteknik.tubitak.gov.tr/turkiyenin-buyuk-dil-modeli-tubitak-bilge-genel-kullanima-aciliyor/
    tier: 一手
  - name: Bilge-9B-base 模型卡
    url: https://huggingface.co/BILGEM-AI/Bilge-9B-base
    tier: 一手
---

## 是什么

TÜBİTAK 的 Bilim ve Teknik 写，Bilge 大语言模型家族由 TÜBİTAK BİLGEM 开发，于 2026 年 12 月 11 日 12:00 对公众开放。模型卡 `BILGEM-AI/Bilge-9B-base` 写，这是用土耳其语、英语、数学和代码数据从零训练的基座模型。它续写文本，不按对话指令回答，也没有 chat template。模型卡标成 9B、BF16。卡上的自测平均分是 59.29：ARC Challenge TR 54.35，GSM8K TR 51.48，HellaSwag TR 58.40，PIQA TR 72.91。许可证标识是 `bilge-community-1.0`，正文写它包含 Apache License 2.0 和附加条款。模型卡没有写发布日期。

同一作者名下还有 embedding 和 translate 仓库，模型卡这次没打开，参数不写在这里。没有 API 目录价。

猜测挂靠：模型档案在 G。这是新的开源权重，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-12：新建，status=open。
