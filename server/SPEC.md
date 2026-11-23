---
id: artex-server
type: module-design
title: server：HTTP API 与引擎调度
parent: artex-arch
status: draft
---

## Responsibility

组装根与运行时宿主：`net/http` 路由 + JWT 鉴权 + SSE 推送（REST `/api/*`）；`Manager` 托管任务、引擎、DB store 的生命周期；每任务一个 `plannerLoop` + N 个 worker goroutine 的引擎调度（意图领取、超时/暂停/drain）；日志捕获、启动更新状态、重启请求（配合 selfupdate）。

## Boundary

- 允许 import 全部子系统（是唯一这样做的地方）。
- 不承载业务判定：探索决策在 [agent](../agent/SPEC.md)，图结构与真值在 [db](../db/SPEC.md)。
- 前端为内嵌静态资源（webui/dist），构建自 [web](../web/SPEC.md)。
