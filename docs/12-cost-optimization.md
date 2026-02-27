# Cost Optimization

API costs dominate your OpenClaw spending. A $7/month VPS is nothing compared to potentially $100+/month in API fees. Here's how to control it.

---

## Real Monthly Cost Breakdown

| Scenario | VPS | API | Total |
|----------|-----|-----|-------|
| **Free** (Gemini Flash / Ollama) | $7 | $0 | **$7/mo** |
| **Budget** (Haiku 4.5, ~1000 msgs) | $7 | $3-10 | **$10-17/mo** |
| **Standard** (Sonnet, ~500 msgs) | $7 | $25-55 | **$32-62/mo** |
| **Power user** (Sonnet, ~2000 msgs) | $7 | $100-200 | **$107-207/mo** |
| **Premium** (Opus, ~1000 msgs) | $7 | $140+ | **$150+/mo** |
| **Unoptimized 24/7** (Opus) | $7 | $800-1500 | **$800-1500/mo** |

> The model you choose determines **90%** of your costs.

---

## 6 Optimization Strategies

### 1. Smart Model Routing

Not every task needs the most expensive model. Route by complexity:

```json5
{
  "agent": {
    "model": "anthropic/claude-haiku-4-5"      // Default: cheap & fast
  },
  "channels": {
    "telegram": {
      "model": "anthropic/claude-sonnet-4-6"    // Personal: premium
    },
    "discord": {
      "model": "google/gemini-2.5-flash"        // Group chat: budget
    }
  }
}
```

**Impact:** 50-80% cost reduction vs using Opus everywhere.

### 2. Context Management

Context accumulation is the biggest cost black hole. System prompts alone are **5,000-10,000 tokens** resent with every API call.

**Solutions:**
- Keep AGENTS.md, SOUL.md, USER.md concise (not novels)
- Reset sessions regularly (idle timeout)
- Enable compaction for long conversations

```json5
{
  "session": {
    "resetMode": "idle",
    "idleTimeout": "24h",
    "compaction": {
      "memoryFlush": true
    }
  }
}
```

### 3. Prompt Caching

Anthropic's prompt caching stores repeated context (system prompts, workspace files) and charges **10% of normal input price** on cache hits.

This happens automatically for repeated context. Your bootstrap files (AGENTS.md, SOUL.md, USER.md) get cached.

**Impact:** Up to **90% savings** on input tokens for repeated conversations.

### 4. Model Failover (Not Just for Reliability)

Use failover to automatically switch to cheaper models when the primary hits rate limits:

```json5
{
  "agent": {
    "model": "anthropic/claude-sonnet-4-6"
  },
  "models": {
    "failover": [
      "google/gemini-2.5-flash",     // 20x cheaper
      "deepseek/deepseek-v3"          // 10x cheaper
    ]
  }
}
```

When Sonnet rate-limits, it falls back to Gemini Flash instead of failing.

### 5. Local Models as Fallback

Ollama models cost $0 per token. Use them for simple tasks:

```bash
# Install Ollama
curl -fsSL https://ollama.com/install.sh | sh
ollama pull qwen2.5-coder:7b
```

Route simple conversations to local, complex tasks to cloud.

### 6. Batch API (50% Discount)

For non-urgent tasks, Anthropic's Batch API offers **50% off all tokens**:
- Input: $2.50/MTok instead of $5.00 (Opus)
- Output: $12.50/MTok instead of $25.00 (Opus)

Combined with caching, this stacks for maximum savings.

---

## Budget Configurations

### $7/month (Free API)

```json5
{
  "agent": {
    "model": "google/gemini-2.5-flash"
  }
}
```

Good enough for casual use. Limited tool reliability.

### $15/month (Budget)

```json5
{
  "agent": {
    "model": "anthropic/claude-haiku-4-5"
  },
  "models": {
    "failover": ["google/gemini-2.5-flash"]
  }
}
```

Reliable tool calls. Falls back to free model on rate limits.

### $50/month (Standard)

```json5
{
  "agent": {
    "model": "anthropic/claude-sonnet-4-6"
  },
  "models": {
    "failover": [
      "anthropic/claude-haiku-4-5",
      "google/gemini-2.5-flash"
    ]
  },
  "session": {
    "resetMode": "idle",
    "idleTimeout": "12h"
  }
}
```

High quality with cost protection.

### $100+/month (Power User)

```json5
{
  "agents": {
    "work": { "model": "anthropic/claude-sonnet-4-6" },
    "personal": { "model": "google/gemini-2.5-flash" },
    "monitor": { "model": "anthropic/claude-haiku-4-5" }
  }
}
```

Multi-agent with optimized model per role.

---

## Rate Limit Troubleshooting

### Symptoms
- 429 errors in logs
- "Rate limit exceeded" messages
- Agent stops responding temporarily

### Solutions

1. **Check your tier:** `openclaw models status`
2. **Upgrade tier:** Increase deposit at console.anthropic.com
3. **Add failover models:** Automatic switch on 429
4. **Distribute keys:** Use multiple API keys for load balancing
5. **Reduce context:** Shorter workspace files = fewer tokens per request
6. **Reset sessions:** Clear old sessions to reduce history size

### Rate Limit Behavior

When a 429 occurs:
1. Provider enters cooldown period
2. If failover is configured: switches to next model
3. If no failover: retries after cooldown
4. Does NOT auto-switch without explicit failover config

---

## Monitoring Costs

```bash
# Check token usage
openclaw models usage

# View per-session costs
openclaw sessions list --costs
```

Track your spending regularly. Set budget alerts at the API provider level (Anthropic, OpenAI, etc.).

---

## Cost Comparison: Per-Message Estimates

| Model | Avg tokens/msg | Cost/message | 1000 msgs/mo |
|-------|---------------|-------------|-------------|
| Claude Opus 4.6 | ~3000 | ~$0.14 | **$140** |
| Claude Sonnet 4.6 | ~3000 | ~$0.05 | **$50** |
| Claude Haiku 4.5 | ~3000 | ~$0.001 | **$1** |
| Gemini 2.5 Flash | ~3000 | ~$0.0005 | **$0.50** |
| DeepSeek V3 | ~3000 | ~$0.003 | **$3** |
| Ollama (local) | Any | $0 | **$0** |

> These are rough estimates. Actual costs vary by conversation length, tool usage, and context size.

---

[<-- Previous: Models & Providers](11-models-providers.md) | [Next: Nodes & Devices -->](13-nodes-devices.md)
