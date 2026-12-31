---
title: 小米发布 Xiaomi-Robotics-2 技术博客，权重和 API 仍写即将开放
captured: 2026-12-31
from: intel
module: F
business: false
status: open
review_after:
entry:
sources:
  - name: Xiaomi Robotics 项目页
    url: https://robotics.xiaomi.com/xiaomi-robotics-2.html
    tier: 一手
  - name: Xiaomi Robotics 进展页
    url: https://robotics.xiaomi.com/zh/progress.html
    tier: 一手
  - name: GitHub XiaomiRobotics/Xiaomi-Robotics-2 README
    url: https://raw.githubusercontent.com/XiaomiRobotics/Xiaomi-Robotics-2/main/README.md
    tier: 一手
  - name: Hugging Face XiaomiRobotics 作者列表
    url: https://huggingface.co/api/models?author=XiaomiRobotics&sort=createdAt&direction=-1&limit=5
    tier: 一手
  - name: OpenRouter Models API
    url: https://openrouter.ai/api/v1/models
    tier: 一手
---

## 是什么

小米机器人项目页日期是 2026.12.30，标题是 Xiaomi-Robotics-2，副标题是 A Generalist Robot Foundation Model for the Real World。中文进展页同一天把它写成通用机器人基座模型。正文写今天介绍这款模型：同一套权重、不做额外微调，就能在训练中没见过的开放环境里按自然语言指令完成 200 多个任务；在六项复杂操作任务上，用平均不到 2 小时的微调数据，平均成功率超过 Xiaomi-Robotics-1 和 π0.5 的 2 倍；工厂产线上连续叠料箱 20 小时，家里完成超过 25 分钟的洗衣取放。项目页写两台机器人合计叠了 3,294 个料箱。这些是厂商自己的结果。

项目页写骨干是视觉语言模型，输入包括任务指令、多视角图像和写成文本的动作；动作头是 Diffusion Transformer，用 flow matching 生成连续动作。页面没有给出参数量。

GitHub README 的 Updates 写 2026-12-30 发布技术博客，并写计划随后开源模型、提供 API。README 上 Paper、Hugging Face、ModelScope 都标 Coming Soon。仓库许可写成 Apache License 2.0，但这是代码仓库许可，不等于权重已经放出。这次按创建时间查看 Hugging Face 的 XiaomiRobotics 列表，最新仍是 2026-12-01 的 Xiaomi-Robotics-U1，没有 Xiaomi-Robotics-2。OpenRouter Models API 这次没有这款。没有目录价。

猜测挂靠：机器人基座模型的公开发布，权重尚未放出，在 F。没有标价，`business: false`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-31：新建，status=open。
