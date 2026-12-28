---
title: Google DeepMind 开始在 Gemini Carbon 和 Neon 上加密码分析防护，并称将更新禁止使用政策
captured: 2026-12-28
from: intel
module: F
business: true
status: open
review_after:
entry:
sources:
  - name: Google DeepMind 博客
    url: https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/
    tier: 一手
  - name: Google DeepMind 新闻列表
    url: https://deepmind.google/blog/
    tier: 一手
  - name: Generative AI Prohibited Use Policy
    url: https://policies.google.com/terms/generative-ai/use-policy
    tier: 一手
  - name: Gemini API changelog
    url: https://ai.google.dev/gemini-api/docs/changelog
    tier: 一手
  - name: Gemini Carbon 模型页
    url: https://ai.google.dev/gemini-api/docs/models/gemini-4-carbon
    tier: 一手
  - name: Gemini Neon 模型页
    url: https://ai.google.dev/gemini-api/docs/models/gemini-4-neon
    tier: 一手
  - name: Gemini platform release notes
    url: https://docs.cloud.google.com/gemini-enterprise-agent-platform/docs/release-notes
    tier: 一手
---

## 是什么

Google DeepMind 博客有一篇日期是 December 27, 2026 的文章，标题是 Dedicated cryptanalysis safeguards for Gemini。新闻列表把这篇排在 Introducing Gemini Helium 之后。文章写，近期密码分析进展加快了用 AI 破解广泛使用的密码学的风险，并提到 12 月 2 日 NSA、CISA 和 Office of the National Cyber Director 的后量子迁移建议。Google 写自己加入了另外七家 AI 实验室和互联网公司，支持这次迁移。

文章写，将更新 Generative AI Prohibited Use Policy，更明确禁止用其模型降低广泛使用的密码学的安全性。与这次政策更新一起，已经开始在最新 Gemini 模型上推出防护，目前点名 Carbon 和 Neon。防护针对三类请求：用 Gemini 破解广泛使用的密码方案、削弱密码学所依赖的困难性假设，以及以影响密码学的方式缩小计算复杂性类别之间的差距。文章写，预期这些护栏只影响数量有限、非常具体的请求。

同一篇文章写，防御方仍可用 Gemini 把代码迁到后量子密码、用密码学库加固软件，并继续做安全审查、为更强安全性改写系统和防御性安全运营。学术侧仍支持密码学和密码分析算法的教学与教材学习，也继续协助生成和检查数学证明。文章承认这类双用途护栏可能误拒，并写会继续降低误报。Fairwind Program 被写成继续与网络防御方合作。文章没有模型 ID 变更，也没有标价。

这次打开 Generative AI Prohibited Use Policy，页上 Last Modified 仍是 December 17, 2024，正文没有单独写出 cryptanalysis 或 post-quantum 条款。政策页是否已经改完，待核实。Gemini API changelog 最新一节仍是 December 18, 2026 的 Helium。Cloud Gemini platform release notes 最新一节仍是 December 23 的 Helium cyber。Carbon 和 Neon 模型页的 Latest update 都仍是 November 2026，Standard 价分别仍是输入 $4.00 / 输出 $20.00 / 缓存 $0.20，以及输入 $3.00 / 输出 $15.00 / 缓存 $0.15。两页都没有写这次防护。

12 月 6 日 inbox 已记过 OpenAI 与 Anthropic 12 月 5 日的密码学联合声明。这一条只记 12 月 27 日 DeepMind 对 Gemini 的防护和待更新政策。

猜测挂靠：友商对现有旗舰模型加使用约束，在 F。这是对标厂商的公开产品限制，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-28：新建，status=open。
