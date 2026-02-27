# Nodes & Devices

Nodes are physical devices connected to Gateway. They give the agent eyes, ears, and hands in the physical world.

---

## What are Nodes?

Gateway on the server is the brain. Nodes on your devices are the senses.

| Device | Capabilities |
|--------|-------------|
| **macOS app** | Menu bar, voice commands, screen capture, dev tools |
| **iOS app** | Camera, canvas, pairing, Siri integration |
| **Android app** | SMS, camera, screen recording, 4-step onboarding |
| **Headless node** | Remote server capabilities, exec |

Nodes connect to Gateway via WebSocket and expand what the agent can "see" and "do."

---

## macOS Companion App

### Features
- **Menu bar access** - quick chat without switching apps
- **Voice control** - talk to your agent
- **Screen capture** - agent can see your screen
- **Dev mode** - for development and debugging

### Setup
1. Download OpenClaw macOS app
2. Launch and enter your Gateway address
3. If remote: use Tailscale address
4. Node auto-registers with Gateway

### Available Commands
| Command | What it does |
|---------|-------------|
| `screen.capture` | Take screenshot of Mac screen |
| `system.run` | Run commands on Mac |
| `canvas.draw` | Draw on screen overlay |

---

## iOS App

### Features
- **Camera capture** - photo and video (front/rear, 60s max)
- **Canvas** - drawing/annotation tool
- **Pairing** - connect to Gateway
- **Siri** - voice command integration

### Setup
1. Install OpenClaw from App Store
2. Open app, enter Gateway address
3. Pair with code exchange
4. Grant camera/microphone permissions

### Available Commands
| Command | What it does |
|---------|-------------|
| `camera.capture` | Take photo (front or rear) |
| `camera.video` | Record video (up to 60s) |
| `location.get` | Get GPS coordinates |
| `canvas` | Interactive drawing |

---

## Android App

### Features
- **SMS access** - read and send text messages
- **Camera** - photo and video capture
- **Screen recording** - capture screen activity
- **4-step onboarding** - Connect, Chat, Voice, Screen, Settings

### Setup
1. Install OpenClaw from Play Store
2. Follow 4-step onboarding flow
3. Grant permissions (SMS, camera, screen recording)
4. Connect to Gateway

---

## Headless Node

Run a node on any remote server without a GUI:

```bash
# On the remote machine:
openclaw node start --gateway ws://your-gateway:18789
```

The headless node:
- Provides exec capabilities on the remote machine
- Connects to Gateway via WebSocket
- Can run commands, access files
- Useful for managing multiple servers from one agent

---

## Voice / Talk Mode

OpenClaw supports voice interaction through the Talk feature.

### Setup

```json5
{
  "talk": {
    "enabled": true,
    "provider": "elevenlabs",
    "voice": "rachel"           // ElevenLabs voice name
  }
}
```

### Features
- Text-to-speech responses
- Voice note transcription (with Groq Whisper)
- Voice aliases (different voices for different agents)
- Interrupt on speech (agent stops talking when you start)

### Voice Note Transcription

Enable Whisper for automatic voice note transcription:

```json5
{
  "transcription": {
    "provider": "groq",         // groq | openai
    "apiKey": "your-groq-key"
  }
}
```

When someone sends a voice note in Telegram/WhatsApp, it's automatically transcribed to text.

---

## Voice Wake

Wake word detection for hands-free interaction:

```json5
{
  "voiceWake": {
    "enabled": true,
    "wakeWord": "hey clawd"     // Custom wake word
  }
}
```

Say the wake word, and the agent starts listening.

---

## Media Understanding

Nodes enable the agent to understand media:

| Media Type | Capability |
|------------|-----------|
| **Photos** | Vision analysis, OCR, object detection |
| **Videos** | Frame extraction and analysis |
| **Audio** | Transcription, language detection |
| **Screen** | UI analysis, element detection |

---

## Practical Example: Remote Monitoring

### Scenario
You want to check what's on your home Mac screen from your phone.

### Setup
1. Gateway runs on VPS
2. macOS app installed on home Mac, connected via Tailscale
3. Telegram on your phone

### Usage
1. You message on Telegram: "Show me my Mac screen"
2. Agent calls `screen.capture` on the Mac node
3. Mac takes screenshot, sends to Gateway
4. Agent sends screenshot to your Telegram

No VNC or TeamViewer needed.

---

## Node Management

```bash
# List connected nodes
openclaw nodes list

# Check node status
openclaw nodes status

# Pair a new node
openclaw nodes pair

# Remove a node
openclaw nodes remove <nodeId>
```

---

[<-- Previous: Cost Optimization](12-cost-optimization.md) | [Next: Troubleshooting -->](14-troubleshooting.md)
