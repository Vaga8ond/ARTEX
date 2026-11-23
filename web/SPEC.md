---
id: artex-web
type: module-design
title: web：Next.js 前端
parent: artex-arch
status: draft
---

## Responsibility

Next.js 前端源码：仪表盘（总览/Token 消耗/活动流）、任务与执行过程（会话/工具调用）、探索链路、发现、资产与覆盖图（力导向布局）、流量录制、人在环路对话、Agent/LLM 配置、拦截审批、审批记录详情、ScopeSentry 资产同步页、后端日志。

## Boundary

- 构建产物 `web/out`（静态导出）拷贝到 `server/webui/dist` 后经 go:embed 内嵌进单二进制——前端无独立运行时。
- 仅经 `/api/*`（JWT）与 SSE 和后端通信；无直连数据库。
