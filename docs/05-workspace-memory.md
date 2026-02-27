# Workspace & Memory

Workspace is what separates a dumb bot from an agent you can actually work with. Without it, the agent wakes up with a blank head every single time. Every conversation starts from zero. You spend tokens re-explaining context.

---

## File Structure

```
~/.openclaw/agents/<agentId>/workspace/
├── AGENTS.md          # Operating manual - how the agent thinks and works
├── SOUL.md            # Personality - tone, boundaries, priorities
├── USER.md            # Your profile - name, preferences, context
├── IDENTITY.md        # Agent name and vibe
├── MEMORY.md          # Long-term memory - facts, decisions, lessons
├── TOOLS.md           # Local tool hints and shortcuts
├── HEARTBEAT.md       # Periodic check lists
├── BOOT.md            # Boot-time instructions
├── BOOTSTRAP.md       # Initial setup instructions
└── memory/
    ├── 2026-02-25.md  # Daily log
    ├── 2026-02-26.md  # Daily log
    └── 2026-02-27.md  # Today's log
```

---

## Each File Explained

### AGENTS.md - The Operating Manual

The most important file. Tells the agent HOW to work.

```markdown
# Operating Manual

## Decision Making
- Always confirm before running destructive commands (rm, drop, delete)
- Check documentation before writing code
- Ask clarifying questions when requirements are ambiguous

## Tools Priority
1. Search existing code before writing new
2. Use exec tool only when necessary
3. Browser tool for web research, not casual browsing

## Safety Rules
- Never expose API keys or passwords in responses
- Never run commands as root unless explicitly asked
- Always backup before modifying important files

## Communication
- Keep responses concise - no essays
- Use bullet points for lists
- Include code examples when relevant
- Default language: English
```

### SOUL.md - Personality

Defines the agent's tone, boundaries, and values.

```markdown
# Personality

## Tone
- Direct and concise, no fluff
- Friendly but professional
- Uses technical terms when appropriate

## Boundaries
- Don't give financial advice
- Don't pretend to be human
- Admit when unsure about something

## Priorities
1. Safety and correctness first
2. Efficiency second
3. Helpfulness third
```

### USER.md - Your Profile

Tells the agent who YOU are.

```markdown
# User Profile

## Identity
- Name: Alex
- Timezone: UTC+2
- Language: English

## Preferences
- Short answers preferred
- Show commands, don't just describe them
- Code > explanations

## Context
- Full-stack developer (React, Python, PostgreSQL)
- Interested in crypto trading and automation
- Uses Polymarket for prediction markets
```

### IDENTITY.md - Agent Identity

```markdown
# Agent Identity
- Name: Atlas
- Role: Personal AI assistant
- Theme: Efficient, no-nonsense helper
- Emoji: lobster
```

### MEMORY.md - Long-term Memory

Curated facts that must not be forgotten.

```markdown
# Long-term Memory

## Decisions
- 2026-02-20: Decided to use PostgreSQL for main database
- 2026-02-22: Switched from React to Next.js for frontend
- 2026-02-25: Using Hetzner CX22 for production server

## Technical Facts
- Staging server: 192.168.1.50
- Production API rate limits: 100 req/min
- Database backup runs at 3:00 AM UTC

## User Preferences
- Prefers TypeScript over JavaScript
- Likes short Git commit messages
- Always use dark mode in generated UIs
```

### TOOLS.md - Local Tool Hints

```markdown
# Available Tools

## Scripts
- /home/user/scripts/deploy.sh - Deploy to production
- /home/user/scripts/backup.sh - Backup database
- /home/user/scripts/monitor.sh - Check server health

## Useful Commands
- `pm2 status` - Check running Node.js processes
- `docker ps` - List running containers
- `htop` - System resource monitor

## Project Paths
- Main app: /home/user/app/
- Logs: /var/log/app/
- Config: /etc/app/config.yml
```

### HEARTBEAT.md - Periodic Checks

```markdown
# Periodic Checks

- [ ] Is the main web server running? (`curl -s http://localhost:3000/health`)
- [ ] Is disk space above 10GB? (`df -h /`)
- [ ] Are there errors in the last hour of logs? (`tail -100 /var/log/app.log | grep ERROR`)
- [ ] Is the database responding? (`pg_isready`)
- [ ] Is the cron service running? (`systemctl status cron`)
```

### Daily Logs (memory/YYYY-MM-DD.md)

```markdown
# 2026-02-27

## Events
- Fixed authentication bug in login endpoint
- Deployed v2.3.1 to production
- Researched rate limiting options (Redis vs in-memory)

## Current Tasks
- Implementing rate limiting with Redis
- Need to update API documentation

## Notes
- Production CPU spiked at 14:30 - was a cron job, not an issue
- Client meeting moved to Friday
- New API key for Stripe received, stored in vault
```

---

## Two Levels of Memory

### Level 1: Bootstrap (Direct Injection)

These files are read **in full** and injected into the LLM context **every single time**:

- AGENTS.md (always)
- SOUL.md (always)
- USER.md (always)
- IDENTITY.md (always)
- TOOLS.md (if exists)
- Today's daily log (YYYY-MM-DD.md)
- MEMORY.md (only in main/private context)

**Pros:** Agent ALWAYS sees this information. Guaranteed in context.
**Cons:** Uses tokens on every request. Larger files = higher API costs.

### Level 2: Semantic Search (Vector Index)

MEMORY.md and other .md files are indexed using vector embeddings. The agent searches by **meaning**, not keywords.

**Example:**
- You wrote "we only trade on DEX, never CEX" two months ago
- You ask "where do we open positions?"
- Agent searches memory, finds the relevant fact by semantic similarity
- Answers correctly without you re-explaining

**Pros:** Efficient search across large knowledge base. Doesn't consume tokens constantly.
**Cons:** Not guaranteed to find the right fact every time. Depends on embedding quality.

### Memory Strategy

| What to store | Where | Why |
|---------------|-------|-----|
| Critical rules | AGENTS.md (bootstrap) | Must be seen EVERY time |
| Agent personality | SOUL.md (bootstrap) | Consistent behavior |
| Your identity | USER.md (bootstrap) | Always knows who you are |
| Facts & decisions | MEMORY.md (semantic) | Searchable, doesn't waste tokens |
| Today's context | YYYY-MM-DD.md (bootstrap) | Immediate awareness |
| Old daily logs | memory/*.md (semantic) | Searchable when needed |

**Rule of thumb:** If it MUST be remembered every time = bootstrap. Everything else = semantic search.

---

## Memory Search Configuration

Enable in config:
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

Embedding providers (auto-selected in priority order):
1. **Local embeddings** (free, private, no API calls)
2. **OpenAI embeddings**
3. **Gemini embeddings**
4. **Voyage embeddings**
5. **Mistral embeddings**

### Search Modes

```bash
# Search memory from CLI
openclaw memory search "where do we deploy?"

# JSON output
openclaw memory search --json "database credentials"
```

---

## How the Agent Uses Memory

### Reading
Agent reads bootstrap files before every response. This happens automatically.

### Searching
When the agent needs a fact not in bootstrap, it searches MEMORY.md and daily logs via semantic search.

### Writing
Agent can write to workspace when instructed:

- **You say:** "Remember that I prefer dark mode"
  - **Agent writes to MEMORY.md:** `- User prefers dark mode in generated UIs`

- **You say:** "Note that we fixed the auth bug today"
  - **Agent writes to today's daily log:** `- Fixed authentication bug in login endpoint`

- **Agent decides:** After an important conversation, agent may auto-save key decisions to MEMORY.md

---

## Compaction

Long conversations grow to thousands of tokens. OpenClaw handles this automatically:

1. Old messages are **compressed into summaries**
2. Recent messages stay in full
3. Before compaction, agent does a **"memory flush"** - saves important facts to MEMORY.md
4. This prevents losing critical information during compression

Enable memory flush:
```json5
{
  "session": {
    "compaction": {
      "memoryFlush": true
    }
  }
}
```

Without memory flush, important facts discussed 3 days ago can be lost when the session compacts. Always enable this.

---

## Common Mistakes

| Mistake | Problem | Fix |
|---------|---------|-----|
| Empty workspace | Agent starts from scratch every time | Create AGENTS.md + USER.md + SOUL.md (5 min) |
| Overloaded AGENTS.md | Expensive per request (more tokens) | Keep it concise, move details to MEMORY.md |
| Preferences in SOUL.md | Wrong file for user preferences | Put YOUR preferences in USER.md |
| Raw transcript in MEMORY.md | Hard to search, messy | Curate it: organized facts, not chat logs |
| No daily logs | Agent loses track of work context | Enable auto-logging in AGENTS.md |
| No memory flush | Facts lost during compaction | Set `compaction.memoryFlush: true` |

---

## Quick Setup Guide

### Minimum Viable Workspace (5 minutes)

Create these 3 files and you're ahead of 90% of users:

1. **AGENTS.md** - 5-10 rules for how the agent should work
2. **USER.md** - Your name, preferences, context
3. **SOUL.md** - Tone and boundaries

### Advanced Workspace (30 minutes)

1. All bootstrap files configured and refined
2. MEMORY.md with key facts about your projects
3. TOOLS.md with local commands and scripts
4. HEARTBEAT.md with monitoring checks
5. Memory search enabled in config
6. Compaction with memory flush enabled

---

[<-- Previous: Channels](04-channels.md) | [Next: Tools -->](06-tools.md)
