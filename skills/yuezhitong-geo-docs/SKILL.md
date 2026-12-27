---
name: yuezhitong-geo-docs
description: 通过 MCP 读取越智通 GEO（yuezhitong.com）的接口文档（REST 端点、MCP 用法、错误模型、限流、OAuth/scope、版本弃用、沙箱），免登录。当用户要接越智通 GEO 接口、查限流或错误码、看版本策略时使用。
version: 1.0.0
---

# yuezhitong-geo-docs · 越智通 GEO 文档面 MCP

## 何时使用 / When to use

- 要接越智通 GEO 的 REST / MCP 接口，需要端点、字段、错误模型、限流配额的定义；
- 需要确认 OAuth 用法、版本弃用策略或沙箱；
- 手头只有一个 MCP 客户端，想直接把文档读进上下文。

## 输入 / Input

| 参数 | 类型 | 可选值 |
|---|---|---|
| `section` | string | `all`（默认）/ `auth` / `mcp` / `errors` / `limits` / `versioning` / `sandbox` |

## 输出 / Output

Markdown 文本（对应小节），外加 `resources/list` 返回的两个资源：
`https://yuezhitong.com/docs` 与 `https://yuezhitong.com/llms.txt`（用 `resources/read` 取正文）。

## 示例 / Example

```bash
curl -sS -X POST https://docs.yuezhitong.com/mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-06-18' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"geo_docs","arguments":{"section":"limits"}}}'
```

- 文档面主机：`https://docs.yuezhitong.com/mcp`（同源别名 `https://yuezhitong.com/docs/mcp`；serverInfo = `viettrithong-geo-docs`）
- 产品面主机（执行动作的 7 个工具）：`https://mcp.yuezhitong.com/mcp`（别名 `https://yuezhitong.com/mcp`）
- 人类可读文档：https://yuezhitong.com/docs ｜ 发现：https://yuezhitong.com/.well-known/mcp.json

## 错误模型

JSON-RPC error：`-32601` 未知方法、`-32602` 参数不对（附 `data.field` / `data.available_tools`）、
`-32700` 解析失败、`-32603` 内部错误。限流：`429`，每 IP 每小时 30 次。
