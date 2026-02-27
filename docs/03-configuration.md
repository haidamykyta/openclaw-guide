# Configuration

## Config File

**Location:** `~/.openclaw/openclaw.json`

**Format:** JSON5 (supports comments, trailing commas, unquoted keys)

If the file doesn't exist, OpenClaw uses safe defaults. Run `openclaw onboard` for interactive setup.

---

## Full Config Structure

```json5
{
  // Agent settings
  "agent": {
    "model": "anthropic/claude-sonnet-4-6",  // Default LLM model
    "name": "Clawd",                          // Agent display name
    "emoji": "lobster",                        // Agent emoji
    "theme": "helpful assistant",              // Personality theme
    "avatar": "https://example.com/avatar.png" // Avatar URL
  },

  // Multi-agent defaults
  "agents": {
    "defaults": {
      "memorySearch": {
        "enabled": true                        // Enable semantic memory search
      }
    }
  },

  // Channel configurations
  "channels": {
    "telegram": {
      "token": "123456:ABC-DEF...",
      "enabled": true
    },
    "whatsapp": {
      "enabled": false
    },
    "discord": {
      "token": "YOUR_DISCORD_BOT_TOKEN",
      "enabled": false
    }
  },

  // Session management
  "session": {
    "dmScope": "per-channel-peer",   // Isolate DMs per user
    "resetMode": "idle",              // Reset after inactivity
    "idleTimeout": "24h",            // Idle timeout duration
    "compaction": {
      "memoryFlush": true             // Save important facts before compressing
    }
  },

  // Memory configuration
  "memory": {
    "enabled": true,
    "memorySearch": {
      "enabled": true
    }
  },

  // Tool access control
  "tools": {
    "exec": {
      "enabled": true,
      "host": "sandbox"              // sandbox | gateway | full
    },
    "browser": {
      "enabled": true,
      "defaultProfile": "openclaw",
      "executablePath": "/usr/bin/chromium"
    },
    "file": {
      "enabled": true
    }
  },

  // Automation
  "cron": [],                         // Scheduled jobs (see Automation guide)
  "heartbeat": {
    "enabled": true,
    "interval": "30m"
  },

  // Gateway settings
  "gateway": {
    "port": 18789,                    // WebSocket API port
    "auth": {
      "mode": "token",               // token | password | trusted-proxy
      "token": "your-secret-token"
    }
  },

  // Sandboxing
  "sandbox": {
    "enabled": true,
    "mode": "non-main",              // off | non-main | all
    "scope": "session"               // session | agent | shared
  },

  // Model failover
  "models": {
    "failover": [
      "google/gemini-2.5-flash",
      "deepseek/deepseek-v3"
    ]
  }
}
```

---

## Key Configuration Reference

### Agent Settings

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `agent.model` | string | - | Default LLM model (e.g., `anthropic/claude-sonnet-4-6`) |
| `agent.name` | string | `"Clawd"` | Display name |
| `agent.emoji` | string | - | Agent emoji identifier |
| `agent.theme` | string | - | Personality theme |
| `agent.avatar` | string | - | Avatar URL |

### Session Settings

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `session.dmScope` | string | `"main"` | DM isolation mode |
| `session.resetMode` | string | - | When to reset: `"daily"`, `"idle"` |
| `session.idleTimeout` | string | - | Idle timeout (e.g., `"24h"`) |
| `session.compaction.memoryFlush` | bool | false | Save facts before compacting |

**dmScope options:**
| Value | Behavior |
|-------|----------|
| `"main"` | All DMs in one session (UNSAFE for multi-user) |
| `"per-channel-peer"` | Each user gets isolated session (RECOMMENDED) |
| `"per-agent"` | Isolation by agent |
| `"per-account-channel-peer"` | Full isolation |

### Tool Settings

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `tools.exec.enabled` | bool | true | Enable shell commands |
| `tools.exec.host` | string | `"sandbox"` | Execution environment |
| `tools.browser.enabled` | bool | false | Enable browser automation |
| `tools.browser.defaultProfile` | string | `"openclaw"` | Browser profile |
| `tools.file.enabled` | bool | true | Enable file read/write |

### Gateway Settings

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `gateway.port` | number | 18789 | WebSocket API port |
| `gateway.auth.mode` | string | - | Auth mode: `token`, `password`, `trusted-proxy` |
| `gateway.auth.token` | string | - | Authentication token |

### Sandbox Settings

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `sandbox.enabled` | bool | false | Enable sandboxing |
| `sandbox.mode` | string | `"non-main"` | When to sandbox: `off`, `non-main`, `all` |
| `sandbox.scope` | string | `"session"` | Container scope: `session`, `agent`, `shared` |

---

## JSON5 Features

```json5
{
  // Comments are allowed (single-line)
  /* Block comments too */

  "key": "value",     // Trailing commas are OK

  // Unquoted keys work
  unquotedKey: "value",

  // Multi-line strings
  "long": "This is a \
           multi-line string",

  // Hex numbers
  "color": 0xFF0000,

  // Infinity and NaN
  "inf": Infinity,
}
```

---

## $include Directive

Split your config across multiple files for organization:

```json5
// ~/.openclaw/openclaw.json (main config)
{
  "agent": { "model": "anthropic/claude-sonnet-4-6" },
  "$include": [
    "./channels.json",    // Channel tokens
    "./secrets.json"      // API keys (gitignored)
  ]
}

// ~/.openclaw/channels.json
{
  "channels": {
    "telegram": { "token": "123:ABC", "enabled": true }
  }
}

// ~/.openclaw/secrets.json
{
  "gateway": {
    "auth": { "token": "my-secret" }
  }
}
```

---

## Environment Variables

| Variable | Description |
|----------|-------------|
| `OPENCLAW_HOME` | Override home directory (default: `~/.openclaw/`) |
| `OPENCLAW_STATE_DIR` | Override state directory |
| `OPENCLAW_CONFIG_PATH` | Custom config file path |
| `ANTHROPIC_API_KEY` | Anthropic API key |
| `OPENAI_API_KEY` | OpenAI API key |
| `GOOGLE_API_KEY` | Google/Gemini API key |

---

## Hot Reload

OpenClaw watches the config file for changes. Behavior depends on mode:

| Mode | Behavior |
|------|----------|
| `"hybrid"` (default) | Hot reload when possible, restart for breaking changes |
| `"hot"` | Always hot reload |
| `"restart"` | Always restart Gateway |
| `"off"` | Manual restart required (`openclaw gateway restart`) |

---

## Config Validation

Config is strictly validated against a schema:
- Unknown keys = **rejected**
- Wrong types = **rejected**
- Invalid values = **rejected**
- Gateway refuses to start with invalid config

Check your config:
```bash
openclaw doctor
```

---

## Configuration Examples

### Minimal (just works)

```json5
{
  "agent": {
    "model": "anthropic/claude-sonnet-4-6"
  }
}
```

### Budget Setup (Telegram + Free Model)

```json5
{
  "agent": {
    "model": "google/gemini-2.5-flash"
  },
  "channels": {
    "telegram": {
      "token": "YOUR_BOT_TOKEN",
      "enabled": true
    }
  },
  "session": {
    "dmScope": "per-channel-peer"
  }
}
```

### Secure Multi-Channel

```json5
{
  "agent": {
    "model": "anthropic/claude-sonnet-4-6"
  },
  "channels": {
    "telegram": {
      "token": "YOUR_BOT_TOKEN",
      "enabled": true
    },
    "discord": {
      "token": "YOUR_DISCORD_TOKEN",
      "enabled": true
    }
  },
  "session": {
    "dmScope": "per-channel-peer"
  },
  "tools": {
    "exec": { "host": "sandbox" }
  },
  "sandbox": {
    "enabled": true,
    "mode": "all"
  },
  "gateway": {
    "auth": {
      "mode": "token",
      "token": "your-secret-token"
    }
  }
}
```

### With Model Failover

```json5
{
  "agent": {
    "model": "anthropic/claude-sonnet-4-6"
  },
  "models": {
    "failover": [
      "google/gemini-2.5-flash",     // Fallback 1: cheap and fast
      "deepseek/deepseek-v3"          // Fallback 2: good quality
    ]
  }
}
```

When the primary model hits rate limits (429), OpenClaw automatically switches to the next model in the failover list.

---

## CLI Config Commands

```bash
# Interactive configuration wizard
openclaw configure

# Set a specific value
openclaw config set agent.model "anthropic/claude-haiku-4-5"

# Get a value
openclaw config get agent.model

# Validate entire config
openclaw doctor

# Re-run onboarding wizard
openclaw onboard
```

---

[<-- Previous: Installation](02-installation.md) | [Next: Channels -->](04-channels.md)
