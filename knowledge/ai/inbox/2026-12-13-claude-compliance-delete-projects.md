---
title: Claude Compliance API 可以删除新版项目体验里的项目
captured: 2026-12-13
from: intel
module: F-landscape
business: true
status: open
review_after:
entry:
sources:
  - name: Claude Platform 发布说明
    url: https://platform.claude.com/docs/en/release-notes/overview
    tier: 一手
  - name: 读取和删除聊天、文件与项目
    url: https://platform.claude.com/docs/en/manage-claude/compliance-content-data
    tier: 一手
  - name: Compliance API 错误
    url: https://platform.claude.com/docs/en/manage-claude/compliance-errors
    tier: 一手
---

## 是什么

Claude Platform 发布说明现在有 December 11, 2026 一节，上一轮打开时最新仍是已记的 December 10。这一节写，Compliance API 可以删除新版项目体验里的项目及其文件。删掉这种项目也会删掉它的远程会话，可能影响还在这些会话里继续的聊天。要先导出必须留下的内容。

打开的指南写，Delete project 会一起删掉项目、它的远程会话、附件，以及 Claude 为它保留的记忆。正在跑的会话会停。成功之后 Compliance API 不再返回被删掉的内容，存储的内容随后擦除。删除端点需要 Compliance Access Key 上的 `delete:compliance_user_data`。指南写 403 是组织设置拒绝，409 是有会话挡住删除、并且什么都没删。挡住的例子是连着所有者电脑的线程会话。项目会话超过 5,000 个也可以这样被拒绝。503 且没有错误代码，或 429，可能发生在一部分会话已经删掉之后，那些会话保持已删。指南还写，删除仍可能留下一部分远程会话、升级前的会话、一部分定时任务、已发布的 artifact、留在用户电脑或自托管 runner 上的文件、用户上传文件的另一份，以及一部分聊天。没有单价。

错误页仍有 `deletion_not_run`：消息是删除没有执行、什么都没删。原因写成对新版项目体验调用 `DELETE /v1/compliance/apps/projects/{project_id}`，或对其文件调用 `DELETE /v1/compliance/apps/chats/files/{claude_file_id}`，这些端点不能删除它们。这和发布说明、指南没有对齐。

11 月 30 日已经记下 Compliance API 能列出新版项目。这一条只补删除。

猜测挂靠：友商的平台管理能力在 F。`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-13：新建，status=open。
