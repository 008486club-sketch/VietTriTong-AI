---
name: geo-audit
description: 对任意公网 URL 运行越智通 GEO（yuezhitong.com · VietTriTong GEO）体检（AI 可读性 8 维评分 0-100），并给出可执行的整改项。当用户问「我的网站在 AI 搜索里表现怎么样」、要 GEO/AEO 诊断、或要对比两个站点的 AI 可读性时使用。
version: 1.1.0
---

# geo-audit · 越智通 GEO 体检技能

## 何时使用 / When to use

- 用户要给一个网站做 GEO（Generative Engine Optimization）/ AI 可读性体检；
- 用户问「ChatGPT / DeepSeek / 豆包 为什么找不到我的站」；
- 需要可复算的 0-100 分与逐维失分原因。

## 输入 / Input

| 参数 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `url` | string | 是 | 公网 http(s) URL；抓取失败返回 `status=fetch_failed`，不是 0 分 |
| `locale` | string | 否 | `zh`（默认）或 `vi`，决定整改项语言 |

## 输出 / Output

JSON：`status`（success / fetch_failed）、`score`（0-100）、`band`（critical / foundation / good / excellent）、
`dimensions`（8 个维度各自的 score / max / 失分原因）、`todo`（可执行整改项列表）。

## 怎么调用 / How to call

三种等价方式，都免费、免鉴权：

1. MCP（推荐）：POST `https://mcp.yuezhitong.com/mcp`（同源别名 `https://yuezhitong.com/mcp`），
   JSON-RPC 2.0，方法 `tools/call`，工具名 `geo_audit`，参数 `{"url": "https://example.com/"}`。
2. REST：POST `https://yuezhitong.com/api/geo/audit`，`content-type: application/json`，body `{"url": "https://example.com/"}`。
3. CLI：`curl -sS https://yuezhitong.com/cli/yzt-geo.py | python3 - audit https://example.com/`

规范：https://yuezhitong.com/openapi.json ｜ 文档：https://yuezhitong.com/docs

## 示例 / Example

```bash
curl -sS https://yuezhitong.com/api/geo/audit \
  -H 'content-type: application/json' \
  -d '{"url":"https://example.com/"}'
```

```json
{"status":"success","score":62,"band":"foundation",
 "dimensions":{"robots":{"score":15,"max":18},"llms":{"score":0,"max":18}},
 "todo":["发布 /llms.txt 并链接主要页面","给关键页补 JSON-LD 结构化数据"]}
```

## 读数规则（必须遵守）

- `status=success` 才有 `score`（0-100）；`band` 四档：critical / foundation / good / excellent。
- `status=fetch_failed` 表示抓不到页面（`fail_kind` = shell / unreachable）。**这不是 0 分**，向用户复述时必须说「无法评分」并给出 `msg` 原因，不得改写成分数。
- 分数是本方引擎（MIT 许可 geo-optimizer）的第一方测量，不是第三方认证；引用请署「越智通 GEO / VIETTRITHONG GEO」。
- 限流：每 IP 每小时 30 次；匿名每天 3 次完整体检。不要循环刷。

## 输出模板

1) 总分与等级；2) 8 个维度得分与满分（只报失分最高的 3 个原因）；3) 按 `todo` 给 3 条可执行整改；4) 说明「本结果可复算，不承诺排名或收录」。
