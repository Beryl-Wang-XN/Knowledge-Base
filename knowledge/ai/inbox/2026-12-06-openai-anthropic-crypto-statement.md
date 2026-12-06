---
title: OpenAI 与 Anthropic 称未发布模型发现既有密码学弱点，并把自有系统迁移提前到 2027 年上半年
captured: 2026-12-06
from: intel
module: F
business: true
status: open
review_after:
entry:
sources:
  - name: OpenAI 新闻室联合声明
    url: https://openai.com/index/joint-statement-recent-advances-cryptography/
    tier: 一手
  - name: Anthropic 新闻室联合声明
    url: https://www.anthropic.com/news/joint-statement-cryptography
    tier: 一手
---

## 是什么

OpenAI 新闻室和 Anthropic 新闻室都有一篇日期是 December 5, 2026 / Dec 5, 2026 的联合声明。两家写，近几个月在测试未发布模型时，研究人员分别发现了保护互联网的一部分密码学里的弱点。弱点在底层数学里，而且一直存在。这些发现不影响 NIST 的后量子标准，也不是对公众的即时威胁。

两家写，已经把这些弱点报告给美国政府，并就披露什么、何时披露保持磋商。政府在 12 月 2 日的公告里提到了这些发现。政府那篇公告这次没有另开。声明支持加快迁到后量子密码学，并写这些弱点和 Anthropic 近期关于格密码的论文无关。那批论文这次没有并进来。

两家写，正在把自有系统的迁移从数年之后提前到 2027 年上半年，关键系统更早完成。他们不公布方法和确切的发现时间线，并收紧了最强模型周围的安全。两家还在加强对商用模型和内部模型的防护，避免这些模型帮助开发针对广泛使用的密码学的新攻击。声明没有模型 ID，也没有标价。

12 月 2 日那篇由多家公司联署、支持政府后量子迁移号召的声明是另一篇，不并进这一条。

猜测挂靠：两家厂商对未发布模型和商用模型的约束，在 F。这是友商的公开立场，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-06：新建，status=open。
