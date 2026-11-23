---
id: artex-agent
type: module-design
title: agent：planner / worker / mainagent
parent: artex-arch
status: draft
---

## Responsibility

基于 norma SDK 的探索主体（52 文件，扁平包）：

- **goals**：目标分解 + 范围提取。
- **planner**：规划轮意图的唯一生成者。读探索图态势（graph_overview 预取 + coverage/scope），持有**跨唤醒共享的 todolist**，只对「前置已完成、依赖 fact 已存在」的下一步派意图——串行利用链记录一次、逐步派发，不错序不重复。（非 planner 意图来源：任务种子 seed、human 意图，及 mainagent 自己的 `add_intent` 工具——其 origin 硬编码 "planner"，见 architecture 引擎闭环一节。）
- **worker**：领一条意图，取其 asset_ids 原始资产，经真实工具执行（Bash/HTTP/Kali，过 guard 门、走记录代理），写回 fact/asset/finding + 每步 activity。跨 work 过程级检索：`search_all_worker_traces` / `get_worker_trace`（排除自己），让信息以执行过程粒度在 worker 间流动而边界不变。
- **mainagent**：人在环路对话。
- **ToolSet**：把双图暴露成 LLM 工具（toolcatalog / promptcatalog / tools_insert / tools_digest 等）。
- 其余：finding 工作流与上报、retester 复测、wrapup 收尾、compaction、coldgraph、provider 装配。

## Boundary

- 依赖（实测生产代码）：db、guard、intercept、llmrec、sidequestion；evidence 仅测试文件引用（agent/finding_recorder_test.go）。
- 不起 HTTP 监听、不直接管连接池——一切经 db 层。
- 会话无状态：planner 每次唤醒是全新会话，跨轮状态只存在于共享 todolist 与图中。
