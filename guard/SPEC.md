---
id: artex-guard
type: module-design
title: guard + intercept：工具调用安全门
parent: artex-arch
status: draft
---

## Responsibility

两个包共同构成工具调用的安全边界层：

- **guard**（编排）：审计日志、PreToolUse 钩子编排、Observer/G5 失败归因。每个工具调用执行前必经。
- **intercept**（规则引擎）：用户可配置的拦截层。规则从数据库加载、内存缓存，按优先级（高→低）在每个 PreToolUse 事件上评估，三种动作：**allow**（立即放行，跳过更低优先级规则）、**deny**（阻断并返回消息给模型）、**ask**（阻断、建 intercept_pending 记录、向活动会话写 activity，等用户经 `/api/intercept/pending/{id}/decide` 批准或拒绝；超时与判定行为由 `Interceptor.SetJudgeConfig` 持久化到设置项，含 ask 超时秒数与超时动作 `llm_judge_ask_timeout_seconds/_action`，intercept/intercept.go:408-417）。

## Boundary

- 依赖链（实测）：guard → intercept → db。
- 拦截规则是用户数据（DB），不是编译期配置。
- RoE 授权范围机制已移除（历史决策，无现行替代）。
