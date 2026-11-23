---
id: artex-notify
type: module-design
title: notify：IM / 邮件推送
parent: artex-arch
status: draft
---

## Responsibility

漏洞发现的 IM / 邮件推送渠道适配层（26 文件）：多渠道实现 + 发送编排。渠道配置以 `map[string]any` 传入，对应 `notification_channels.config` JSONB 列。

## Boundary

- **叶子包，只依赖标准库**：不认识数据库、不认识 server（db 层加载配置后调用它）。
- 只管投递：发现判定、去重、证据在 agent/evidence。
