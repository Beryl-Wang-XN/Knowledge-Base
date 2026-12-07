---
title: OpenAI 的 Admin API 可以改组织显示名，并限制项目能用的服务档和密钥类型
captured: 2026-12-07
from: intel
module: E-economics
business: true
status: open
review_after:
entry:
sources:
  - name: OpenAI API changelog
    url: https://developers.openai.com/api/docs/changelog
    tier: 一手
  - name: OpenAI Organization API 参考
    url: https://developers.openai.com/api/reference/resources/admin/subresources/organization
    tier: 一手
  - name: OpenAI 组织服务档设置
    url: https://developers.openai.com/api/reference/resources/admin/subresources/organization/subresources/service_tier_settings
    tier: 一手
  - name: OpenAI 组织 API 密钥设置
    url: https://developers.openai.com/api/reference/resources/admin/subresources/organization/subresources/api_key_settings
    tier: 一手
---

## 是什么

OpenAI API changelog 的 December 2026 现在有一节 Dec 4，标成 Feature，点名 `v1/organization`、`v1/organization/service_tier_settings` 和 `v1/organization/api_key_settings`。正文写：用 Admin API key 读取并更新组织的资料和设置，可以设置显示名和描述，选择项目能使用哪些可选服务档，并控制用户自有的项目 API key 和服务账号 API key 能否创建。同一节写，这些设置可以通过 Admin API、OpenAI CLI、受支持的 OpenAI SDK，或 OpenAI Terraform provider 来管理。这一节没有模型 ID，也没有标价。上一轮定时拉取在 2026-12-06 00:01 UTC 打开同一页时，12 月最新一节仍是 Dec 3 的 Health alerts。

同一页的 Oct 21 节已经写过：可以在 Platform settings 里选择项目能用哪些服务档，组织设置可以限制全部项目。那一节留在原处。

API 参考页没有写出发布日期，下面只记这次打开时页上的字段。

`GET /organization` 需要 `organization.read`，返回组织资料：`id`、`created_at`（unix 时间）、`description`、`name`（组织 slug）、`object` 为 `organization`、`personal`、`title`（显示名）。`POST /organization` 需要 `organization.write`。请求体里 `description` 可选，传空字符串会清空；`title` 可选，是显示名，至少要有一个非空白字符，最短 1、最长 96。这次打开的更新请求体没有 `name`。

`GET /organization/service_tier_settings` 读取当前 Admin API key 所绑定组织已启用的档。`POST` 用来选择这个组织里的请求能用哪些服务档，需要 `organization.read` 和 `organization.write`。字段 `enabled_tiers` 可以是 `"all"`，或由 `flex`、`fast`、`ultrafast` 组成的数组。参考页写 `"all"` 表示允许当前和以后的档，`[]` 表示只允许 Standard。项目自己的设置和档的资格仍然生效。参考页指向 Responses API 里的 `service_tier`。各档单价这次没有打开定价页。

`GET /organization/api_key_settings` 读取新建、挂在项目上的密钥的组织策略。`POST` 更新哪些密钥可以创建，需要 `organization.read` 和 `organization.write`；请求里没写到的密钥类型保持原策略。`creation` 在治理不可用时为 null。其下 `service_account_keys.allowed` 和 `user_owned_project_keys.allowed` 都是布尔值，表示该类型的新密钥能否创建。

猜测挂靠：组织能开关哪些计费档，在 E。这是友商对价格档的控制，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-07：新建，status=open。
