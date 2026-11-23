---
id: artex-report
type: module-design
title: report：交付报告渲染
parent: artex-arch
status: draft
---

## Responsibility

从探索图渲染可交付的 Markdown 报告：确认的 findings（严重等级/证据）分组呈现（按严重等级降序、组内时间倒序）。另含发现页导出：汇总 Markdown、单条 Markdown、CSV（JSON 由 server 层 DTO 直接序列化）。

## Boundary

- 依赖（实测）：仅 db（读探索图）。
- 只读渲染：不写图、不改发现状态；报告 Agent 的核对与流量绑定流程见 [漏洞流量证据](../docs/漏洞流量证据.md)。
