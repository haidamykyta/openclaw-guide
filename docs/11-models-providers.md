# Models & Providers

OpenClaw supports 20+ AI model providers. You're not locked to any single provider.

---

## Supported Providers

| Provider | Models | Local/Cloud | Auth |
|----------|--------|-------------|------|
| **Anthropic** | Claude Opus/Sonnet/Haiku | Cloud | API key |
| **OpenAI** | GPT-4o, o1, o3 | Cloud | API key |
| **Google** | Gemini 2.5 Flash/Pro | Cloud | API key |
| **DeepSeek** | V3, Reasoner | Cloud | API key |
| **xAI** | Grok | Cloud | API key |
| **Mistral** | Large, Medium, Small | Cloud | API key |
| **Groq** | Llama, Mixtral | Cloud | API key (free tier) |
| **Cerebras** | Llama | Cloud | API key |
| **OpenRouter** | 200+ models | Cloud | API key |
| **HuggingFace** | Various | Cloud | API key |
| **GitHub Copilot** | GPT-4o | Cloud | OAuth |
| **Kilo** | Various | Cloud | API key (free tier) |
| **Vercel AI** | Various | Cloud | API key |
| **NVIDIA** | Various | Cloud | API key |
| **Moonshot** | Kimi K2.5 | Cloud | API key |
| **Qwen** | Qwen 3.5 | Cloud | OAuth |
| **Ollama** | Any local model | **Local** | None |
| **vLLM** | Any local model | **Local** | None |
| **LM Studio** | Any local model | **Local** | None |
| **LiteLLM** | Proxy for 100+ | Proxy | Config |

---

## Pricing Comparison (February 2026)

### Anthropic (Claude)

| Model | Input $/MTok | Output $/MTok | Per message (est.) |
|-------|-------------|--------------|-------------------|
| **Claude Opus 4.6** | $5.00 | $25.00 | ~$0.14 |
| **Claude Sonnet 4.6** | $3.00 | $15.00 | ~$0.05 |
| **Claude Haiku 4.5** | $1.00 | $5.00 | ~$0.001 |
| Claude Haiku 3 | $0.25 | $1.25 | ~$0.0005 |

**Cost reduction levers:**
- Prompt caching: cache hits cost **10%** of base input price
- Batch API: **50% discount** on all tokens
- Combined: caching + batching stack for maximum savings

### OpenAI

| Model | Input $/MTok | Output $/MTok |
|-------|-------------|--------------|
| GPT-4o | $2.50 | $10.00 |
| GPT-4o mini | $0.15 | $0.60 |
| o1 | $15.00 | $60.00 |
| o3-mini | $1.10 | $4.40 |

### Google (Gemini)

| Model | Input $/MTok | Output $/MTok | Notes |
|-------|-------------|--------------|-------|
| **Gemini 2.5 Flash** | $0.15 | $0.60 | **Best budget option** |
| Gemini 2.5 Pro | $1.25 | $5.00 | Good quality |
| Gemini 2.0 Flash | Free tier | Free tier | Limited |

### DeepSeek

| Model | Input $/MTok | Output $/MTok | Notes |
|-------|-------------|--------------|-------|
| **DeepSeek V3.2** | $0.28 | $1.10 | **10-50x cheaper than Opus** |
| DeepSeek Reasoner | $0.55 | $2.19 | Good for reasoning |

### Other

| Model | Cost | Notes |
|-------|------|-------|
| **Kimi K2.5** | $0.50/$2.40 per MTok | 200+ step tool chains |
| **Groq (Llama 3.3)** | Free tier | Ultra-fast inference |
| **Ollama (local)** | $0 | Requires GPU/CPU |
| **OpenRouter** | Varies | 50 free requests/day |

---

## Free Options

| Model | How to Get | Quality | Best For |
|-------|-----------|---------|----------|
| **Gemini 2.5 Flash** | ai.google.dev - free API key | Good | Simple tasks, budget setup |
| **Groq (Llama 3.3)** | console.groq.com - free tier | Good | Fast inference |
| **Qwen (Vision/Coder)** | Built-in OAuth via Gmail | Medium | Vision tasks |
| **Kimi K2.5** | build.nvidia.com (NVIDIA) | Good | Tool-heavy workflows |
| **OpenRouter free** | openrouter.ai - 50 req/day | Varies | Testing models |
| **Ollama** | Self-hosted, any model | Depends on hardware | Full privacy, zero cost |

### Community Poll: Best Affordable Model

From GitHub Discussion #12267:
- **26%** voted **Kimi K2.5**
- **17%** voted **Gemini 3 Flash**
- **16%** voted **local solutions** (Ollama)

---

## Rate Limit Tiers (Anthropic)

| Tier | Deposit | Requests/min | Input tokens/min | Output tokens/min |
|------|---------|-------------|-----------------|------------------|
| Tier 1 | $5 | 50 | 30,000 | 8,000-10,000 |
| Tier 2 | $40 | Higher | Higher | Higher |
| Tier 3 | $200 | Higher | Higher | Higher |
| Tier 4 | $400+ | 4,000 | 2,000,000 | 400,000-800,000 |

For personal OpenClaw use, **Tier 1 is sufficient** (50 requests/minute). Upgrade by increasing your cumulative deposit.

---

## Model Configuration

### Single Model

```json5
{
  "agent": {
    "model": "anthropic/claude-sonnet-4-6"
  }
}
```

### Model with Failover

```json5
{
  "agent": {
    "model": "anthropic/claude-sonnet-4-6"
  },
  "models": {
    "failover": [
      "google/gemini-2.5-flash",
      "deepseek/deepseek-v3"
    ]
  }
}
```

When primary model hits rate limits (429 error), OpenClaw automatically switches to the next model.

### Per-Channel Models

```json5
{
  "channels": {
    "telegram": {
      "model": "anthropic/claude-sonnet-4-6"     // Premium for personal
    },
    "discord": {
      "model": "google/gemini-2.5-flash"          // Budget for groups
    }
  }
}
```

### Multiple API Keys (Load Balancing)

Distribute requests across multiple keys:

```json5
{
  "models": {
    "anthropic": {
      "apiKeys": [
        "sk-ant-key1...",
        "sk-ant-key2...",
        "sk-ant-key3..."
      ]
    }
  }
}
```

---

## Local Models with Ollama

### Setup

```bash
# Install Ollama
curl -fsSL https://ollama.com/install.sh | sh

# Pull a model
ollama pull qwen2.5-coder:7b

# Verify
ollama list
```

### Config

```json5
{
  "agent": {
    "model": "ollama/qwen2.5-coder:7b"
  }
}
```

### Recommended Models by Hardware

| RAM | Recommended Model | Notes |
|-----|------------------|-------|
| 8 GB | `nanbeige4.1-3b` | Best speed/capability tradeoff |
| 16 GB | `qwen2.5-coder:14b` | Good coding ability |
| 32 GB | `qwen2.5-coder:32b` | Best local results |
| 64 GB+ | `llama3.3:70b` | Near-cloud quality |

### Pros and Cons

**Pros:**
- $0 per token (after hardware)
- Complete privacy - nothing leaves your machine
- No rate limits
- No API key needed

**Cons:**
- Requires decent hardware (GPU recommended)
- Slower than cloud APIs
- Tool-calling reliability varies by model
- Quality gap vs Claude/GPT for complex tasks

---

## Tool-Calling Reliability

Not all models handle tool calls equally well:

| Model | Tool Call Reliability | Notes |
|-------|---------------------|-------|
| Claude Sonnet/Opus | Excellent | Best for complex tool chains |
| **Claude Haiku 4.5** | Excellent | Best budget option for reliable tools |
| GPT-4o | Very good | Solid alternative |
| Gemini 2.5 Flash | Good | Occasional issues with complex chains |
| DeepSeek V3 | Good | Mostly reliable |
| Kimi K2.5 | Good | Handles 200+ step chains |
| DeepSeek Reasoner | Poor | Malformed tool schemas |
| Small local models | Variable | Test thoroughly |

**Recommendation:** If your agent uses tools heavily (exec, browser), use Claude Haiku 4.5 or better. If it's mainly chat, cheaper models work fine.

---

## Checking Models

```bash
# List available models
openclaw models list

# Check model status and auth
openclaw models status

# Test a model
openclaw models test anthropic/claude-haiku-4-5
```

---

[<-- Previous: Security](10-security.md) | [Next: Cost Optimization -->](12-cost-optimization.md)
