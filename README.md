# mcp-discord

A Discord MCP (Model Context Protocol) server that gives AI agents direct access to Discord — read messages, send messages, reply, manage reactions, threads, and more.

Built as a plugin for [agent-broker](https://github.com/thepagent/agent-broker).

## References

- Discord API library: [bwmarrin/discordgo](https://github.com/bwmarrin/discordgo)
- MCP framework: [mark3labs/mcp-go](https://github.com/mark3labs/mcp-go)

## Available Tools

| Tool | Description |
|------|-------------|
| `discord_list_channels` | List text channels in a guild |
| `discord_read_messages` | Read recent messages (includes message ID) |
| `discord_get_message` | Get a single message by ID (includes embeds) |
| `discord_send_message` | Send a message to a channel |
| `discord_reply_message` | Reply to a specific message |
| `discord_edit_message` | Edit a message |
| `discord_delete_message` | Delete a message |
| `discord_add_reaction` | Add a reaction emoji |
| `discord_remove_reaction` | Remove a reaction |
| `discord_get_reactions` | Get users who reacted with an emoji |
| `discord_pin_message` | Pin or unpin a message |
| `discord_create_thread` | Create a thread from a message |
| `discord_list_threads` | List active threads in a guild |
| `discord_send_embed` | Send a rich embed message |
| `discord_send_file` | Upload a file to a channel |
| `discord_list_attachments` | List file attachments from recent messages |
| `discord_download_attachment` | Download a Discord attachment |
| `discord_search_messages` | Search recent messages by keyword |
| `discord_channel_info` | Get detailed info about a channel |
| `discord_edit_channel_topic` | Edit a channel's topic |
| `discord_list_members` | List members of a guild |
| `discord_list_roles` | List roles in a guild |
| `discord_get_user` | Get info about a specific user |

## Installation (for agent-broker)

### Prerequisites

- [agent-broker](https://github.com/thepagent/agent-broker) deployed
- Go 1.21+
- A Discord bot token

### Step 1: Build the binary

```bash
git clone https://github.com/sadiv/mcp-discord.git
cd mcp-discord
go build -o mcp-discord-server .
```

### Step 2: Create `.env`

```bash
cat > .env << EOF
DISCORD_BOT_TOKEN=your_bot_token_here
EOF
```

### Step 3: Place binary in the agent's data volume

Copy the binary and `.env` to the PVC-backed directory so it persists across pod restarts:

```bash
kubectl cp mcp-discord-server <pod>:/home/agent/.kiro/mcp/mcp-discord-server
kubectl cp .env <pod>:/home/agent/.kiro/mcp/.env
```

### Step 4: Register the MCP server

Edit `/home/agent/.kiro/settings/mcp.json` inside the pod:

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

### Step 5: Restart the agent

```bash
kubectl rollout restart deployment/agent-broker
```

## Usage

Every message forwarded to the agent includes a context header:

```
[Discord context] channel_id=<ID> guild_id=<ID>
```

The agent uses these IDs directly with the tools.
