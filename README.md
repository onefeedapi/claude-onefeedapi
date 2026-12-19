# OneFeedAPI for Claude Code

Inspect social data pricing, then plan a single page of public research. Community plugin maintained by OneFeedAPI.

```
/plugin marketplace add onefeedapi/claude-onefeedapi
/plugin install onefeedapi@onefeedapi-connectors
```

Restart the client. Node.js 20+ and npx are required. First use downloads the pinned [MCP bridge](https://www.npmjs.com/package/@onefeedapi/mcp/v/0.1.1).

Try without credentials

> Describe xiaohongshu.notes.comments.list. Show sort options and price. Do not run a live query.

> 只查抖音热榜的参数和单页限价，不执行付费请求。

Keep ONEFEED_API_KEY unset for discovery. Live operations require a dedicated restricted key in the MCP process environment. Never paste secrets into a prompt. Queries go to OneFeedAPI. Empty results and some failures can incur charges. Prompt instructions alone cannot enforce budgets. Keep tool approvals enabled and check receipts before retrying.

[Setup and pricing](https://onefeedapi.com/mcp/?utm_source=github&utm_medium=referral&utm_campaign=claude) · [API documentation](https://onefeedapi.com/docs/) · support@onefeedapi.com

**[Claude 研究前的费用预览](https://onefeedapi.com/integrations/claude-code/?utm_source=github&utm_medium=referral&utm_campaign=claude-onefeedapi&utm_content=field_note)**

试着问「我想查一篇小红书笔记的一级评论，需要提供哪些字段？只看参数和价格，先别查询。」

Ask Claude to identify the note input and quote one page before fetching comments.
