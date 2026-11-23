---
id: artex-config
type: module-design
title: config：运行时配置加载
parent: artex-arch
status: draft
---

## Responsibility

从 JSON 文件加载运行时配置，**环境变量优先**。当前承载 PostgreSQL 连接：直接设 DSN，或填组件字段（host/port/user/password/dbname/sslmode）自动拼装。`BaseDir()` 锚定运行时产物位置——config.json 与 data/ 跟随二进制所在目录（分发的可执行文件在任何 OS、任何工作目录下启动都把文件留在自己旁边）；`go run` 场景（临时二进制在 temp 或 build cache）检测后回退当前工作目录。

## Boundary

- 叶子包：不依赖任何内部包；被 cmd/artex 与 db import。
- 只管加载与定位：业务设置（通知渠道、拦截规则、LLM 配置等）存数据库，不在此处。
