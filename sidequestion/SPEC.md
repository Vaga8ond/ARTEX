---
id: artex-sidequestion
type: module-design
title: sidequestion：main-agent 检查点
parent: artex-arch
status: draft
---

## Responsibility

捕获 main-agent 的**不可变检查点**，支撑人在环路对话中的侧问：从检查点上下文发起独立小问题（经 llmpool 选择 Provider），不干扰主会话。

## Boundary

- 依赖（实测）：仅 llmpool。
- 检查点不可变；本包**永不**拥有 agent 会话或工具执行器。
