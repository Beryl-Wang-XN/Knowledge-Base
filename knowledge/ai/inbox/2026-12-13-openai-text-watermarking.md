---
title: OpenAI Admin API 可以改组织和项目的文本水印模型名单
captured: 2026-12-13
from: intel
module: F-landscape
business: true
status: open
review_after:
entry:
sources:
  - name: OpenAI API changelog
    url: https://developers.openai.com/api/docs/changelog
    tier: 一手
  - name: 更新组织文本水印设置
    url: https://developers.openai.com/api/reference/resources/admin/subresources/organization/subresources/text_watermarking/methods/update/
    tier: 一手
  - name: 更新项目文本水印设置
    url: https://developers.openai.com/api/reference/resources/admin/subresources/organization/subresources/projects/subresources/text_watermarking/methods/update/
    tier: 一手
---

## 是什么

OpenAI API changelog 现在有一节 Dec 11，上一轮打开时 12 月 11 日的四节后面直接是已跳过的 Dec 6。这一节写，组织如果已经开通文本水印，可以用 Admin API key 读取和更新哪些模型给输出加水印。项目继承组织默认，除非单独设置项目覆盖。

组织端点是 `POST /v1/organization/text_watermarking`。打开的参考页写，不带服务档后缀的模型 ID 覆盖除 `ultrafast` 以外的每个 `service_tier`，包括 `default`、`flex`、`fast` 和 `priority`。`auto` 按解析出来的档位决定。要同时覆盖普通请求和 `ultrafast`，示例是 `gpt-5.6-sol` 和 `gpt-5.6-sol (ultrafast)`。后缀只用在水印设置里，生成请求仍用没有后缀的 ID。`enabled_model_ids` 整份替换，空数组关掉水印，最多 100 个不重复的模型 ID，重复的忽略。组织没有开通时返回 HTTP 403，代码 `text_watermarking_unavailable`，即便 key 有效。这一页没有写 409。

项目端点是 `POST /v1/organization/projects/{project_id}/text_watermarking`。空对象只读当前设置，不修改。返回里的 `source` 是 `organization_default` 或 `project_override`。`source` 设成 `organization_default` 时恢复继承，不带 `enabled_model_ids`。`project_override` 要和 `enabled_model_ids` 一起用。只给模型名单、不给 `source`，也会写成覆盖。项目看不到已选微调模型的全部时，读取返回 HTTP 409，`error.code` 是 `text_watermarking_selection_incomplete`，已保存的名单不动。并发写入也可以返回 HTTP 409，错误代码是 null，参考页写先读最新设置再重试。模型数量上限和 403 与组织页相同。两页都没有另写单价。

猜测挂靠：友商的平台管理能力在 F。`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-13：新建，status=open。
