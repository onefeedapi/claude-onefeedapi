# Claude Code 接入小红书评论 MCP

[English](README.en.md) · [OneFeedAPI](README.md)

先装插件并重启 Claude Code。让它只描述一级评论的排序和游标参数，等你选定笔记后再决定是否取数。按热门排序适合找高互动问题，按最新排序适合看发货后的反馈。

## 示例与结果核对

安装命令需要联网。请在对应客户端或终端执行，首次配置先不填密钥。
```text
/plugin marketplace add onefeedapi/claude-onefeedapi
/plugin install onefeedapi@onefeedapi-connectors
```

> 只查看 xiaohongshu.notes.comments.list 的入参和费用，列出必填项后停止，不查询真实数据。

用于核对操作的目录字段节选，价格请读取当前回执。
```json
{
  "id": "xiaohongshu.notes.comments.list",
  "path": "/v1/xiaohongshu/notes/comments/list",
  "method": "GET"
}
```

## 相关接口与参数

- [小红书笔记评论](https://onefeedapi.com/zh/apis/xiaohongshu/notes/comments/list/?utm_source=github&utm_medium=referral&utm_campaign=claude-onefeedapi&utm_content=reference_zh)
- [抖音热榜](https://onefeedapi.com/zh/apis/douyin/trends/list/?utm_source=github&utm_medium=referral&utm_campaign=claude-onefeedapi&utm_content=reference_zh)

仅使用已授权的公开数据。样例中的记录是虚构的。实时请求可能计费，翻页前请查看单次费用并设置预算。

[免费注册并领取试用额度](https://onefeedapi.com/console/?utm_source=github&utm_medium=referral&utm_campaign=claude-onefeedapi&utm_content=guide_zh&capability=xiaohongshu.notes.comments.list) · [查看定价](https://onefeedapi.com/zh/pricing/?utm_source=github&utm_medium=referral&utm_campaign=claude-onefeedapi&utm_content=guide_zh)
