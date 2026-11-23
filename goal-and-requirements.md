---
id: artex-goal
type: goal-and-requirements
title: ARTEX 目标与需求
status: draft
---

## Goal

ARTEX 是一套 LLM 多 agent 驱动的自主渗透测试系统：在**授权范围内**，从目标资产出发自主探索、验证漏洞、全程留痕，并产出可交付的报告。人通过审批门与对话回路保留控制权。

## Problem

手工渗透测试耗时、覆盖不均、过程难以复现；现有自动化扫描器只能做模式匹配，无法推进多步利用链（发现注入点 → 取凭据 → 横向 → 提权）。

## Audience

个人学习、代码研究与本地隔离环境技术验证（README「允许使用范围」限定；用户访谈中提及企业安全团队，未与 README 条款对齐，unconfirmed）。

## Non-goals

- 对任何联网系统的实际测试：作者使用条款严禁（无论是否授权、是否自有资产，README「禁止事项」；开源协议 AGPL 本身不限制用途）。

## Capabilities

- **双图自主探索**：全局资产图（跨任务真值库）+ 每任务探索图（思考推进链），经 anchors 相连；planner 派意图、worker 执行写回，事件驱动闭环直至目标被证明。
- **多步攻击链稳定推进**：planner 持有跨唤醒共享的 todolist，按依赖逐步派意图；worker 之间可按执行过程粒度检索彼此的观察。
- **真实工具执行**：Bash / HTTP / Kali 工具集（内嵌镜像含 nmap 等），经记录型 MITM 代理全程留痕。
- **工具调用审批门**：guard + intercept，每个工具调用必经 PreToolUse 钩子（审计日志 + 用户可配置拦截规则）。
- **人在环路**：mainagent 对话、侧问（sidequestion 检查点）、拦截审批页。
- **漏洞证据链**：evidence 独立留存证据，漏洞与流量快照可绑定（见 [artex-finding-traffic-evidence](docs/漏洞流量证据.md)）。
- **交付报告**：探索图渲染 Markdown 报告与 CSV 导出。
- **LLM 可靠性**：多 profile 故障转移（llmpool）、全量调用录制（llmrec）、Token 消耗追踪。
- **扩展**：MCP（stdio + 远程 HTTP/SSE）、技能目录（skills/）、ScopeSentry 资产同步。
- **通知**：漏洞发现的 IM / 邮件推送。
- **自更新**：页面一键更新，GitHub Release 拉取 + 重启原子换装。

## Non-goals

- 未授权测试：作者使用条款禁止一切对联网系统的实际使用（见 Non-goals）。

## Principles

- **全程留痕**：工具调用、目标 HTTP 流量、LLM 请求响应均记录，明文不脱敏（记录型代理）。
- **程序管结构**：资产父子关系、去重 key 由程序计算，agent 只提交原始信息。
- **单二进制交付**：Next.js 前端静态导出经 go:embed 内嵌；Docker 与本地二进制两种部署形态。
