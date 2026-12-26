# anysearch

[AnySearch](https://www.anysearch.com) 提供实时网页搜索、网页内容提取和面向开发者/AI Agent 的集成能力。

本仓库用于记录 AnySearch 搜索 API 的最小使用示例与说明。

## API 概览

- Base URL：`https://api.anysearch.com`
- 端点：
  - `POST /v1/search` — 实时搜索
  - `GET /v1/sub-domains` — 发现垂类能力标签和参数
  - `POST /v1/extract` — 提取结构化网页内容

## 快速开始

匿名请求（按 IP 有免费额度）：

```bash
curl -X POST https://api.anysearch.com/v1/search \
  -H "Content-Type: application/json" \
  -d '{
    "query": "Go 1.26 release notes",
    "max_results": 10
  }'
```

使用 API Key：

```bash
curl -X POST https://api.anysearch.com/v1/search \
  -H "Authorization: Bearer YOUR_ANYSEARCH_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "Go 1.26 release notes",
    "tag": "code.doc",
    "params": {"library": "golang"},
    "max_results": 10
  }'
```

调用成功时返回 HTTP 200 且 `code == 0`：

```json
{
  "code": 0,
  "message": "success",
  "request_id": "<SEARCH_REQUEST_ID>",
  "data": {
    "results": [
      {
        "title": "Go 1.26 Release Notes",
        "url": "https://go.dev/doc/go1.26",
        "snippet": "The latest Go release, version 1.26, arrives in February 2026 ..."
      }
    ],
    "metadata": {
      "total_results": 3,
      "search_time_ms": 4038
    }
  }
}
```

## 文档

- [快速开始](https://www.anysearch.com/docs/quick-start)
- [认证](https://www.anysearch.com/docs/auth)
- [API 端点](https://www.anysearch.com/docs/api-endpoints)
- [用量与限流](https://www.anysearch.com/docs/usage-and-rate-limits)
- [MCP Server 安装](https://www.anysearch.com/docs/mcp-install)
