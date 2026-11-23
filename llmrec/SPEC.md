---
id: artex-llmrec
type: module-design
title: llmrec：LLM 调用录制
parent: artex-arch
status: draft
---

## Responsibility

`llm.Provider` 的录制装饰器：拦截每次 Stream 调用，捕获完整请求与累计响应，落 PostgreSQL 供事后审查（Token 消耗追踪、回放分析）。

## Boundary

- 依赖（实测）：仅 db。
- 只录制不决策：故障转移在 [llmpool](../llmpool/SPEC.md)，两者为可组合的独立装饰器。
