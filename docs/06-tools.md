# Tools

Tools are how the agent interacts with the outside world. Without tools, it can only talk. With tools, it can act.

---

## Tool Overview

| Tool | What it does | Risk | Default |
|------|-------------|------|---------|
| **exec** | Run shell commands | HIGH | Enabled (sandbox) |
| **browser** | Control a web browser | MEDIUM | Disabled |
| **file** | Read and write files | MEDIUM | Enabled |
| **message** | Send messages to channels | LOW | Enabled |
| **memory** | Search long-term notes | LOW | Enabled |

---

## exec - Shell Commands

The most powerful tool. Through exec, the agent can do practically anything: run scripts, install packages, process files, deploy code. Also the most dangerous.

### Three Execution Modes

| Mode | Where it runs | Security | Use case |
|------|--------------|----------|----------|
| `sandbox` | Docker container | HIGH - fully isolated | Default, recommended |
| `gateway` | Your server (with restrictions) | MEDIUM - whitelist controls | Specific commands needed |
| `full` | Your server (no restrictions) | LOW - agent does anything | Testing only, NEVER in production |

### Config

```json5
{
  "tools": {
    "exec": {
      "enabled": true,
      "host": "sandbox"       // sandbox | gateway | full
    }
  }
}
```

### sandbox Mode

Each task runs in a **fresh Docker container**:
- Separate sandbox, no connection to your server
- If something breaks, your main system is untouched
- Container is torn down when task finishes
- Clean room approach

### gateway Mode

Agent runs commands on your server, but with restrictions:
- Only commands in the **whitelist** are allowed
- Everything else is blocked
- You control exactly what the agent can do

### Whitelist (exec-approvals.json)

Create `~/.openclaw/exec-approvals.json`:

```json
[
  { "pattern": "/usr/bin/git", "approved": true },
  { "pattern": "/usr/bin/python3", "approved": true },
  { "pattern": "npm", "approved": true },
  { "pattern": "docker", "approved": true },
  { "pattern": "rm", "approved": false },
  { "pattern": "sudo", "approved": false }
]
```

### full Mode

No restrictions. The agent can do whatever it wants on your server.

> **WARNING:** Only use `full` mode on localhost for experimenting. On a live server with real data, this is extremely dangerous. The agent can delete files, install anything, read any data.

### Background Execution

Long-running commands can run in the background:
```
Agent: "I'll start the build in the background and check on it later."
```

The agent uses foreground for quick commands and background for long-running tasks.

---

## browser - Web Automation

Browser tool gives the agent a fully managed browser it can control programmatically.

### Two Profiles

| Profile | Description | Setup |
|---------|-------------|-------|
| `openclaw` (default) | Managed profile, fully isolated | No extra setup |
| `chrome` | Controls your regular Chrome | Requires extension installed |

### Config

```json5
{
  "tools": {
    "browser": {
      "enabled": true,
      "defaultProfile": "openclaw",
      "executablePath": "/usr/bin/chromium"  // Optional: custom browser path
    }
  }
}
```

### Browser Commands

| Command | What it does |
|---------|-------------|
| `tabs.open(url)` | Open a web page |
| `tabs.close(tabId)` | Close a tab |
| `click(selector)` | Click on an element |
| `type(selector, text)` | Type text into a field |
| `snapshot()` | Get page content (HTML/text) for the LLM to read |
| `screenshot()` | Take a screenshot |
| `pdf()` | Save page as PDF |
| `scroll(direction)` | Scroll the page |

### Snapshot System

Instead of traditional CSS selectors, the browser tool uses **snapshots** - structured representations of the page that the LLM can understand. Two types:

- **AI snapshot** - full page content for analysis
- **Role snapshot** - accessibility tree (more concise, cheaper)

### Practical Example

You tell the agent: "Check my Gmail and send me a summary"

The agent:
1. Opens browser with saved session
2. Navigates to gmail.com
3. Uses `snapshot()` to read the inbox
4. Filters relevant emails
5. Composes a summary
6. Sends it to you via Telegram

### Security Considerations

- Browser can access any website the server can reach
- SSRF protection is built-in (blocks local network access by default)
- Consider using sandbox mode for browser operations
- Saved sessions (cookies) persist - be careful with sensitive accounts

### Linux Troubleshooting

On headless Linux servers, you may need:
```bash
apt install chromium-browser
# or
apt install google-chrome-stable
```

---

## file - File Operations

Read and write files on disk.

```json5
{
  "tools": {
    "file": {
      "enabled": true
    }
  }
}
```

The agent can:
- Read any file the process has access to
- Write/create files
- List directories
- Check file existence

---

## message - Send Messages

Send messages to any connected channel.

```json5
{
  "tools": {
    "message": {
      "enabled": true
    }
  }
}
```

Use cases:
- Send alerts to a different channel
- Broadcast notifications
- Cross-channel communication

---

## memory - Search Notes

Search through long-term memory (MEMORY.md, daily logs, other .md files).

Uses semantic search (vector embeddings) to find relevant facts by meaning, not just keywords.

```json5
{
  "tools": {
    "memory": {
      "enabled": true
    }
  }
}
```

---

## Tool Profiles

Pre-configured sets of tools for common use cases:

| Profile | Tools Included | Best For |
|---------|---------------|----------|
| `minimal` | message, memory | Safe, talk-only agent |
| `coding` | exec, file, memory | Development assistant |
| `messaging` | message, memory | Communication bot |
| `full` | All tools | Power users |

---

## Tool Groups

Fine-grained control over tool categories:

| Group | What it controls |
|-------|-----------------|
| `group:runtime` | exec, process management |
| `group:fs` | File read/write operations |
| `group:sessions` | Session management |
| `group:memory` | Memory search and write |
| `group:web` | Browser, web search |
| `group:ui` | Screenshots, canvas |
| `group:automation` | Cron, heartbeat |
| `group:messaging` | Send messages to channels |

---

## Elevated Mode

A separate escape hatch for privileged operations. When the agent needs to do something outside its normal permissions:

1. Agent requests elevated access
2. You approve (or it's pre-approved for specific channels)
3. Agent performs the privileged operation
4. Returns to normal mode

Config:
```json5
{
  "elevated": {
    "allowFrom": ["telegram:your_user_id"]
  }
}
```

---

## Loop Detection

OpenClaw has built-in protection against agents getting stuck in loops:

| Detector | What it catches |
|----------|----------------|
| Generic repeat | Same tool call repeated |
| Poll detector | Endless polling patterns |
| Ping-pong | Agent bouncing between two actions |

Config:
```json5
{
  "loopDetection": {
    "historySize": 10,
    "warningThreshold": 3,
    "criticalThreshold": 5
  }
}
```

When a loop is detected, the agent receives a warning and is asked to try a different approach.

---

[<-- Previous: Workspace & Memory](05-workspace-memory.md) | [Next: Skills & ClawHub -->](07-skills-clawhub.md)
