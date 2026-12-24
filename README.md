# Claude Code 接入小红书评论 MCP · Inspect Xiaohongshu comments in Claude Code

[中文教程](README.zh-CN.md) · [English guide](README.en.md)

[免费注册并领取试用额度](https://onefeedapi.com/console/?utm_source=github&utm_medium=referral&utm_campaign=claude-onefeedapi&utm_content=readme_zh&capability=xiaohongshu.notes.comments.list) · [查看定价](https://onefeedapi.com/zh/pricing/?utm_source=github&utm_medium=referral&utm_campaign=claude-onefeedapi&utm_content=readme_zh) · [Sign up for trial credit](https://onefeedapi.com/en/console/?utm_source=github&utm_medium=referral&utm_campaign=claude-onefeedapi&utm_content=readme_en&capability=xiaohongshu.notes.comments.list) · [Pricing](https://onefeedapi.com/pricing/?utm_source=github&utm_medium=referral&utm_campaign=claude-onefeedapi&utm_content=readme_en)

先装插件并重启 Claude Code。让它只描述一级评论的排序和游标参数，等你选定笔记后再决定是否取数。按热门排序适合找高互动问题，按最新排序适合看发货后的反馈。

Restart Claude Code after installation. Ask for the supported comment order and cursor before choosing a note. Use popular order for prominent questions and latest order to check feedback after a shipment.

| 中文接口文档 | API reference |
|---|---|
| [小红书笔记评论](https://onefeedapi.com/zh/apis/xiaohongshu/notes/comments/list/?utm_source=github&utm_medium=referral&utm_campaign=claude-onefeedapi&utm_content=reference_zh) | [Xiaohongshu note comments](https://onefeedapi.com/apis/xiaohongshu/notes/comments/list/?utm_source=github&utm_medium=referral&utm_campaign=claude-onefeedapi&utm_content=reference_en) |
| [抖音热榜](https://onefeedapi.com/zh/apis/douyin/trends/list/?utm_source=github&utm_medium=referral&utm_campaign=claude-onefeedapi&utm_content=reference_zh) | [Douyin hot search board](https://onefeedapi.com/apis/douyin/trends/list/?utm_source=github&utm_medium=referral&utm_campaign=claude-onefeedapi&utm_content=reference_en) |

Inspect social data pricing, then plan a single page of public research. Community plugin maintained by OneFeedAPI.

```
/plugin marketplace add onefeedapi/claude-onefeedapi
/plugin install onefeedapi@onefeedapi-connectors
```

Restart the client. Node.js 20+ and npx are required. First use downloads the pinned [MCP bridge](https://www.npmjs.com/package/@onefeedapi/mcp/v/0.1.1).

Try without credentials

> Describe xiaohongshu.notes.comments.list. Show sort options and price. Do not run a live query.

> 只查抖音热榜的参数和单页限价，不执行付费请求。

Keep ONEFEED_API_KEY unset for discovery. Live operations require a dedicated restricted key in the MCP process environment. Never paste secrets into a prompt. Queries go to OneFeedAPI. Successful empty pages may use credits. Failed requests are free. Prompt instructions alone cannot enforce budgets. Keep tool approvals enabled and check receipts before retrying.

[Setup and pricing](https://onefeedapi.com/mcp/?utm_source=github&utm_medium=referral&utm_campaign=claude) · [API documentation](https://onefeedapi.com/docs/) · support@onefeedapi.com

**[Claude 研究前的费用预览](https://onefeedapi.com/integrations/claude-code/?utm_source=github&utm_medium=referral&utm_campaign=claude-onefeedapi&utm_content=field_note)**

试着问「我想查一篇小红书笔记的一级评论，需要提供哪些字段？只看参数和价格，先别查询。」

Ask Claude to identify the note input and quote one page before fetching comments.
