# ZeroClaw Releases

Prebuilt binaries for [ZeroClaw](https://github.com/b0xtch/zeroclaw) — the open-source AI agent framework with built-in channels, tools, memory, and CRON scheduling.

> Built from `b0xtch/zeroclaw` (community fork, original: `zeroclaw-labs/zeroclaw`)

---

## Available Binaries

| Version | Platform | Architecture | Download |
|---------|----------|-------------|----------|
| v0.6.7  | Linux    | ARM64 (aarch64) | [zeroclaw-arm64](https://github.com/Silverstar187/zeroclaw-releases/releases/download/v0.6.7/zeroclaw-arm64) |

---

## Quick Deploy

### ARM64 (Hetzner CAX21, Ampere, Raspberry Pi 4/5)

```bash
curl -L https://github.com/Silverstar187/zeroclaw-releases/releases/download/v0.6.7/zeroclaw-arm64 \
  -o /usr/local/bin/zeroclaw && chmod +x /usr/local/bin/zeroclaw
zeroclaw --version
```

---

## What is ZeroClaw?

ZeroClaw is a self-hosted AI agent runtime. One binary, one config file — runs your personal AI assistant across messaging platforms.

**Built-in Channels:** Telegram, WhatsApp, Discord, Slack, Signal, Matrix, Email, Voice Call, iMessage, Reddit, Twitter/X, Nostr, Bluesky, and more.

**Built-in Tools:** Google Calendar/Drive/Gmail, Microsoft 365, CRON Scheduler, Web Search, Memory (persistent per user), MCP Client, Notion, Jira, PDF, Image Generation, Shell, and more.

**Key Features:**
- Session isolation per sender ID — one instance, unlimited users
- Persistent memory per conversation (`brain.db`)
- CRON-based reminders and routines
- Multi-model routing (OpenAI, Anthropic, OpenRouter, local models)
- Daemon mode with gateway + channels + CRON in one process

---

## Build from Source (ARM64)

```bash
# Prerequisites: Rust installed
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
source ~/.cargo/env

# Clone and build
git clone --depth=1 https://github.com/b0xtch/zeroclaw /tmp/zeroclaw-src
cd /tmp/zeroclaw-src
cargo build --release  # ~12 min on Hetzner CAX21

cp target/release/zeroclaw /usr/local/bin/zeroclaw
chmod +x /usr/local/bin/zeroclaw
```

Build time: ~12 minutes on Hetzner CAX21 (4 cores ARM64, 8GB RAM)

---

## License

See [b0xtch/zeroclaw](https://github.com/b0xtch/zeroclaw) for license information.
