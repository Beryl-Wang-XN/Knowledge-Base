---
title: OpenAI 自助微调 API 已关闭，相关端点返回 HTTP 410
captured: 2026-12-17
from: intel
module: F
business: true
status: open
review_after:
entry:
sources:
  - name: OpenAI API changelog
    url: https://developers.openai.com/api/docs/changelog
    tier: 一手
  - name: OpenAI API 弃用页
    url: https://developers.openai.com/api/docs/deprecations
    tier: 一手
---

## 是什么

OpenAI API changelog 现在有一节 Dec 15，标签是 Update `v1/fine_tuning`。上一轮打开时，更新日志最新仍是已记的 Dec 11，这一节当时不在页上。changelog 写自助微调 API 已关闭，不能再创建任务，也不能再读取任务历史。仍可用 `GET /v1/models` 列出项目能访问的模型，已有微调模型可以继续做推理，直到它的基座模型关闭。

弃用页同一件事写成：自助微调 API 和控制台的 Fine-tuning 标签在 2026-12-15 关闭，早于原先给新任务的 2027-01-06 截止日。任务历史不再提供。保存过 file ID 的，可以下载仍有权限保留的训练、验证和结果文件。`/v1/fine_tuning` 下这些端点返回 HTTP 410：`/jobs` 及其子路径不能再创建任务、查旧任务或按任务 ID 列事件和检查点；`/checkpoints/{fine_tuned_model_checkpoint}/permissions` 及其子路径不能再通过 API 跨项目列出、授予或撤销检查点权限，已有权限还在；`/alpha/graders/run` 和 `/alpha/graders/validate` 不能再跑或校验独立的微调 grader；`/model_limits` 不能再读训练限额。关闭后要收回某个项目对检查点的访问，弃用页写由组织所有者联系支持，并提供组织 ID、检查点模型 ID、所属项目 ID 和失去访问的项目 ID。Past deprecations 里这一行的停用日是 Dec 15, 2026，通知日是 May 7, 2026，替代写成使用已有模型并管理检查点访问。没有新的 token 单价。

猜测挂靠：供应商把自助微调从目录里拿掉，在 F。这是供应商能力变化，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-17：新建，status=open。
