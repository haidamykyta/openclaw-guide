# OpenClaw Ultimate Guide

> The most comprehensive OpenClaw guide in one place. Everything you need - from zero to autonomous AI agent running 24/7.

[![GitHub Stars](https://img.shields.io/github/stars/openclaw/openclaw?style=social)](https://github.com/openclaw/openclaw)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Last Updated](https://img.shields.io/badge/Updated-February%202026-blue.svg)]()

---

## What is OpenClaw?

OpenClaw is a **free, open-source, self-hosted AI agent** that lives on your server 24/7. It's not a chatbot - it's an autonomous assistant that can:

- Execute shell commands and scripts on your server
- Browse the web, fill forms, take screenshots
- Read and write files, manage your data
- Send messages across 15+ platforms (Telegram, WhatsApp, Discord, Slack...)
- Remember everything across sessions (persistent memory)
- Run tasks on schedule (cron jobs, heartbeat checks)
- Connect to 20+ AI models (Claude, GPT, Gemini, DeepSeek, local models)

**236K+ GitHub stars. 52 built-in skills. 3,200+ community skills. MIT licensed.**

---

## Quick Start (5 Minutes)

### 1. Get a VPS

Rent an Ubuntu VPS. Minimum: 2 CPU, 2GB RAM (~$5-7/month on [Hetzner](https://hetzner.com)).

```bash
ssh root@your-server-ip
apt update && apt upgrade -y && apt install curl -y
```

### 2. Install OpenClaw

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
source ~/.bashrc
```

### 3. Run Setup Wizard

```bash
openclaw onboard --install-daemon
```

The wizard will ask you to:
- Choose an AI model (Claude, Gemini, GPT, or local)
- Enter your API key
- Connect a messaging channel (Telegram recommended)
- Select skills

### 4. Connect Telegram

1. Open [@BotFather](https://t.me/BotFather) in Telegram
2. Send `/newbot`, follow steps, copy the token
3. Enter token during setup
4. Send `/start` to your new bot
5. Copy the pairing code and run:

```bash
openclaw pairing approve telegram <code>
```

### 5. Done!

Message your bot. It works. Verify with:

```bash
openclaw doctor
```

---

## Full Guide - Table of Contents

| # | Topic | What You'll Learn |
|---|-------|-------------------|
| 01 | [What is OpenClaw](docs/01-what-is-openclaw.md) | Architecture, history, core components |
| 02 | [Installation](docs/02-installation.md) | VPS setup, Docker, WSL2, cloud platforms, Oracle Free Tier |
| 03 | [Configuration](docs/03-configuration.md) | Config file reference, JSON5 format, examples |
| 04 | [Channels](docs/04-channels.md) | Telegram, WhatsApp, Discord, Slack, Signal setup |
| 05 | [Workspace & Memory](docs/05-workspace-memory.md) | AGENTS.md, SOUL.md, memory system, daily logs |
| 06 | [Tools](docs/06-tools.md) | exec, browser, file tools - what the agent can DO |
| 07 | [Skills & ClawHub](docs/07-skills-clawhub.md) | Skill marketplace, top skills, creating custom skills |
| 08 | [Automation](docs/08-automation.md) | Cron jobs, heartbeat, webhooks, scheduled tasks |
| 09 | [Multi-Agent](docs/09-multi-agent.md) | Multiple agents on one Gateway, routing, isolation |
| 10 | [Security](docs/10-security.md) | Best practices, ClawHavoc incident, hardening |
| 11 | [Models & Providers](docs/11-models-providers.md) | 20+ LLM providers, pricing, free options |
| 12 | [Cost Optimization](docs/12-cost-optimization.md) | Token management, caching, budget strategies |
| 13 | [Nodes & Devices](docs/13-nodes-devices.md) | iOS, Android, macOS apps, camera, voice |
| 14 | [Troubleshooting](docs/14-troubleshooting.md) | Common errors, diagnostic commands, fixes |
| 15 | [Resources](docs/15-resources.md) | Official docs, community guides, videos, tools |

---

## Cost Overview

| Scenario | VPS | API Cost | Total/month |
|----------|-----|----------|-------------|
| **Free** (Gemini/Ollama) | $7 | $0 | **$7** |
| **Budget** (Haiku 4.5) | $7 | $3-10 | **$10-17** |
| **Standard** (Sonnet) | $7 | $25-55 | **$32-62** |
| **Premium** (Opus) | $7 | $140+ | **$150+** |

> The API model you choose determines 90% of your costs. Start with free models, upgrade as needed.

See [Cost Optimization](docs/12-cost-optimization.md) for detailed strategies.

---

## Who is this guide for?

- **Beginners** who want their first AI agent running today
- **Developers** who want to understand the architecture deeply
- **Power users** who want to optimize costs and set up multi-agent systems
- **Security-conscious users** who want to self-host safely

---

## About

Written by **Mykyta Haida** ([@MykytaHaida](https://x.com/MykytaHaida))

This guide compiles information from:
- [Official OpenClaw Documentation](https://docs.openclaw.ai/)
- [OpenClaw GitHub Repository](https://github.com/openclaw/openclaw) (236K+ stars)
- Community guides and tutorials
- Personal experience running OpenClaw

---

## Contributing

Found an error? Have something to add? Open an issue or submit a PR.

---

## License

This guide is licensed under the [MIT License](LICENSE).

OpenClaw itself is also [MIT licensed](https://github.com/openclaw/openclaw/blob/main/LICENSE).
