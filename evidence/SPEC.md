---
id: artex-evidence
type: module-design
title: evidence：漏洞证据留存
parent: artex-arch
status: draft
---

## Responsibility

独立于易失流量的漏洞证据留存（store.go）：内容寻址存储（sha256），保存验证命令、关键输出、引用的真实流量快照。上报者在 evidence 保留可验证材料；报告 Agent 结合执行记录核实后绑定（流程见 [漏洞流量证据](../docs/漏洞流量证据.md)）。

## Boundary

- 依赖（实测）：db、traffic（快照搬运与内容寻址去重）。
- 证据一旦保存不可变；traffic 快照是副本，原始流量轮换不影响已存证据。
