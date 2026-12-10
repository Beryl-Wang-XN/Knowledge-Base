---
title: Claude Admin API 可以读写组织的 IP allowlist，beta
captured: 2026-12-10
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
  - name: IP Allowlist API 是 beta
    url: https://claude.com/changelog/ip-allowlist-api-beta
    tier: 一手
  - name: 用 Admin API 管理 IP allowlist
    url: https://platform.claude.com/docs/en/manage-claude/ip-allowlist-api
    tier: 一手
  - name: IP Allowlist API 参考
    url: https://platform.claude.com/docs/en/api/beta/organization/ip_allowlist
    tier: 一手
---

## 是什么

Claude Platform 发布说明和产品更新都是 December 9, 2026。Claude Console 或 Claude Enterprise（claude.ai）组织可以用 Admin API 读取并整份替换 IP allowlist，beta。11 月 5 日那条已经记下控制台里的自助名单，这一条只补 API。产品更新写入口是 `GET /v1/organizations/ip_allowlist`，beta header 是 `admin-ip-allowlist-2026-10-22`。

管理文档写，API 改的是和控制台或 claude.ai 设置页同一份名单，不能用 API 打开或关闭名单本身。写入是整份替换，漏掉的地址段会被删掉。替换要带上一次读取返回的 `ip_ranges_version`；名单在这之后变了，会返回 `409`，错误码 `ip_allowlist_version_mismatch`。名单正在执行时不能为空，并且必须包含发出这次请求的地址。参考页写一次请求最多增减合计 450 个地址段，名单不能超过 1,000 段；新地址段不能比 IPv4 `/8` 或 IPv6 `/32` 更宽。变更通常大约 15 分钟内生效，也可能更久。经云厂商管理的组织不可用。没有单价。

Enterprise 的组织级 Admin API key 需要 `read:ip_allowlist`、`write:ip_allowlist` 或 `read:org_audit` 才能读；替换要 `write:ip_allowlist`。Console 组织可以用 Admin API key、带 `org:admin` 的 OAuth access token，或未限定到工作区且关联账号是 admin 的个人密钥或服务账号密钥。没有 header，或组织没开这个 beta，返回 `404`。

猜测挂靠：友商对密钥可用来源地址的管理在 F。这是友商产品变化，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-10：新建，status=open。
