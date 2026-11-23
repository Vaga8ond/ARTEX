---
id: artex-db
type: module-design
title: db：双图持久化
parent: artex-arch
status: draft
---

## Responsibility

双图与全部业务数据的 PostgreSQL 落地（pgx，96 文件）：资产图（assets / companies / task_scope / company_scope）、探索图（exploration_nodes / anchors / activity）、会话、配置、命令、拦截规则、通知渠道等。schema 随 go:embed 每次启动**幂等建表**。父子关系与去重 key、company 锁与 scope 一致性由本层程序保证。

## Boundary

- 依赖（实测）：config、notify、sidequestion。
- 被 server / agent / traffic / enrich / llmrec / report / intercept / evidence import，但自身不 import 它们——不存在反向依赖。
- 结构归本层：agent 提交原始信息，去重与父子计算不外放。
