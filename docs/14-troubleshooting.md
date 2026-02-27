# Troubleshooting

Common problems and how to fix them.

---

## Diagnostic Ladder

When something's wrong, run these commands in order:

```bash
# Step 1: Quick status
openclaw status

# Step 2: Gateway status
openclaw gateway status

# Step 3: Full diagnostic
openclaw doctor

# Step 4: Channel connectivity
openclaw channels status --probe

# Step 5: Live logs
openclaw logs --follow
```

### Auto-Fix

```bash
openclaw doctor --fix
```

This automatically fixes:
- Permission problems
- Missing directories
- Config errors
- Old credential format migrations

---

## Common Errors

### EADDRINUSE - Port Already in Use

**Error:** `Error: listen EADDRINUSE: address already in use :::18789`

**Cause:** Another process is using port 18789 (or 9090).

**Fix:**
```bash
# Find what's using the port
lsof -i :18789

# Kill the process
kill -9 <PID>

# Or change the port in config
openclaw config set gateway.port 18790
```

---

### Gateway Start Blocked

**Error:** `Gateway start blocked: set gateway.mode=local`

**Fix:**
```bash
# Option 1: Set in config
openclaw config set gateway.mode "local"

# Option 2: Run configure
openclaw configure
```

---

### No API Key Found

**Error:** `No API key found for provider anthropic`

**Fix:**
```bash
# Check current model status
openclaw models status

# Re-authenticate
openclaw onboard

# Or set directly
export ANTHROPIC_API_KEY="sk-ant-..."
```

---

### OAuth Token Expired

**Error:** `OAuth token expired for provider`

**Fix:**
In chat with your agent:
```
/logout
/login
```

Or re-run authentication:
```bash
openclaw models auth anthropic
```

---

### Rate Limit 429

**Error:** `429 Too Many Requests` or `rate_limit_exceeded`

**Cause:** You've exceeded the API provider's rate limits.

**Fix:**
1. **Wait** - rate limits reset after a cooldown period
2. **Upgrade tier** - deposit more at console.anthropic.com
3. **Add failover models:**
```json5
{
  "models": {
    "failover": ["google/gemini-2.5-flash"]
  }
}
```
4. **Use a cheaper model** that has higher limits

---

### Chrome Extension Relay Not Attached

**Error:** `Browser extension relay running but no tab connected`

**Cause:** The Chrome extension is installed but no active tab is connected.

**Fix:**
1. Open Chrome
2. Click the OpenClaw extension icon
3. Ensure "Connected" status is shown
4. Keep at least one Chrome tab open

---

### Telegram Bot Not Responding

**Causes and fixes:**

| Cause | Fix |
|-------|-----|
| Bot token invalid | Re-create bot with @BotFather, update config |
| Gateway not running | `openclaw gateway start` |
| Not paired | Check logs for pairing code, approve it |
| Webhook conflict | Only one process can use a bot token. Stop duplicates. |
| Network issue | Check server can reach api.telegram.org |

```bash
# Test Telegram connectivity
curl -s https://api.telegram.org/bot<YOUR_TOKEN>/getMe
```

---

### WhatsApp Disconnected

**Cause:** WhatsApp web session expired (usually after ~14 days of inactivity).

**Fix:**
1. Restart Gateway: `openclaw gateway restart`
2. Scan new QR code
3. Consider using a dedicated phone number

---

### High Token Usage

**Symptoms:** Costs higher than expected, slow responses.

**Causes and fixes:**

| Cause | Fix |
|-------|-----|
| Large workspace files | Trim AGENTS.md, SOUL.md, USER.md |
| Long sessions | Enable `session.resetMode: "idle"` |
| No compaction | Enable `compaction.memoryFlush: true` |
| Agent loops | Check loop detection settings |
| Wrong model | Use Haiku instead of Opus for simple tasks |

```bash
# Check token usage
openclaw models usage

# View session sizes
openclaw sessions list --costs
```

---

### Agent Not Using Tools

**Symptoms:** Agent says it will do something but doesn't actually execute.

**Causes and fixes:**

| Cause | Fix |
|-------|-----|
| Tool disabled | Check `tools.exec.enabled: true` in config |
| Sandbox not installed | Install Docker for sandbox mode |
| Model doesn't support tools | Use Claude or GPT-4o (not all models handle tools) |
| Approval required | Check `exec-approvals.json` |

---

### Memory Search Not Working

**Symptoms:** Agent doesn't find facts from MEMORY.md.

**Fix:**
```json5
{
  "agents": {
    "defaults": {
      "memorySearch": {
        "enabled": true
      }
    }
  }
}
```

Ensure an embedding provider is available (local, OpenAI, or Gemini).

```bash
# Rebuild memory index
openclaw memory rebuild
```

---

## Log Analysis

```bash
# View live logs
openclaw logs --follow

# View last 100 lines
openclaw logs --lines 100

# Filter by level
openclaw logs --level error

# View specific agent logs
openclaw logs --agent personal
```

### Log Locations

| Log | Location |
|-----|----------|
| Gateway logs | stdout / systemd journal |
| Session logs | `~/.openclaw/agents/<id>/sessions/<sessionId>.jsonl` |
| Cron logs | `~/.openclaw/cron/` |

---

## Getting Help

### Community Support

| Channel | Link |
|---------|------|
| GitHub Issues | [github.com/openclaw/openclaw/issues](https://github.com/openclaw/openclaw/issues) |
| GitHub Discussions | [github.com/openclaw/openclaw/discussions](https://github.com/openclaw/openclaw/discussions) |
| Discord | Check OpenClaw docs for invite link |
| Stack Overflow | Tag: `openclaw` |

### Before Asking for Help

1. Run `openclaw doctor` and include the output
2. Include your config (redact API keys!)
3. Include relevant log output
4. Describe what you expected vs what happened
5. Include your OS, Node.js version, and OpenClaw version

---

[<-- Previous: Nodes & Devices](13-nodes-devices.md) | [Next: Resources -->](15-resources.md)
