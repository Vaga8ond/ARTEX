---
id: artex-traffic
type: module-design
title: traffic：记录型 MITM 代理
parent: artex-arch
status: draft
---

## Responsibility

内嵌 go-mitmproxy 代理（`-proxy` 地址，默认 127.0.0.1:8788）：addon 把每个**目标 HTTP** 交换写入人类可读的文件树，边车 SQLite 索引支撑分页查询；归档快照（ArchiveSnapshot）内容寻址、tar 流式导出。worker 的 Bash/HTTP 全程经此留痕（含 CA 验证）。

## Boundary

- 全量捕获、明文不脱敏、仅目标 HTTP（TCP 等非 HTTP 漏洞不自动绑定流量，见 [漏洞流量证据](../docs/漏洞流量证据.md)）。
- 依赖（实测）：仅 db。
- 流量是易失的：持久证据归 [evidence](../evidence/SPEC.md)。
