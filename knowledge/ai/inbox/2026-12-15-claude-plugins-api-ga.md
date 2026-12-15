---
title: Claude Plugins API 退出 beta
captured: 2026-12-15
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
  - name: Plugins API 一般可用
    url: https://claude.com/changelog/plugins-api-is-generally-available
    tier: 一手
---

## 是什么

Claude Platform 发布说明和产品更新都是 December 14, 2026。Plugins API 退出 beta，不再需要 `ce-plugins-2026-09-01` 这个 beta header。不带这个 header 的请求必须带有效的 `anthropic-version`。这时响应里 `content_scan.reason` 的连字符改成下划线，例如 `credential-exposure` 变成 `credential_exposure`。仍在发送该 header 的 SDK 和 `ant` CLI 拿到的还是连字符。

符合条件的 Claude Enterprise 组织可以用这个 API 盘点插件、从自己的流水线发布新版本，并控制谁能用。产品更新写，主所有者在组织设置的 API 里创建 Enterprise Admin API key：`read:plugins` 用来查看，`write:plugins` 用来发布、设定版本或改访问范围。还可以下载某一版的文件来审，并在接上 Git marketplace 之前先看里面有什么。没有单独单价。同一页上的 Home、把聊天移进项目、主屏幕小组件和聊天里的 Auto 路由是客户端，不并进这一条。

猜测挂靠：厂商平台能力在 F。这是供应商接口转正，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-15：新建，status=open。
