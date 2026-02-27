# Multi-Agent

A single Gateway can host multiple agents. Each with its own personality, memory, tools, and permissions.

---

## Concept

Think of it like departments in a company:
- **Work agent** - handles project tasks, coding, deploys
- **Personal agent** - everyday stuff, notes, reminders, scheduling
- **Monitor agent** - watches servers, alerts on issues
- **Research agent** - browses web, compiles reports
- **Trading agent** - watches markets, tracks positions

All live on the same Gateway. Each in its own world.

---

## Architecture

```
                    ┌─────────────────────┐
                    │      GATEWAY         │
                    │   (single process)   │
                    └──────────┬──────────┘
                               │
              ┌────────────────┼────────────────┐
              │                │                 │
    ┌─────────▼──────┐ ┌──────▼───────┐ ┌──────▼───────┐
    │   Agent: work   │ │ Agent: personal│ │ Agent: monitor│
    │                 │ │               │ │               │
    │ workspace/      │ │ workspace/    │ │ workspace/    │
    │  AGENTS.md      │ │  AGENTS.md    │ │  AGENTS.md    │
    │  SOUL.md        │ │  SOUL.md      │ │  SOUL.md      │
    │  MEMORY.md      │ │  MEMORY.md    │ │  MEMORY.md    │
    │                 │ │               │ │               │
    │ sessions/       │ │ sessions/     │ │ sessions/     │
    └─────────────────┘ └───────────────┘ └───────────────┘
```

Each agent has:
- Its own workspace (separate AGENTS.md, SOUL.md, USER.md, MEMORY.md)
- Its own sessions (no cross-talk)
- Its own tool permissions
- Its own model settings (optional)

---

## Setup

### Directory Structure

```
~/.openclaw/agents/
├── work/
│   ├── workspace/
│   │   ├── AGENTS.md      # "You are a coding assistant..."
│   │   ├── SOUL.md
│   │   └── MEMORY.md
│   └── sessions/
├── personal/
│   ├── workspace/
│   │   ├── AGENTS.md      # "You are a personal assistant..."
│   │   ├── SOUL.md
│   │   └── MEMORY.md
│   └── sessions/
└── monitor/
    ├── workspace/
    │   ├── AGENTS.md      # "You are a monitoring agent..."
    │   ├── HEARTBEAT.md
    │   └── MEMORY.md
    └── sessions/
```

### Config (Bindings)

Route messages to the right agent:

```json5
{
  "agents": {
    "work": {
      "model": "anthropic/claude-sonnet-4-6",
      "workspace": "~/.openclaw/agents/work/workspace"
    },
    "personal": {
      "model": "google/gemini-2.5-flash",
      "workspace": "~/.openclaw/agents/personal/workspace"
    },
    "monitor": {
      "model": "anthropic/claude-haiku-4-5",
      "workspace": "~/.openclaw/agents/monitor/workspace"
    }
  },

  "bindings": [
    {
      "channel": "telegram",
      "chatId": "@work_bot",
      "agentId": "work"
    },
    {
      "channel": "telegram",
      "chatId": "YOUR_USER_ID",
      "agentId": "personal"
    },
    {
      "channel": "discord",
      "guildId": "YOUR_SERVER_ID",
      "agentId": "work"
    }
  ]
}
```

---

## Session Isolation (dmScope)

Controls how sessions are scoped between agents and users.

| dmScope | Behavior | Use case |
|---------|----------|----------|
| `"main"` | All DMs in one session | Single user, single agent (UNSAFE for multi-user) |
| `"per-channel-peer"` | Each user gets isolated session | Multi-user bot |
| `"per-agent"` | Each agent sees only its own dialogues | Multi-agent setup |
| `"per-account-channel-peer"` | Full isolation | Maximum security |

**Critical rule:** If more than one person has access to an agent, you MUST set `dmScope: "per-channel-peer"`. Without it, sessions from different users collapse into one. The agent can respond to one person with information from another.

```json5
{
  "session": {
    "dmScope": "per-channel-peer"
  }
}
```

---

## Per-Agent Tool Permissions

Different agents can have different tool access:

```json5
{
  "agents": {
    "work": {
      "tools": {
        "exec": { "enabled": true, "host": "sandbox" },
        "browser": { "enabled": true },
        "file": { "enabled": true }
      }
    },
    "personal": {
      "tools": {
        "exec": { "enabled": false },
        "browser": { "enabled": true },
        "file": { "enabled": true }
      }
    },
    "monitor": {
      "tools": {
        "exec": { "enabled": true, "host": "gateway" },
        "browser": { "enabled": false },
        "file": { "enabled": true }
      }
    }
  }
}
```

- Work agent: full tools in sandbox
- Personal agent: no shell access, just browser and files
- Monitor agent: shell on gateway (for health checks), no browser

---

## Agent Types

### Persistent Agents

Live "forever", mapped to a channel/bot account:
- Your personal assistant on Telegram
- Your work bot on Discord
- Your monitoring agent running heartbeat

### Sub-Agents

Spawned for specific tasks, then auto-archive:
- "Research this topic and write a report"
- "Analyze this dataset and return findings"
- "Deploy this update and verify it works"

Sub-agents run in the background and return results to the parent agent.

Config:
```json5
{
  "agents": {
    "defaults": {
      "allowAgents": true    // Allow agents to spawn sub-agents
    }
  }
}
```

---

## Practical Example: Work + Personal

### Scenario

You want:
- **@work_bot** on Telegram → handles coding tasks, project management
- **Personal DMs** on Telegram → everyday stuff, reminders, notes

### Setup

1. Create two Telegram bots via @BotFather
2. Create two workspaces:

**Work agent AGENTS.md:**
```markdown
# Work Agent

## Role
You are a coding and project management assistant.

## Rules
- Focus on technical tasks
- Use exec tool for running code and tests
- Track tasks in daily logs
- Use GitHub for code operations
```

**Personal agent AGENTS.md:**
```markdown
# Personal Agent

## Role
You are a personal life assistant.

## Rules
- Help with scheduling, reminders, notes
- Never run shell commands
- Keep responses short and friendly
- Track daily events in logs
```

3. Configure bindings in `openclaw.json`
4. Start Gateway: `openclaw gateway`
5. Each bot operates independently

### Cost Optimization

Use expensive models where quality matters, cheap models where it doesn't:

```json5
{
  "agents": {
    "work": {
      "model": "anthropic/claude-sonnet-4-6"    // $3/$15 per MTok
    },
    "personal": {
      "model": "google/gemini-2.5-flash"         // $0.15/$0.60 per MTok
    },
    "monitor": {
      "model": "anthropic/claude-haiku-4-5"      // $1/$5 per MTok
    }
  }
}
```

This way your work agent gets the best reasoning, your personal agent is almost free, and your monitor is cheap but reliable.

---

[<-- Previous: Automation](08-automation.md) | [Next: Security -->](10-security.md)
