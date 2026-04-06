# mcp-discord

> ⚠️ **實驗性專案** — 僅在 [agent-broker](https://github.com/thepagent/agent-broker) 環境下測試過，請自行評估風險。

為 AI agent 提供直接操作 Discord 的能力，包含讀取訊息、發送訊息、回覆、管理反應、討論串等功能。

作為 [agent-broker](https://github.com/thepagent/agent-broker) 的外掛使用。

## 參考來源

- Discord API：[bwmarrin/discordgo](https://github.com/bwmarrin/discordgo)
- MCP 框架：[mark3labs/mcp-go](https://github.com/mark3labs/mcp-go)

## 可用工具

| 工具 | 說明 |
|------|------|
| `discord_list_channels` | 列出伺服器的文字頻道 |
| `discord_read_messages` | 讀取頻道最新訊息（含訊息 ID） |
| `discord_get_message` | 取得單則訊息（含 embed 內容） |
| `discord_send_message` | 發送訊息到頻道 |
| `discord_reply_message` | 回覆指定訊息 |
| `discord_edit_message` | 編輯訊息 |
| `discord_delete_message` | 刪除訊息 |
| `discord_add_reaction` | 新增表情反應 |
| `discord_remove_reaction` | 移除表情反應 |
| `discord_get_reactions` | 取得對訊息反應的使用者 |
| `discord_pin_message` | 釘選或取消釘選訊息 |
| `discord_create_thread` | 從訊息建立討論串 |
| `discord_list_threads` | 列出伺服器的活躍討論串 |
| `discord_send_embed` | 發送 embed 訊息 |
| `discord_send_file` | 上傳檔案到頻道 |
| `discord_list_attachments` | 列出頻道最近訊息的附件 |
| `discord_download_attachment` | 下載 Discord 附件 |
| `discord_search_messages` | 以關鍵字搜尋訊息 |
| `discord_channel_info` | 取得頻道詳細資訊 |
| `discord_edit_channel_topic` | 編輯頻道主題 |
| `discord_list_members` | 列出伺服器成員 |
| `discord_list_roles` | 列出伺服器身分組 |
| `discord_get_user` | 取得使用者資訊 |

## 與 agent-broker 共用的資源

agent-broker 已建立的資源可直接複用：

| 資源 | 名稱 | 用途 |
|------|------|------|
| Secret | `agent-broker` | `discord-bot-token` 欄位，作為 `.env` 的 `DISCORD_TOKEN` |
| PVC | `agent-broker` | 將 binary 放置於 `/home/agent/.kiro/mcp/mcp-discord-server` |

## 安裝方式（搭配 agent-broker）

### 前置需求

- 已部署 [agent-broker](https://github.com/thepagent/agent-broker)
- Go 1.21+
- Discord bot token

### 步驟一：編譯 binary

```bash
git clone https://github.com/Sadivo/mcp-discord.git
cd mcp-discord
go build -o mcp-discord-server .
```

### 步驟二：建立 `.env`

```bash
cat > .env << EOF
DISCORD_TOKEN=your_bot_token_here
EOF
```

### 步驟三：將 binary 複製到 PVC

```bash
kubectl cp mcp-discord-server <pod>:/home/agent/.kiro/mcp/mcp-discord-server
kubectl cp .env <pod>:/home/agent/.kiro/mcp/.env
```

### 步驟四：註冊 MCP server

編輯 pod 內的 `/home/agent/.kiro/settings/mcp.json`：

```json
{
  "mcpServers": {
    "mcp-discord": {
      "command": "sh",
      "args": [
        "-c",
        "set -a && . /home/agent/.kiro/mcp/.env && exec /home/agent/.kiro/mcp/mcp-discord-server"
      ]
    }
  }
}
```

### 步驟五：重啟 agent

```bash
kubectl rollout restart deployment/agent-broker
```

## 使用方式

每則轉發給 agent 的訊息都會包含 context header：

```
[Discord context] channel_id=<ID> guild_id=<ID>
```

Agent 可直接使用這些 ID 呼叫工具。

## 相關專案

- [agent-broker](https://github.com/thepagent/agent-broker) — 本 MCP server 所擴充的主要 Discord bot
- [cron-sidecar](https://github.com/Sadivo/cron-sidecar) — 使用本 MCP server 的排程 sidecar

---

## AI 助理部署提示詞

> 將以下內容貼給 AI 助理即可協助部署。

```
Please deploy https://github.com/Sadivo/mcp-discord as an MCP server for the existing agent-broker Kubernetes deployment. The Discord bot token is in the "agent-broker" secret under key "discord-bot-token". Place the binary on the shared PVC at /home/agent/.kiro/mcp/. Refer to the README for details.
```
