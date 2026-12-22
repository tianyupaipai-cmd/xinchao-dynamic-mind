# 远程 MCP

在 `.env` 中启用：

```env
MCP_ENABLED=true
OAUTH_ENABLED=true
OAUTH_PUBLIC_BASE_URL=https://xinchao.example.com
OAUTH_APPROVAL_TOKEN=至少16位的独立授权口令
```

远程 MCP 地址：

```text
https://xinchao.example.com/mcp
```

支持动态客户端注册的客户端不需要手动填写 Client ID 或 Client Secret。授权口令只在你自己的授权页面输入，不要写入客户端 URL、仓库或截图。

### MCP 工具

| 工具 | 作用 |
| --- | --- |
| `xinchao_context` | 获取当前动态短态和近期连续性；同一窗口首次启动默认只交付一次 |
| `xinchao_event` | 回传一次明确互动及有界窗口状态；`event_id` 用于幂等 |
| `xinchao_handoff_note` | 保存限时近期进度摘要，不保存整段聊天原文 |

`session_id` 是可选覆盖值。正常情况下服务端会使用 MCP 连接自带的稳定窗口 ID。
