---
title: Gemini 4 可把换出的隐式缓存前缀存进加密 SSD，不另收存储费
captured: 2026-12-05
from: intel
module: B-inference
business: true
status: open
review_after:
entry:
sources:
  - name: Gemini API changelog
    url: https://ai.google.dev/gemini-api/docs/changelog
    tier: 一手
  - name: Gemini API 缓存文档
    url: https://ai.google.dev/gemini-api/docs/caching
    tier: 一手
---

## 是什么

Gemini API changelog 有一节日期是 December 4, 2026。Gemini 4 模型可以把被换出的隐式缓存前缀放进加密的持久存储（SSD），最长 12 小时，用来提高缓存命中率，不另收存储费。已获批零数据保留（ZDR）例外的项目仍只走内存缓存。

缓存文档写，Gemini 3 和更早的模型只把缓存前缀留在内存里。Gemini 4 为了提高命中率，可以把换出的前缀放进加密 SSD，最长 12 小时。持久存储不另收存储费，从 SSD 命中的缓存和内存命中使用同一个 95% 的缓存输入折扣。数据用 Google 默认加密，只留在该项目里，不会提供给别的项目，也不用于付费服务的训练。ZDR 例外项目不适用持久存储，仍是只在内存里缓存。Interactions API 把 `store` 设为 `False` 时，不再做服务端对话存储，但隐式缓存仍然使用，Gemini 4 上也包括持久存储。

同一页写，隐式缓存是尽力而为，不保证保留时长，也不保证省钱。内存里的尽力 TTL 最长 24 小时。Gemini 4 上，从内存换出的前缀可以在加密 SSD 里再保留，尽力 TTL 是从创建起最长 12 小时。两层都可能因为容量和请求路由更早换出，预热或定期保活不保证留住。Gemini 4 的隐式缓存至少要 4,096 个输入 token 才启用。具体的每百万 token 缓存单价这次没有打开定价页。

12 月 3 日那条已经记下会话中途改系统指令且不使缓存失效。这一条是存储位置和保留时间，不并进去。

猜测挂靠：隐式缓存的落点和命中计费在 B-inference。这是友商的缓存计费方式，`business: true`。

## 为什么没在当天处理

这是定时拉取，留待用户回顾。当天不写成知识条目。

## 处置记录

- 2026-12-05：新建，status=open。
