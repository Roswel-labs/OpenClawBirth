# OpenClaw RPi

> **Vibe coding project.** Claude Code built this repo and performed the entire installation autonomously. That means you can hand this repo to Claude Code and have it install OpenClaw for you — just point it at [INSTALL.md](INSTALL.md) and let it drive.

Config and install guide for running [OpenClaw](https://github.com/openclaw/openclaw) as a persistent personal AI assistant on a Linux server (tested on Raspberry Pi 5 / Ubuntu 24.04).

## What this is

OpenClaw is a self-hosted AI assistant daemon. This repo contains:

- **[INSTALL.md](INSTALL.md)** — a complete, step-by-step install guide (generic, no secrets)
- **[example_workspace/](example_workspace/)** — template workspace files to customize the bot's identity, trust model, and behavior
- **workspace/** — your bot-specific files (gitignored, never committed)

The bot runs as a dedicated Linux user, authenticated via Claude Code's subscription auth (no API key required), exposed through a local gateway, and connected to Discord.

## Quick start

1. Clone this repo on your local machine
2. Copy `example_workspace/` to `workspace/` and fill in the placeholders
3. Create a `.env` file with your secrets (see [INSTALL.md §0](INSTALL.md#0-configure-your-env-file))
4. Follow [INSTALL.md](INSTALL.md) step by step

## Structure

```
.
├── INSTALL.md          # Full install guide (generic, no specifics)
├── example_workspace/  # Template workspace files
│   ├── SOUL.md         # Bot identity, rules, trust hierarchy
│   ├── USER.md         # Primary user profile
│   ├── FRIENDS.md      # Approved contacts and channel IDs
│   ├── TOOLS.md        # Available tools
│   └── HEARTBEAT.md    # Heartbeat / keepalive config
└── workspace/          # Your customized files (gitignored)
```

## Design principles

- **Secrets stay local** — `.env` and `workspace/` are gitignored; secrets are injected at push time via `envsubst`
- **Minimal surface area** — gateway binds to loopback only, token-auth required
- **Linger-based persistence** — runs as a systemd user service with `loginctl enable-linger`
- **No API key** — authenticates via `claude setup-token` from an existing Claude Code install

## Security

The installation process is security-first by design:

- Gateway binds to loopback only — never exposed on the network
- Token auth required on all gateway connections
- All secrets stored only on your local machine in `.env`; injected via `envsubst` at push time, never committed
- Tokens in the systemd service file are protected with `chmod 600`
- OpenClaw config stores tokens as env refs, not plaintext
- A full security audit checklist is included in [INSTALL.md §11](INSTALL.md#11-security-audit)

Running an AI assistant with shell access on a server carries inherent risk. Review the install guide and understand what you are deploying before running it.

## Disclaimer

This is a personal research project. It is provided as-is, with no guarantees of correctness, security, or fitness for any purpose. The author bears no responsibility for any damage, data loss, security incidents, or other consequences arising from use of this material. Use at your own risk.

## Requirements

- Linux server (Ubuntu/Debian recommended)
- Node.js 24 (minimum: Node 22.16+)
- Claude Code installed and authorized on your local machine
- A Discord bot token (for the Discord channel)

## License

[MIT](LICENSE)
