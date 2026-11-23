---
id: artex-arch
type: architecture-design
title: ARTEX 系统架构
parent: artex-goal
depends-on: artex-goal
status: draft
---

## Topology

单二进制：`cmd/artex` 入口（flags：`-addr` HTTP 监听、`-proxy` 记录代理地址、`-data` 数据目录）→ `server` 组装一切。前端 Next.js 静态导出内嵌（`go:embed`）。持久化 PostgreSQL（pgx），schema 随 go:embed 每次启动幂等建表。agent 能力由 [norma](https://github.com/Autumn-27/norma) SDK 提供（实际引用的子包：llm / tool / transcript / permission / agentcore / harness / skill / hook / compaction / noaadapter / mcp）。

## 双图架构

「目标是什么」与「测到了什么程度」拆成两张图：

- **资产图（全局共享）**：跨任务同一份资产真值库。节点 root_domain / subdomain / ip / service / app / endpoint，归属公司；父子关系与去重 key 全由程序计算。
- **探索图（每任务独立）**：节点 goal / intent / fact / finding / hint / digest，靠 spawns / derived_from / yields / proves / covers 边连成血缘链。**digest** 是冷意图/事实的无损压缩折叠（成员保留、可按 id 还原）；digest 经 covers 边折叠成员，active → superseded 生命周期（新 digest 生成时 covers 边重指向，db/constants.go、cold-digest-spec）。
- 两图经 `exploration_anchors(node_id, asset_id)` 相连，支撑资产测试覆盖度与覆盖图。

## 引擎闭环（不变量）

事件驱动：图变更 debounce 唤醒 planner → planner 读态势、只在有未覆盖新方向时派 0..N 条意图进 frontier → worker `claimNext` 领**一条**意图、用真实工具执行、写回两图后即停 → 写回再触发下一轮，直至 `prove_goal`。planner 是**规划轮意图**的唯一生成者；另有三条非 planner 意图来源：每任务的种子意图（origin "seed"，server/server.go:1717）、人在环路 human 意图（origin "human"，server/server.go:3823）、以及 mainagent 的 `add_intent` 工具（agent/tools_insert.go:668，实现在 agent/tools.go:1071——其 origin 硬编码 "planner"，归因时会算到 planner 头上）。共享 todolist 按任务保留、跨 planner 唤醒常驻，按依赖逐步派意图（串行利用链不前置展开）。

## 依赖边（实测 import）

```
server → agent db enrich evidence guard intercept llmpool llmrec mcphttp notify report selfupdate sidequestion traffic
agent  → db guard intercept llmrec sidequestion（evidence 仅测试文件引用）
db     → config notify sidequestion
guard  → intercept;  intercept → db
traffic → db;  enrich → db;  llmrec → db;  report → db
sidequestion → llmpool;  evidence → db traffic
叶子包：llmpool mcphttp notify selfupdate
config 被cmd/artex与 db import（见 config/SPEC.md）
```

`server` 是组装根，唯一 import 全部子系统的包；`web` 为前端源码（构建产物拷入 server/webui/dist）；`skills/` 为运行时加载的技能目录，非编译产物。

## Package boundaries

每个 genuine boundary 一个 SPEC：[server](server/SPEC.md) · [agent](agent/SPEC.md) · [db](db/SPEC.md) · [traffic](traffic/SPEC.md) · [guard+intercept](guard/SPEC.md) · [enrich](enrich/SPEC.md) · [llmpool](llmpool/SPEC.md) · [llmrec](llmrec/SPEC.md) · [mcphttp](mcphttp/SPEC.md) · [sidequestion](sidequestion/SPEC.md) · [notify](notify/SPEC.md) · [report](report/SPEC.md) · [selfupdate](selfupdate/SPEC.md) · [evidence](evidence/SPEC.md) · [web](web/SPEC.md) · [config](config/SPEC.md) · [漏洞流量证据绑定](docs/漏洞流量证据.md)。

## Cross-cutting invariants

- 每个工具调用必经 guard/intercept 的 PreToolUse 钩子。
- worker 的 Bash/HTTP 全程经记录代理留痕。
- agent 只提交原始信息，结构（去重 key、父子关系）由 db 层程序计算。
- 叶子包保持叶（notify 仅标准库；mcphttp 不触碰 SDK）。
