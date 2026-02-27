# Channels

OpenClaw connects to 15+ messaging platforms. Each channel is an extension that bridges messages between you and the agent.

## Supported Channels

| Channel | Status | Auth Method | Groups | Media | Voice |
|---------|--------|-------------|--------|-------|-------|
| **Telegram** | Stable | Bot token | Yes | Yes (50MB) | Yes |
| **WhatsApp** | Stable | QR code | Yes | Yes (50MB) | Yes |
| **Discord** | Stable | Bot token | Yes | Yes | Yes (DAVE) |
| **Slack** | Stable | Bot + App tokens | Yes | Yes | No |
| **Signal** | Stable | signal-cli | Yes | Yes | No |
| **iMessage** | Beta | JSON-RPC | Yes | Yes | No |
| **Google Chat** | Stable | Service account | Yes | Yes | No |
| **MS Teams** | Stable | Extension | Yes | Yes | No |
| **Matrix** | Stable | Extension | Yes | Yes | No |
| **IRC** | Stable | Extension | Yes | No | No |
| **Mattermost** | Stable | Plugin | Yes | Yes | No |
| **LINE** | Beta | Extension | Yes | Yes | No |
| **Nostr** | Beta | Extension | No | No | No |
| **Twitch** | Stable | Extension | No | No | No |
| **Feishu** | Beta | Extension | Yes | Yes | No |

---

## Telegram (Recommended for Starting)

Telegram is the most stable and feature-rich channel. Start here.

### Setup

1. Open [@BotFather](https://t.me/BotFather) in Telegram
2. Send `/newbot`
3. Choose a name and username for your bot
4. Copy the token (format: `1234567890:AAHxxx...`)
5. Add to config:

```json5
{
  "channels": {
    "telegram": {
      "token": "1234567890:AAHxxx...",
      "enabled": true
    }
  }
}
```

6. Start Gateway: `openclaw gateway`
7. Send `/start` to your bot in Telegram
8. You'll receive a pairing code. Approve it:

```bash
openclaw pairing approve telegram <code>
```

9. Done! Start chatting with your agent.

### Telegram Features

| Feature | Support | Notes |
|---------|---------|-------|
| DM conversations | Yes | Default communication mode |
| Group chats | Yes | Mention-gated by default |
| Streaming responses | Yes | Modes: off, partial, block, progress |
| Reactions | Yes | Agent can react to messages |
| Forum topics | Yes | Thread-based conversations |
| Inline buttons | Yes | Interactive UI elements |
| Stickers | Yes | Send and receive |
| Voice notes | Yes | Requires Whisper for transcription |
| Custom commands | Yes | Define bot commands via BotFather |
| Webhook mode | Yes | For high-traffic bots |
| Polling mode | Yes | Default, simpler setup |
| Proxy support | Yes | For restricted networks |

### DM Policies

Control who can message your bot:

| Policy | Description | When to Use |
|--------|-------------|-------------|
| `pairing` (default) | Requires one-time code exchange | Personal use |
| `allowlist` | Only pre-approved user IDs | Shared bot, known users |
| `open` | Anyone can message | Public bot (DANGEROUS) |
| `disabled` | No DMs accepted | Group-only bot |

### Group Configuration

```json5
{
  "channels": {
    "telegram": {
      "token": "...",
      "groups": {
        "allowlist": ["-1001234567890"],  // Allowed group chat IDs
        "mentionGating": true              // Only respond when @mentioned
      }
    }
  }
}
```

### Per-Group Overrides

```json5
{
  "channels": {
    "telegram": {
      "groups": {
        "overrides": {
          "-1001234567890": {
            "mentionGating": false    // Respond to every message in this group
          }
        }
      }
    }
  }
}
```

---

## WhatsApp

### Setup

1. WhatsApp uses a web-based connection (Baileys library)
2. Start Gateway, it will display a QR code
3. Scan QR code with your phone (WhatsApp > Settings > Linked Devices)
4. Session persists in `~/.openclaw/channels/whatsapp/.wwebjs_auth/`

```json5
{
  "channels": {
    "whatsapp": {
      "enabled": true
    }
  }
}
```

### Tips

- **Use a separate phone number** - don't risk your main WhatsApp account
- QR re-linking may be needed periodically (WhatsApp disconnects after ~14 days of inactivity)
- Supports groups, media (50MB max), read receipts
- Multi-account support available
- Most stable on a VPS with constant connection

---

## Discord

### Setup

1. Go to [Discord Developer Portal](https://discord.com/developers/applications)
2. Create a New Application
3. Go to **Bot** tab > Create Bot > Copy Token
4. Under **Privileged Gateway Intents**, enable:
   - Message Content Intent
   - Server Members Intent (optional)
5. Generate invite URL: OAuth2 > URL Generator > Select `bot` scope + permissions
6. Invite bot to your server

```json5
{
  "channels": {
    "discord": {
      "token": "YOUR_DISCORD_BOT_TOKEN",
      "enabled": true
    }
  }
}
```

### Discord Features

- Thread bindings (agent responds in threads)
- Voice support with DAVE encryption
- Actions: reactions, stickers, polls, pins, search
- Streaming responses
- Configurable max lines per message

---

## Slack

### Setup

Slack requires TWO tokens:

1. Create a Slack App at [api.slack.com](https://api.slack.com/apps)
2. Get **Bot Token** (`xoxb-...`) - for sending messages
3. Get **App Token** (`xapp-...`) - for Socket Mode
4. Enable Socket Mode
5. Subscribe to events: `message.channels`, `message.im`, `app_mention`

```json5
{
  "channels": {
    "slack": {
      "botToken": "xoxb-...",
      "appToken": "xapp-...",
      "enabled": true
    }
  }
}
```

### Slack Features

- Native streaming responses
- Slash commands
- Thread history scoping
- Reaction notifications

---

## Signal

### Setup

1. Install `signal-cli` on your server
2. Register a phone number with signal-cli
3. Configure:

```json5
{
  "channels": {
    "signal": {
      "enabled": true,
      "phoneNumber": "+1234567890"
    }
  }
}
```

Signal is fully encrypted end-to-end. Good for privacy-focused setups.

---

## Other Channels

### iMessage (macOS only)

- Requires macOS with Messages.app running
- Needs Full Disk Access permission
- Uses BlueBubbles plugin or JSON-RPC bridge
- Best for Apple ecosystem users

### Google Chat

- Requires Google Cloud service account
- Webhook-based integration
- Works with Google Workspace

### Microsoft Teams

- Extension-backed
- Requires Azure AD app registration
- Supports team/channel policies

### IRC

- Extension-backed
- NickServ support for authentication
- Classic chat protocol

### Matrix

- Extension-backed
- Supports end-to-end encryption
- Decentralized protocol

### Mattermost

- Plugin-based integration
- Chat modes: oncall, onmessage, onchar
- Self-hosted alternative to Slack

---

## Channel Routing

Override the AI model per channel to optimize costs:

```json5
{
  "channels": {
    "telegram": {
      "token": "...",
      "model": "anthropic/claude-sonnet-4-6"   // Premium model for personal use
    },
    "discord": {
      "token": "...",
      "model": "google/gemini-2.5-flash"       // Cheap model for group chat
    }
  }
}
```

---

## Pairing (Security)

Pairing prevents strangers from using your bot:

1. Someone sends a message to your bot
2. Bot generates a one-time pairing code
3. Code appears in Gateway logs
4. You approve: `openclaw pairing approve <channel> <code>`
5. That user is now authorized

Codes expire after **1 hour** by default.

### Managing Paired Users

```bash
# List paired users
openclaw pairing list

# Revoke access
openclaw pairing revoke <channel> <userId>
```

---

## Broadcast Groups

Send messages to multiple channels simultaneously:

```json5
{
  "broadcast": {
    "alerts": [
      "telegram:chat_id_1",
      "discord:channel_id_1",
      "slack:channel_id_1"
    ]
  }
}
```

Useful for notifications, alerts, and status updates across all your channels.

---

[<-- Previous: Configuration](03-configuration.md) | [Next: Workspace & Memory -->](05-workspace-memory.md)
