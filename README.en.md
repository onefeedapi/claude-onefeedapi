# Inspect Xiaohongshu comments in Claude Code

[简体中文](README.zh-CN.md) · [OneFeedAPI](README.md)

Restart Claude Code after installation. Ask for the supported comment order and cursor before choosing a note. Use popular order for prominent questions and latest order to check feedback after a shipment.

## Try the example and check the result

Installation requires network access. Run in the matching client or shell. Leave the API key unset during discovery.
```text
/plugin marketplace add onefeedapi/claude-onefeedapi
/plugin install onefeedapi@onefeedapi-connectors
```

> Describe xiaohongshu.notes.comments.list and its price. List the required inputs and stop before fetching live records.

Catalog excerpt for identifying the operation. Read the current quote before running it.
```json
{
  "id": "xiaohongshu.notes.comments.list",
  "path": "/v1/xiaohongshu/notes/comments/list",
  "method": "GET"
}
```

## Endpoint reference

- [Xiaohongshu note comments](https://onefeedapi.com/apis/xiaohongshu/notes/comments/list/?utm_source=github&utm_medium=referral&utm_campaign=claude-onefeedapi&utm_content=reference_en)
- [Douyin hot search board](https://onefeedapi.com/apis/douyin/trends/list/?utm_source=github&utm_medium=referral&utm_campaign=claude-onefeedapi&utm_content=reference_en)

Use only public data you are authorized to process. Sample records are fictional. Live calls may incur charges. Review the price and set a budget before requesting another page.

[Sign up for trial credit](https://onefeedapi.com/en/console/?utm_source=github&utm_medium=referral&utm_campaign=claude-onefeedapi&utm_content=guide_en&capability=xiaohongshu.notes.comments.list) · [Pricing](https://onefeedapi.com/pricing/?utm_source=github&utm_medium=referral&utm_campaign=claude-onefeedapi&utm_content=guide_en)
