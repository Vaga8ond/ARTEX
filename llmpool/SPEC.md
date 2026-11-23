---
id: artex-llmpool
type: module-design
title: llmpool：LLM 故障转移
parent: artex-arch
status: draft
---

## Responsibility

`llm.Provider` 装饰器，实现多 LLM profile 有序链故障转移（"轮询"）：当前 profile 欠费、key 吊销、超过 SDK 自身重试的限流、宕机时，走到下一个。软熔断阈值可配（默认策略在 health.go，策略测试见 health_policy_test.go）。

## Boundary

- 叶子包：不依赖任何内部包（sidequestion 依赖它）。
- 只做 Provider 装饰，不管 profile 的来源与配置存储（db 层）。
