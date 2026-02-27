# What is OpenClaw?

## Overview

OpenClaw is a **free, open-source, self-hosted personal AI assistant** that runs on your own hardware 24/7. Created by **Peter Steinberger** ([@steipete](https://github.com/steipete)) and **Mario Zechner** ([@badlogicc](https://github.com/badlogicc)). MIT licensed. **236K+ GitHub stars** as of February 2026.

It runs as a single Node.js process called the **Gateway** on your hardware - a VPS, your laptop, or a Raspberry Pi. It bridges messaging platforms (Telegram, WhatsApp, Discord, etc.) with AI agents.

### How is this different from ChatGPT or Claude chat?

| Feature | ChatGPT / Claude | OpenClaw |
|---------|-------------------|----------|
| Data location | Their servers | Your hardware |
| Memory | Limited, per-session | Persistent across weeks/months |
| Actions | Can only talk | Can execute commands, browse web, write files |
| Availability | When you open the app | Runs 24/7 autonomously |
| Interface | Web/mobile app | Your existing messaging apps |
| Model lock-in | One provider | 20+ providers, swap anytime |
| Cost control | Monthly subscription | Pay per token, optimize freely |
| Customization | System prompts | Full workspace: personality, rules, memory |

---

## History

| Date | Event |
|------|-------|
| **November 2025** | Peter Steinberger open-sources **"Clawdbot"** - derived from his personal AI assistant. Goes viral. |
| **December 2025** | Fastest-growing open-source project. Community explodes. |
| **January 27, 2026** | Renamed to **"Moltbot"** after Anthropic trademark complaint (phonetic similarity to "Claude" + lobster mascot). |
| **January 30, 2026** | Renamed again to **"OpenClaw"** ("Moltbot never quite rolled off the tongue"). |
| **February 7, 2026** | ClawHavoc supply chain attack discovered - malicious skills on ClawHub. VirusTotal partnership announced. |
| **February 14, 2026** | Steinberger announces he's joining OpenAI. Project moved to **independent open-source foundation** with community maintainers. |
| **February 2026** | 236K+ stars, 300+ contributors, 16 official maintainers. Active development continues. |

The rapid renaming created confusion and opened the door for scammers who claimed abandoned social accounts at each rebrand. The lobster mascot **"Clawd"** has remained throughout.

---

## Architecture

```
                    ┌─────────────────────────────────┐
                    │          YOUR DEVICES            │
                    │  (Telegram, WhatsApp, Discord)   │
                    └──────────────┬──────────────────┘
                                   │
                    ┌──────────────▼──────────────────┐
                    │           GATEWAY                │
                    │    (Node.js daemon process)      │
                    │  - Routes messages               │
                    │  - Manages sessions              │
                    │  - WebSocket API (:18789)        │
                    │  - Cron & heartbeat              │
                    └──────────────┬──────────────────┘
                                   │
                    ┌──────────────▼──────────────────┐
                    │            AGENT                 │
                    │  - Receives context from Gateway │
                    │  - Calls LLM (Claude/GPT/etc.)  │
                    │  - Decides which tools to use    │
                    │  - Returns response              │
                    └──────────────┬──────────────────┘
                                   │
              ┌────────────────────┼────────────────────┐
              │                    │                     │
    ┌─────────▼──────┐  ┌────────▼────────┐  ┌────────▼────────┐
    │     TOOLS       │  │   WORKSPACE     │  │     NODES       │
    │  - exec (shell) │  │  - AGENTS.md    │  │  - iOS app      │
    │  - browser      │  │  - SOUL.md      │  │  - Android app  │
    │  - file r/w     │  │  - USER.md      │  │  - macOS app    │
    │  - message      │  │  - MEMORY.md    │  │  - Camera       │
    │  - memory       │  │  - Daily logs   │  │  - Screen       │
    └────────────────┘  └─────────────────┘  └─────────────────┘
```

### How a message becomes a response

1. You send a message in Telegram
2. **Gateway** receives it via persistent connection
3. Gateway checks config: which agent handles this channel?
4. Gateway assembles **context**: session history + workspace files (AGENTS.md, SOUL.md, USER.md) + available skills
5. Context is sent to the **LLM** (Claude, GPT, Gemini, etc.)
6. LLM returns either text or a **tool call**
7. If tool call: Gateway executes it (shell command, browser action, file write, etc.)
8. Result goes back to LLM for further reasoning
9. Loop repeats until final answer is ready
10. Response streams back to Telegram
11. Everything is saved to session history (.jsonl file)

---

## 6 Core Components

### 1. Gateway - The Heart

The Gateway is a long-running daemon process. Everything goes through it.

**What it does:**
- Maintains persistent connections to all messaging channels
- Routes incoming messages to the correct agent
- Assembles context (history + workspace + skills) before each LLM call
- Executes tool calls and returns results to the LLM
- Streams responses back to channels
- Stores session history in `.jsonl` files
- Runs WebSocket API on port 18789 (for web UI, external integrations)
- Manages cron jobs and heartbeat checks

**Where it lives:** Single process, typically started with `openclaw gateway` or as a systemd service.

### 2. Agent - The Brain

The Agent receives assembled context from Gateway, thinks, and acts.

**The agent loop:**
1. Receives: chat history + memory files + available tools
2. Sends everything to the LLM
3. LLM decides: respond with text OR call a tool
4. If tool call: execute, get result, send back to LLM
5. LLM thinks again, may call another tool
6. Loop continues until final text response
7. Response delivered to user

### 3. Tools - The Hands

Tools are how the agent interacts with the outside world. Without them, it can only talk. With them, it can act.

| Tool | What it does | Risk level |
|------|-------------|------------|
| **exec** | Runs shell commands on your server | HIGH - most powerful, most dangerous |
| **browser** | Opens pages, clicks, types, screenshots, PDFs | MEDIUM |
| **file** | Reads and writes files on disk | MEDIUM |
| **message** | Sends messages to channels | LOW |
| **memory** | Searches through long-term notes | LOW |

Each tool can be enabled/disabled independently. See [Tools](06-tools.md) for details.

### 4. Workspace - Long-term Memory

A folder with Markdown files that define the agent's behavior and knowledge. Persists between sessions.

| File | Purpose |
|------|---------|
| `AGENTS.md` | Operating manual - how to think, what rules to follow |
| `SOUL.md` | Personality - tone, boundaries, priorities |
| `USER.md` | Your profile - name, preferences, context |
| `MEMORY.md` | Long-term facts, decisions, lessons learned |
| `IDENTITY.md` | Agent name, emoji, theme |
| `TOOLS.md` | Hints about local tools and commands |
| `HEARTBEAT.md` | Periodic check lists |
| `memory/YYYY-MM-DD.md` | Daily logs |

See [Workspace & Memory](05-workspace-memory.md) for full details and examples.

### 5. Sessions - Short-term Memory

Each conversation has its own session:
- Full history stored in `.jsonl` files (JSON Lines - each line is one event)
- Isolated from other sessions (configurable)
- Supports compaction (old messages summarized to save tokens)
- Can be private (DM) or group
- Metadata tracked in `sessions.json`

### 6. Nodes - Extended Senses

Physical devices connected to Gateway that provide additional capabilities:

| Device | Capabilities |
|--------|-------------|
| **macOS app** | Menu bar access, voice, screen capture |
| **iOS app** | Camera, canvas, pairing |
| **Android app** | SMS, camera, screen recording |
| **Headless node** | Remote server capabilities |

Nodes expand what the agent can "see" and "do" in the physical world.

---

## Key Stats

| Metric | Value |
|--------|-------|
| GitHub Stars | 236,000+ |
| Forks | 45,600+ |
| Contributors | 300+ |
| Official Maintainers | 16 |
| Built-in Skills | 52 |
| Community Skills (ClawHub) | 3,200+ |
| Channel Extensions | 39 |
| AI Model Providers | 20+ |
| Messaging Channels | 15+ |
| CLI Commands | 46 |
| Documentation Pages | 280+ |
| License | MIT |
| Created | November 2025 |
| Language | TypeScript |

---

## Everything is Text Files

This is the key insight that makes OpenClaw special: **everything is stored as plain text**.

- **Config:** JSON5 files you edit in any editor
- **Memory:** Markdown files you can read and modify by hand
- **Sessions:** JSONL files you can parse and analyze
- **Skills:** Markdown files with instructions

No database. No binary formats. No black box. You always know what the agent knows, what it's doing, and why. Full transparency and control.

---

## OpenClaw Organization - All Repositories

| Repository | Description | Stars |
|------------|-------------|-------|
| [openclaw](https://github.com/openclaw/openclaw) | Core: personal AI assistant | 236K |
| [clawhub](https://github.com/openclaw/clawhub) | Skill directory/registry | 3.1K |
| [skills](https://github.com/openclaw/skills) | Archived skills from clawdhub.com | 1.6K |
| [lobster](https://github.com/openclaw/lobster) | Workflow shell for composable pipelines | 644 |
| [openclaw-ansible](https://github.com/openclaw/openclaw-ansible) | Automated hardened installation | 420 |
| [nix-openclaw](https://github.com/openclaw/nix-openclaw) | Nix packaging | 458 |
| [openclaw.ai](https://github.com/openclaw/openclaw.ai) | Website | 196 |
| [clawdinators](https://github.com/openclaw/clawdinators) | Declarative infra + NixOS modules | 119 |
| [acpx](https://github.com/openclaw/acpx) | Headless CLI for ACP sessions | 107 |

---

[Next: Installation -->](02-installation.md)
