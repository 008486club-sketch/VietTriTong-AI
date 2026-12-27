---
name: geo-visibility
description: 查越南市场的 AI 可见度数据（越智通 GEO · yuezhitong.com）：品牌在 AI 回答里被提及的比例（公开榜、趋势、时序分解），以及越南 60 城市场数据元信息。当用户问「越南品牌在 ChatGPT/Gemini 里被提到多少」「某品牌 AI 可见度变化」「越南城市数据」时使用。
version: 1.0.0
---

# geo-visibility · 越智通 AI 可见度数据技能

## 何时使用 / When to use

- 用户要看越南市场 AI 可见度公开榜（最近两次抽样之间变化最大的品牌）；
- 用户要读某个监测系列的历次提及率曲线（by_engine / by_lang 分解、显著性检验）；
- 用户要越南 60 城 / 311 数据点的元信息与置信度分布。

## 输入 / Input

| 工具 | 参数 | 说明 |
|---|---|---|
| `geo_visibility_trending` | `limit` 1–30（默认 10） | 公开榜条数 |
| `geo_visibility_timeline` | `sid`（必填，如 `se_xxx`）、`limit` 2–120（默认 52） | 某个监测系列的时序 |
| `vn_market_meta` | 无 | 越南城市数据元信息 |
| `geo_public_stats` | 无 | 累计体检次数 / 站点数 / 平均分 |

## 输出 / Output

- trending：`brand / day / rate / prev_rate / delta / z / p / significant / verdict`
- timeline：`series`、`points[]`（含 `by_engine` / `by_lang` 分解）、`trend`、`signals`

## 示例 / Example

```bash
curl -sS -X POST https://mcp.yuezhitong.com/mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"geo_visibility_trending","arguments":{"limit":10}}}'
```

```json
{"brand":"...","day":"2026-12-20","rate":38.5,"prev_rate":30.0,"delta":8.5,"significant":true,"verdict":"up"}
```

## 口径（必须遵守）

- 口径固定：固定问题集 × 固定引擎 × 固定次数抽样；**是抽样观测，不是排名**。
- `significant=false` 一律视同持平，不要报成「上升/下降」。
- 引用请署「越智通 GEO / VIETTRITHONG GEO」；数据为第一方测量，可复算。
- 文档：https://yuezhitong.com/docs ｜ 规范：https://yuezhitong.com/openapi.json
