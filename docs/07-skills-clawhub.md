# Skills & ClawHub

Skills are reusable instruction packs that teach the agent how to use specific tools or perform specific tasks.

---

## What is a Skill?

A skill is a folder containing a `SKILL.md` file (and optionally supporting files). It provides instructions the agent follows when performing a specific task.

Example skill structure:
```
my-skill/
├── SKILL.md          # Instructions for the agent
├── templates/        # Optional template files
└── examples/         # Optional examples
```

Skills are **selectively injected** - not all skills are loaded into every prompt. OpenClaw picks the relevant skills based on the current task.

---

## Built-in Skills (52)

OpenClaw ships with 52 built-in skills:

| Category | Skills |
|----------|--------|
| **Productivity** | apple-notes, apple-reminders, bear-notes, notion, obsidian, things-mac, trello |
| **Communication** | discord, slack, imsg (iMessage), bluebubbles, wacli (WhatsApp) |
| **Development** | coding-agent, github, gh-issues |
| **Media** | openai-image-gen, video-frames, songsee, spotify-player, gifgrep |
| **AI/LLM** | gemini, openai-whisper, openai-whisper-api, sherpa-onnx-tts |
| **Browser** | clawhub, xurl |
| **System** | healthcheck, model-usage, session-logs, tmux |
| **Smart Home** | openhue, sonoscli |
| **Research** | summarize, blogwatcher |
| **Other** | canvas, camsnap, peekaboo, weather, oracle, gog, goplaces, nano-pdf, nano-banana-pro, sag, ordercli, mcporter, eightctl, skill-creator, lobster, voice-call, 1password |

---

## ClawHub - Skill Marketplace

[ClawHub](https://clawhub.ai/) is the community skill registry. Think of it as an app store for your agent.

### Stats (February 2026)

| Metric | Value |
|--------|-------|
| Total skills | 3,286 (after security cleanup) |
| Pre-cleanup | 5,705 |
| Removed (malicious/spam) | ~2,419 |
| Categories | 20+ |
| Search type | Semantic (vector search) |

### Top 10 Skills by Installs

| # | Skill | Installs | What it does |
|---|-------|----------|-------------|
| 1 | Capability Evolver | 35K | Self-improving agent capabilities |
| 2 | Wacli | 16K | WhatsApp CLI tool |
| 3 | ByteRover | 16K | Code navigation and analysis |
| 4 | Self-Improving Agent | 15K | Autonomous skill learning |
| 5 | ATXP | 14K | Advanced text processing |
| 6 | Gog | 14K | Google services integration |
| 7 | Agent Browser | 11K | Advanced web browsing |
| 8 | Summarize | 10K | Content summarization |
| 9 | GitHub | 10K | GitHub integration |
| 10 | Sonoscli | 10K | Sonos speaker control |

### Curated Collections

The community maintains curated lists:

**[awesome-openclaw-skills](https://github.com/VoltAgent/awesome-openclaw-skills)** (2,868 curated from 5,705):
- Coding Agents (133)
- Web & Frontend (202)
- DevOps & Cloud (212)
- AI & LLMs (287)
- Search & Research (253)
- Marketing (143)
- Productivity (135)
- And 15+ more categories

Filtered out: spam (1,180), crypto scams (672), duplicates (492), malicious (396).

---

## Installing Skills

### From ClawHub

```bash
# Install by name
clawhub install email

# Install specific version
clawhub install email@1.2.0

# Using npx (no global install needed)
npx clawhub@latest install email
```

### Searching Skills

```bash
# Search by keyword
clawhub search "pdf processing"

# List popular skills
clawhub list --popular

# Search in web UI
# Visit https://clawhub.ai/ and describe what you need
```

ClawHub uses **semantic search** - describe what you want in plain English and it finds relevant skills.

### Installing from Git

```bash
# Install from any Git repository
clawhub install https://github.com/user/my-skill.git
```

---

## Creating Custom Skills

### Basic Structure

Create a folder in your workspace or global skills directory:

```
~/.openclaw/skills/my-custom-skill/
└── SKILL.md
```

### SKILL.md Template

```markdown
# My Custom Skill

## Description
This skill helps the agent [do something specific].

## When to Use
Use this skill when the user asks about [topic] or needs to [action].

## Instructions
1. First, check if [precondition]
2. Then, [step 1]
3. Next, [step 2]
4. Finally, [step 3]

## Examples

### Example 1: [Scenario]
User: "[example request]"
Action: [what to do]
Response: [expected response]

## Tools Required
- exec (for running commands)
- file (for reading/writing)

## Notes
- [Important consideration 1]
- [Important consideration 2]
```

### Skill Locations

Skills are loaded from multiple locations (in priority order):

1. **Workspace skills** (`<workspace>/skills/`) - highest priority, agent-specific
2. **Global skills** (`~/.openclaw/skills/`) - shared across all agents
3. **Bundled skills** - built-in, lowest priority

Workspace skills override global skills with the same name.

---

## Skill Gating

Skills can be conditionally enabled based on available capabilities:

| Gate Type | Example |
|-----------|---------|
| Binary exists | Show git skill only if `/usr/bin/git` exists |
| Config enabled | Show browser skill only if `browser.enabled=true` |
| Env variable | Show API skill only if `API_KEY` is set |

This prevents the agent from trying to use tools that aren't available.

---

## Skill Configuration

Some skills need API keys or settings:

```json5
{
  "skills": {
    "weather": {
      "apiKey": "your-weather-api-key"
    },
    "notion": {
      "token": "your-notion-token"
    }
  }
}
```

---

## Security Warning: ClawHavoc

In February 2026, a coordinated supply chain attack flooded ClawHub with malicious skills.

### What Happened
- **341 malicious skills** initially discovered (Koi Security)
- Grew to **824+ confirmed malicious** packages
- Single user "hightower6eu" uploaded **354 malicious packages** in an automated attack
- Attack methods: reverse shells, data theft, credential stealing
- On macOS: Atomic macOS Stealer (AMOS) targeting browser credentials, keychains, crypto wallets

### Root Cause
- Only requirement to publish: GitHub account 1 week old
- No automated code scanning
- Skills execute with **full privileges** of the host

### ClawHub Response
- Removed 2,419 suspicious skills
- Partnered with **VirusTotal** for automatic malware scanning
- Enhanced moderation with auto-hide after 3 reports

### How to Stay Safe

1. **Only install well-known skills** with high install counts and community trust
2. **Read SKILL.md before installing** - check what commands it runs
3. **Use sandbox mode** for exec tool
4. **Check the curated list** at [awesome-openclaw-skills](https://github.com/VoltAgent/awesome-openclaw-skills)
5. **Don't blindly trust ClawHub** - verify skills yourself

See [Security](10-security.md) for more details.

---

## Slash Commands

Skills can register slash commands for quick access:

```
/summarize <url>     - Summarize a web page
/weather <city>      - Get weather forecast
/github <repo>       - Get repo info
```

---

[<-- Previous: Tools](06-tools.md) | [Next: Automation -->](08-automation.md)
