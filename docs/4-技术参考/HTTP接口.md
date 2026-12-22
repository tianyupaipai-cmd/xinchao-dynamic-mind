# HTTP 接口

除 `/health` 与 OAuth 发现/授权端点外，业务 API 都要求：

```http
Authorization: Bearer <SERVICE_TOKEN>
```

| 方法 | 路径 | 作用 |
| --- | --- | --- |
| `GET` | `/health` | 健康状态与版本 |
| `GET` | `/v1/state` | 读取完整动态状态 |
| `GET` | `/v1/intent` | 读取当前意图 |
| `GET` | `/v1/breath-context` | 获取紧凑梦境余韵 |
| `GET` | `/v1/context` | 获取 Context Envelope |
| `POST` | `/v1/settle` | 执行状态结算 |
| `POST` | `/v1/conversation-event` | 写入一次明确互动事件 |
| `POST` | `/v1/heartbeat` | 只刷新在场时间，不上传聊天正文 |
| `POST` | `/v1/handoff-note` | 保存短期交接摘要 |
| `POST` | `/v1/drive-feedback` | 管理端受控反馈接口 |
| `GET` | `/v1/now` | 「此刻」块：几行驱力、情绪、身体，给词不给数 |
| `POST` `DELETE` `GET` | `/v1/now-lines` | 外接一行：别的系统往此刻里挂一行 |
| `GET` `POST` | `/v1/body` | 脉：此刻心跳、呼吸、体温；POST 报临时偏移 |
| `GET` | `/v1/drives` | 此刻情绪的词 + 每股驱力的短名、档位、来由（不给小数） |
| `POST` | `/v1/call` | 宿主报通话开始 / 结束 / 睡觉模式，驱力提示据此先攒着 |
| `POST` | `/v1/drive-memory` | 记忆来由插拔口：你自己的记忆系统浮现一条记忆、勾动某股驱力时调，`{ drive, text, date?, id?, driveDelta? }`，此刻里那股驱力会带上「想起 …」 |
| `GET` | `/v1/dashboard/snapshot` | 默认脱敏的可视化状态投影 |
| `GET` | `/v1/dashboard/timeline` | 结构化变化时间线（无正文） |
| `GET` | `/v1/dashboard/days` | 每日小账，一天一行，给年轮用（无正文） |
| `GET` | `/v1/dashboard/connect` | 多端接入能力清单（无凭据） |
| `POST` | `/mcp` | Streamable HTTP MCP |
