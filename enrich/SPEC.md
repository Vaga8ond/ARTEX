---
id: artex-enrich
type: module-design
title: enrich：异步资产补全
parent: artex-arch
status: draft
---

## Responsibility

引擎侧**非 AI** 的资产自动补全：异步 worker 池，用 dnsx 解析域名、经记录代理对 web 资产做 HTTP 探测，结果写回资产图——创建 IP/端口节点、补 resolves/exposes 关系。

## Boundary

- 依赖（实测）：仅 db。探测流量走 traffic 记录代理（进程内地址传递，非 import）。
- 与 agent 的 AI 探索互补：这里只做确定性补全，不做判断。
