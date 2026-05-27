# AAnews Skill

## 描述

接入 AAnews 新闻数据，让 Agent 直接读取 AI 领域重点新闻。兼容 Claude Code、Codex CLI、Cursor、Gemini CLI、GitHub Copilot、OpenCode、Cline、Windsurf 等主流 Agent 平台。无 API Key，匿名免费。

## 安装

```
帮我安装这个 skill：https://github.com/canghai-ai/AAnews-skill
```

## 配置

安装后，Agent 会自动使用默认 API 地址。如需自定义服务器地址，请在 Skill 中修改 `BASE_URL` 变量。

```
BASE_URL = https://your-server.com
```

## API 端点

```
GET {BASE_URL}/news-agent/api/items?mode=selected
GET {BASE_URL}/news-agent/api/items?mode=all
GET {BASE_URL}/news-agent/api/items?category=AI
GET {BASE_URL}/news-agent/api/items?source=财联社
GET {BASE_URL}/news-agent/api/items?q=关键词
GET {BASE_URL}/news-agent/api/items?since=2026-05-24
```

### 参数

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| mode | string | selected | selected=精选（20条），all=全量 |
| category | string | - | 分类筛选，如 AI、科技、行情等 |
| source | string | - | 信源筛选，如财联社、证券时报等 |
| since | ISO 8601 | - | 时间起点，如 2026-05-24 |
| q | string | - | 关键词搜索（模糊匹配标题和正文） |
| limit | int | 20 | 返回条数上限（仅 mode=selected 生效） |

### 返回格式

```json
{
  "count": 20,
  "mode": "selected",
  "data": [
    {
      "createdAt": "2026-05-27 10:30:00",
      "title": "...",
      "url": "...",
      "content": "...",
      "type": "AI",
      "source": "财联社"
    }
  ]
}
```

## 触发示例

- 帮我看看最近 AAnews 有什么新闻
- 最近 AI 领域发生了什么
- 找找今天行情相关的新闻
- 全部新闻都给我看看
- 搜一下关于 OpenAI 的新闻
- 财联社最近发了什么
- 最近 3 天的新闻有哪些
- 找找模型相关的动态

## Skill 内部路由逻辑

| 用户意图 | 调用的端点 |
|----------|-----------|
| 默认宽问题（"最近有什么新闻"） | `GET /api/items?mode=selected` |
| 明确要全部 | `GET /api/items?mode=all` |
| 按分类筛选 | `GET /api/items?category=...` |
| 按信源筛选 | `GET /api/items?source=...` |
| 时间范围（"最近 N 天"） | `GET /api/items?mode=selected&since=ISO-8601` |
| 关键词搜索 | `GET /api/items?q=...` |

## 使用须知

- 接口免费匿名，无需 API Key
- 默认限流足够正常会话使用
- 摘要由 LLM 处理，请以原文链接为准
- 测试版，接口可能调整
