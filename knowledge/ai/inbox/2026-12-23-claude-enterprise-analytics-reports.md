---
title: Claude Enterprise 用量和成本报表允许 model 等字段为 null，并开始计入月中费用
captured: 2026-12-23
from: intel
module: E
business: true
status: open
review_after:
entry:
sources:
  - name: Claude Platform 发布说明
    url: https://platform.claude.com/docs/en/release-notes/overview
    tier: 一手
  - name: Usage and Cost Analytics API
    url: https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api
    tier: 一手
  - name: Get Cost Over Time
    url: https://platform.claude.com/docs/en/api/beta/organization/analytics/cost_report/list
    tier: 一手
---

## 是什么

Claude Platform 发布说明的 December 22, 2026 有两节都针对 Claude Enterprise 的用量和成本报表。第一节写：`model`、`product` 和 `context_window` 现在可以是 `null`。范围是 2026 年 11 月 1 日（UTC）起的数据，覆盖 Usage and Cost Analytics API 和 Claude Enterprise Analytics API。集成要接受这些空值。第二节写：这些报表开始在月中显示部分费用，不再等到关账之后。发布说明写这不是新收费。已经保存的 2026 年 11 月和 12 月合计可能变高，要重新拉取这两个月并替换旧行。

Usage and Cost Analytics API 文档写，按 `model` 分组时，代码执行这类用量的 `model` 可以是 `null`。旧版 Get Cost Over Time 参考页也写，分组行上的 `model` 在无法归到具体模型时可以为 null，例子包括代码执行和部分固定费用。文档没有给出这次月中入账对应的新单价。具体哪些费用从关账后改到月中，发布说明没有逐项列出，待核实。

猜测挂靠：用量和成本如何入账在 E。这是账单口径变化，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-23：新建，status=open。
