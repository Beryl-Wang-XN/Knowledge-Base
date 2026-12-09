---
title: Claude 集中管理退出 beta，父组织的 Admin API key 可以跨组织使用
captured: 2026-12-09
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
---

## 是什么

Claude Platform 发布说明有 December 8, 2026 一节。集中管理退出 beta。父组织已经加入、并且下面有一个 Claude Enterprise 组织时，可以在 admin.claude.com 创建能用于其全部组织的 Admin API key。从 claude.ai 和 Claude Console 新创建的 Admin API key 只覆盖一个组织。已经存在的 key 保持原来的访问范围。没有新的模型 ID，也没有 token 标价。设置页这次没有另开。

11 月 5 日那条记下的是集中管理仍为 beta，以及父级 Compliance API key 可以跨组织读取。这一条只补退出 beta，以及 Admin API key 的跨组织范围。同日另外两句不并进来：Compliance API key 能多读登录、登出和父组织安全设置变更；Managed Agents 的 workload authorization grants 另开一条。

猜测挂靠：友商的企业管理控制在 F。`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-09：新建，status=open。
