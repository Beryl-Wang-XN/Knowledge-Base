---
title: Claude Tag API 可以管理 Bundle 的服务凭证和允许或拦截的域名
captured: 2026-12-23
from: intel
module: F
business: false
status: open
review_after:
entry:
sources:
  - name: Claude Platform 发布说明
    url: https://platform.claude.com/docs/en/release-notes/overview
    tier: 一手
  - name: Manage a Claude Tag Bundle's credentials
    url: https://platform.claude.com/docs/en/manage-claude/claude-tag-api/credentials
    tier: 一手
  - name: Manage a Claude Tag Bundle's domains
    url: https://platform.claude.com/docs/en/manage-claude/claude-tag-api/domains
    tier: 一手
---

## 是什么

Claude Platform 发布说明的 December 22, 2026 写：Claude Tag API 现在可以管理一个 Claude Tag Bundle 的服务凭证，以及允许或拦截的域名。这些端点对 Claude Enterprise 组织是 beta，要带 `experimental-claude-tag-2026-10-21`。已有的 Enterprise Admin API key 只要具备 `write:claude_tag` 就能改。

凭证文档写，Bundle 可以保存外部服务的凭证，供 Claude 在 Slack 里调用。类型包括 `bearer`、`basic`、`gcp_service_account_key` 和 `oauth2_jwt_bearer`。接口不把密钥回传给调用方，Claude 也拿不到密钥本身；如果外部服务把密钥写进响应，Claude 会看到。域名文档写，允许或拦截条目作用在 Agent Proxy 上。默认的允许条目只放行 443 端口上的 `GET`、`HEAD` 和 `OPTIONS`。拦截条目默认匹配所有端口、方法和路径。同一层里拦截优先。变更大约一分钟内到达已有和新的 Slack 线程。没有新的 token 单价。

猜测挂靠：这是企业平台上的供应商能力，先挂 F。没有目录价变化，`business: false`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-23：新建，status=open。
