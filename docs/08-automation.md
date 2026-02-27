# Automation

OpenClaw can work autonomously - running tasks on schedule, checking systems, and reacting to events without you sending a message.

---

## Two Automation Mechanisms

| Mechanism | Purpose | Analogy |
|-----------|---------|---------|
| **Cron** | Precise scheduled jobs | "Every day at 9 AM, check email" |
| **Heartbeat** | Periodic awareness checks | "Every 30 min, is everything OK?" |

### Key Difference

- **Cron** runs a specific prompt at a specific time. It's a task.
- **Heartbeat** reads HEARTBEAT.md and checks a list of items. It's a health check.

---

## Cron Jobs

### Adding a Cron Job

```bash
openclaw cron add \
  --schedule "0 9 * * *" \
  --agent personal \
  --prompt "Check new emails, filter important ones, send summary to Telegram" \
  --announce
```

### Schedule Syntax

Standard cron syntax: `minute hour day month weekday`

| Schedule | Meaning |
|----------|---------|
| `0 9 * * *` | Every day at 9:00 AM |
| `*/30 * * * *` | Every 30 minutes |
| `0 9 * * 1-5` | Weekdays at 9:00 AM |
| `0 0 * * 0` | Every Sunday at midnight |
| `0 */6 * * *` | Every 6 hours |

### Schedule Types

**"At" schedules** - one-shot execution:
```bash
openclaw cron add --at "2026-02-28 15:00" --prompt "Remind me about the meeting"
```
Runs once, then disappears.

**"Every" schedules** - interval-based:
```bash
openclaw cron add --every "30m" --prompt "Check server status"
```

### Flags

| Flag | Effect |
|------|--------|
| `--announce` | Send result to the channel (e.g., Telegram) |
| `--no-deliver` | Execute silently, no output to channel |
| `--agent <id>` | Which agent runs this job |

### Managing Cron Jobs

```bash
# List all cron jobs
openclaw cron list

# Remove a job
openclaw cron remove <job-id>

# View run logs
openclaw cron logs <job-id>
```

### Session Isolation

Cron jobs can either:
- **Share context** with your main session (knows what you discussed)
- **Run independently** (fresh start, no conversation history)

### Error Handling

Built-in exponential retry backoff:
- First retry: 30 seconds
- Second: 1 minute
- Third: 5 minutes
- Fourth: 15 minutes
- Then: 60 minutes
- Resets after successful run

### Persistence

Jobs are stored in `~/.openclaw/cron/`. Server restarts don't lose schedules.

### Max Concurrent Runs

By default, only one instance of a cron job runs at a time. If the previous run hasn't finished, the next one is skipped.

---

## Heartbeat

Heartbeat is a periodic check-in based on a checklist.

### How it Works

1. Gateway triggers heartbeat at the configured interval
2. Agent reads `HEARTBEAT.md` from workspace
3. Agent goes through each item on the checklist
4. If something's wrong, agent messages you
5. If everything's fine, stays quiet

### Config

```json5
{
  "heartbeat": {
    "enabled": true,
    "interval": "30m",          // Check every 30 minutes
    "quietHours": "23:00-07:00" // Don't disturb at night
  }
}
```

### HEARTBEAT.md Example

```markdown
# System Health Checks

- [ ] Web server responding: `curl -sf http://localhost:3000/health`
- [ ] Disk space > 10GB: `df -h / | awk 'NR==2{print $4}'`
- [ ] No errors in last hour: `grep -c ERROR /var/log/app/error.log`
- [ ] Database connection: `pg_isready -h localhost`
- [ ] Redis running: `redis-cli ping`
- [ ] SSL certificate valid > 7 days: `openssl s_client -connect mysite.com:443 2>/dev/null | openssl x509 -noout -enddate`
```

### Quiet Hours

During quiet hours, heartbeat still runs but suppresses non-critical notifications. Only alerts marked as critical are delivered.

---

## Webhooks

OpenClaw can receive external events via webhooks and trigger agent actions.

### Config

```json5
{
  "hooks": {
    "enabled": true,
    "endpoints": [
      {
        "path": "/webhook/github",
        "agent": "work",
        "transform": "github-push"
      },
      {
        "path": "/webhook/alerts",
        "agent": "monitor",
        "transform": "plain"
      }
    ]
  }
}
```

### Use Cases

- GitHub push notifications trigger code review
- Monitoring alerts trigger investigation
- Form submissions trigger follow-up
- API callbacks trigger data processing

---

## Gmail PubSub Integration

OpenClaw can watch your Gmail and react to new emails:

1. Set up Google Cloud Pub/Sub
2. Configure Gmail push notifications
3. OpenClaw receives new email events
4. Agent processes and responds

This is more efficient than polling - you get near-instant email processing.

---

## Practical Examples

### Morning Briefing

```bash
openclaw cron add \
  --schedule "0 7 * * *" \
  --agent personal \
  --prompt "Good morning briefing: 1) Check weather for my city 2) Summarize top 5 crypto news 3) List my calendar events for today 4) Check if any important emails arrived overnight. Send everything as one message." \
  --announce
```

### Server Monitoring

```bash
openclaw cron add \
  --schedule "*/15 * * * *" \
  --agent monitor \
  --prompt "Check server health: CPU, RAM, disk, running processes. Only message me if something is wrong." \
  --announce
```

### Daily Workspace Backup

```bash
openclaw cron add \
  --schedule "0 3 * * *" \
  --agent personal \
  --prompt "Backup my workspace: git add, commit, and push all changes in ~/.openclaw/workspace/ to the backup repo." \
  --no-deliver
```

### News Digest

```bash
openclaw cron add \
  --schedule "0 12 * * *" \
  --agent research \
  --prompt "Search for the latest news about Polymarket, prediction markets, and crypto regulation. Compile a 5-bullet summary with links. Send to Telegram." \
  --announce
```

### Portfolio Check

```bash
openclaw cron add \
  --schedule "0 */4 * * *" \
  --agent trading \
  --prompt "Check current Polymarket positions. Calculate P&L. Alert if any position moved more than 10% since last check." \
  --announce
```

---

## Cron vs Heartbeat

| Feature | Cron | Heartbeat |
|---------|------|-----------|
| Trigger | Time-based schedule | Periodic interval |
| Input | Custom prompt | HEARTBEAT.md checklist |
| Output | Always produces output | Only alerts on issues |
| Use case | Specific tasks | System monitoring |
| Quiet hours | No (runs always) | Yes (suppresses non-critical) |
| Session | Can share or isolate | Independent |

**Use cron when:** You want a specific task done at a specific time.
**Use heartbeat when:** You want ongoing health monitoring with alerts only when something breaks.

---

[<-- Previous: Skills & ClawHub](07-skills-clawhub.md) | [Next: Multi-Agent -->](09-multi-agent.md)
