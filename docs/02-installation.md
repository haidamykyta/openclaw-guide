# Installation

## System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| CPU | 2 cores | 4 cores |
| RAM | 2 GB | 4 GB (8 GB for browser tool) |
| Storage | 10 GB SSD | 20 GB SSD |
| OS | Ubuntu 22.04+ | Ubuntu 24.04 LTS |
| Node.js | v22+ | Latest LTS |
| Network | Stable connection | Low latency to API providers |

---

## Where to Run OpenClaw

### Option 1: VPS (Recommended)

Runs 24/7, isolated from your personal machine, safe.

| Provider | Plan | Specs | Price | Notes |
|----------|------|-------|-------|-------|
| **Hetzner** | CX22 | 2 vCPU, 4GB RAM | ~EUR 5-7/mo | Best value, 20TB bandwidth |
| **Hetzner** | CX32 | 4 vCPU, 8GB RAM | ~EUR 16/mo | For browser tool |
| **DigitalOcean** | Basic | 1 vCPU, 2GB RAM | $6-12/mo | Good docs, easy UI |
| **Timeweb** | Minimal | 2 vCPU, 2GB RAM | ~300 RUB/mo | Good for Russia/CIS |
| **Oracle Cloud** | Always Free | 4 ARM CPUs, 24GB RAM | **$0/mo** | Best free option |
| **ProfitServer** | M | 2 vCPU, 4GB RAM | ~$10/mo | VPN-friendly |

**Recommendation:** Hetzner CX22 for the best price/performance. Oracle Cloud if you want $0/month.

### Option 2: WSL2 on Windows

Good for testing, not for 24/7 operation. May not persist through Windows restarts.

### Option 3: macOS / Linux

Direct install on your machine. Good for development and testing.

### Option 4: Docker

Isolated, reproducible, recommended for security-conscious users.

---

## Method 1: Quick Install Script (Recommended)

### Step 1: Prepare Your VPS

```bash
# Connect to your server
ssh root@your-server-ip

# Update system
apt update && apt upgrade -y

# Install essentials
apt install curl gnupg lsb-release jq fail2ban ufw -y

# Set up firewall
ufw allow OpenSSH
ufw enable
```

### Step 2: Install OpenClaw

**Linux / macOS:**
```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

**Windows (PowerShell):**
```powershell
iwr -useb https://openclaw.ai/install.ps1 | iex
```

This installs Node.js 22+ and OpenClaw automatically.

**Restart your terminal after installation:**
```bash
source ~/.bashrc
```

**Verify:**
```bash
openclaw --version
```

### Step 3: Run Setup Wizard

```bash
openclaw onboard --install-daemon
```

The wizard walks you through:

1. **AI Model** - Choose provider (Anthropic, Google, OpenAI, Ollama)
2. **API Key** - Enter your key for the chosen provider
3. **Channel** - Connect Telegram/WhatsApp/Discord
4. **Skills** - Select capabilities you want
5. **Daemon** - Enable auto-start on boot

The `--install-daemon` flag ensures OpenClaw starts automatically if the server reboots.

### Step 4: Verify Everything Works

```bash
openclaw doctor        # Full diagnostic
openclaw gateway status  # Check Gateway
openclaw status --all    # Everything at once
```

---

## Method 2: Docker

```bash
# Clone the repository
git clone https://github.com/openclaw/openclaw.git
cd openclaw

# Copy and edit environment config
cp .env.example .env
nano .env
# Add your API keys and channel tokens

# Start with Docker Compose
docker-compose up -d

# Check logs
docker-compose logs -f
```

### Docker Security Rules

- **Never** mount your home directory into the container
- **Never** mount the Docker socket
- Use read-only filesystems where possible
- Drop Linux capabilities, run as non-root
- Mount only directories the agent actually needs
- Monitor resource usage: `docker stats`
- Consider log rotation (logs accumulate over time)

### Docker Compose Example

```yaml
version: '3.8'
services:
  openclaw:
    image: openclaw/openclaw:latest
    restart: unless-stopped
    volumes:
      - ./data:/home/openclaw/.openclaw
    environment:
      - ANTHROPIC_API_KEY=sk-ant-xxx
    ports:
      - "127.0.0.1:18789:18789"  # Only localhost!
```

---

## Method 3: WSL2 (Windows)

1. **Enable WSL2:**
```powershell
wsl --install -d Ubuntu-24.04
```

2. **Open Ubuntu terminal and install:**
```bash
curl -fsSL https://openclaw.ai/install.sh | bash
source ~/.bashrc
openclaw onboard --install-daemon
```

3. WSL2 runs in background. Access via Windows Terminal.

> **Note:** WSL2 may not persist through Windows restarts. For 24/7 operation, use a VPS instead.

---

## Method 4: Ansible (Automated Hardened Install)

For production deployments with built-in security hardening:

```bash
git clone https://github.com/openclaw/openclaw-ansible.git
cd openclaw-ansible

# Edit inventory with your server details
cp inventory.example inventory
nano inventory

# Run playbook
ansible-playbook site.yml
```

This automatically:
- Installs Node.js and OpenClaw
- Sets up systemd service
- Configures firewall (UFW)
- Sets up fail2ban
- Creates non-root user
- Enables automatic updates
- Hardens SSH configuration

---

## Method 5: Nix

```bash
nix profile install github:openclaw/nix-openclaw
```

Or with flakes in your `flake.nix`:
```nix
{
  inputs.openclaw.url = "github:openclaw/nix-openclaw";
}
```

---

## Method 6: Cloud Platforms

### Fly.io
```bash
flyctl launch --from https://github.com/openclaw/openclaw
```

### Railway
One-click deploy from the OpenClaw template on Railway.app.

### Render
One-click deploy from the OpenClaw template on Render.com.

### Google Cloud Platform
```bash
# Create VM
gcloud compute instances create openclaw-vm \
  --machine-type=e2-small \
  --image-family=ubuntu-2404-lts \
  --image-project=ubuntu-os-cloud

# SSH in and install
gcloud compute ssh openclaw-vm
curl -fsSL https://openclaw.ai/install.sh | bash
openclaw onboard --install-daemon
```

### Oracle Cloud Free Tier ($0/month)

Oracle offers an **"Always Free"** tier with 4 ARM CPUs and 24GB RAM:

1. Create account at [cloud.oracle.com](https://cloud.oracle.com)
2. Create Compute instance: Ampere A1 (ARM), Ubuntu 24.04
3. SSH in and install normally:
```bash
curl -fsSL https://openclaw.ai/install.sh | bash
openclaw onboard --install-daemon
```
4. Configure security list: only open port 22 (SSH). Use Tailscale for Gateway access.

This is the **best free option** available - significantly more powerful than most paid VPS plans.

### DigitalOcean / Hostinger

Both offer **one-click OpenClaw templates** - pre-configured droplets/instances ready to go.

---

## Getting API Keys

### Anthropic (Claude) - Recommended

1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Sign up / Log in
3. Go to **API Keys** -> **Create Key**
4. Copy key (format: `sk-ant-api03-...`)
5. Add minimum **$5 credit** (unlocks Tier 1: 50 requests/minute)

### Google (Gemini) - Best Free Option

1. Go to [ai.google.dev](https://ai.google.dev) or [aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey)
2. Sign in with Google account
3. Create API key
4. **No credit card required** - free tier available

### OpenAI (GPT)

1. Go to [platform.openai.com](https://platform.openai.com)
2. Create API key
3. Add credit ($5+)

### DeepSeek

1. Go to [platform.deepseek.com](https://platform.deepseek.com)
2. Create API key
3. Add minimum $5 credit

### Ollama (Local Models - Free)

1. Install Ollama:
```bash
curl -fsSL https://ollama.com/install.sh | sh
```
2. Pull a model:
```bash
ollama pull qwen2.5-coder:7b    # 7B parameter model
ollama pull llama3.3:8b          # Meta's Llama 3.3
ollama pull deepseek-r1:7b       # DeepSeek reasoning
```
3. No API key needed - runs entirely local

---

## Recommended Additional APIs

| Service | Purpose | Where to Get | Cost |
|---------|---------|-------------|------|
| **Groq Whisper** | Voice note transcription | [console.groq.com/keys](https://console.groq.com/keys) | Free tier |
| **Brave Search** | Web search capability | [brave.com/search/api](https://brave.com/search/api) | Free tier |
| **ElevenLabs** | Text-to-speech / voice | [elevenlabs.io](https://elevenlabs.io) | Free tier |
| **Perplexity** | AI-powered search | [perplexity.ai](https://perplexity.ai) | Paid |

---

## Post-Installation Commands

```bash
# Check everything is working
openclaw doctor

# Start Gateway manually (if not daemonized)
openclaw gateway

# Open web dashboard
openclaw dashboard
# Opens at http://127.0.0.1:18789/

# Check full status
openclaw status --all

# View logs
openclaw logs --follow
```

---

## Updating

```bash
# Recommended
openclaw update

# Or via npm
npm update -g openclaw
```

---

## Uninstalling

```bash
openclaw uninstall
```

This removes the binary but **preserves your data** in `~/.openclaw/`. Delete that folder manually if you want a clean removal.

---

[<-- Previous: What is OpenClaw](01-what-is-openclaw.md) | [Next: Configuration -->](03-configuration.md)
