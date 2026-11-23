---
id: artex-mcphttp
type: module-design
title: mcphttp：远程 MCP 客户端
parent: artex-arch
status: draft
---

## Responsibility

远程 MCP 的两种接入：Streamable HTTP 与旧版 SSE（`GET /sse` 事件流 + `/message?sessionId=…` JSON-RPC）。把 HTTP/JSON-RPC MCP 服务适配成与 stdio MCP 相同的 `tool.CoreTool` 形态（`mcp__server__tool`）。认证按 `Authorization=Bearer <token>` 填请求头。

## Boundary

- 叶子包：不触碰 norma SDK 内部，不依赖内部包。
- 远程工具与本地工具在 ToolSet 中同构呈现。
