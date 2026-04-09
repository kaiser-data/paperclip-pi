# Running a Personal AI Company on a Raspberry Pi

> A self-hosted AI orchestration setup — multiple AI assistants, one command center, running 24/7 on a device the size of a credit card.

**Setup date:** April 9, 2026  
**Hardware:** Raspberry Pi (pi-claw-agent)  
**Software:** [Paperclip](https://github.com/paperclipai/paperclip) v2026.403.0

---

## The Big Picture

Imagine having a small team of AI assistants — each one specialized, each one always on, each one able to be given tasks and report back. That's what this setup does, running entirely on a Raspberry Pi sitting on a desk.

**[Paperclip](https://paperclip.ing)** is the manager. It gives each AI assistant a role, a schedule, and a goal. Every 30 seconds it checks in with each assistant ("heartbeat"), hands out work, and tracks what gets done.

The AI assistants ("agents") in this setup:

| Assistant | What it does |
|---|---|
| **Claude** (Anthropic) | General-purpose reasoning, writing, and coding — already installed on this Pi |
| **OpenClaw** | A local AI gateway running on this Pi — connected directly |
| **Featherless AI** | Access to 100s of open-source AI models (Llama, DeepSeek, Mistral, etc.) via a single API |

---

## The Hardware

A **Raspberry Pi** — a $80 single-board computer — running as a always-on server:

- 7.6 GB memory
- 46 GB storage
- Connected to the internet via home network
- Accessible securely from anywhere via [Tailscale](https://tailscale.com) (a private VPN)

No cloud fees. No subscription for the server. Everything runs at home.

---

## Two Workspaces

Two independent Paperclip environments are running side by side on the same Pi:

### Workspace 1 — Main
The primary environment. This is where Claude and Featherless AI agents live and receive tasks through the Paperclip company org chart.

- **Access:** `http://localhost:3100` (via SSH tunnel) or `https://pi-claw-agent.tailf8ce6d.ts.net/` (via Tailscale)

### Workspace 2 — API Agents
A second environment dedicated to OpenClaw and agents created programmatically via Paperclip's API — useful for automation and custom integrations.

- **Access:** `http://localhost:3101` (via SSH tunnel) or `https://pi-claw-agent.tailf8ce6d.ts.net:3101/` (via Tailscale)

Both start automatically when the Pi boots and restart themselves if they crash.

---

## How Access Works

The Pi only accepts connections through a private encrypted tunnel — it's not exposed to the public internet.

```
Your laptop / phone
       │
       │  Tailscale (encrypted VPN)
       │
  Raspberry Pi
  ├── Workspace 1 (port 3100)
  └── Workspace 2 (port 3101)
```

To open the dashboard from your MacBook:
```bash
ssh -L 3100:localhost:3100 -L 3101:localhost:3101 pi@100.115.163.10
```
Then visit `http://localhost:3100` in your browser.

> Once MagicDNS is enabled in Tailscale, you'll be able to go directly to `https://pi-claw-agent.tailf8ce6d.ts.net/` from any of your devices without the SSH step.

---

## AI Models Available

| Model Provider | Status | What it's for |
|---|---|---|
| **Claude** (local) | ✅ Ready | Anthropic's Claude — already installed, works offline |
| **Featherless AI** | 🔑 Key needed | 100s of open-source models — one API key unlocks them all |
| **OpenAI / Codex** | ⏳ Later | Needs a separate OpenAI API key (different from ChatGPT Pro) |

---

## Security

All API keys and secrets are stored in protected files on the Pi — never in the code, never in this repository. Access to the Pi is restricted to devices on your private Tailscale network.

The database (which stores agent tasks, history, and org charts) is backed up automatically every hour and kept for 30 days.

---

## What's Next

- [ ] Add Featherless API key to unlock open-source models
- [ ] Enable MagicDNS in Tailscale for one-click browser access
- [ ] Connect OpenClaw as an agent in Workspace 2
- [ ] Build the first AI company org chart in the Paperclip UI
- [ ] Get an OpenAI API key if GPT models are needed

---

## Technical Reference

<details>
<summary>Click to expand — for developers</summary>

### Stack
- **Runtime:** Node.js v24.14.0, pnpm 10.33.0
- **Database:** Embedded PostgreSQL (instance 1: port 54329, instance 2: port 54330)
- **Process manager:** systemd (`paperclip-default.service`, `paperclip-api-agents.service`)
- **Network:** Tailscale serve (HTTPS proxy over tailnet), loopback binding (`local_trusted` mode)
- **Secrets:** Local encrypted provider, `chmod 600` env files

### Instance config locations
```
~/.paperclip/instances/default/        ← Workspace 1
~/.paperclip/instances/api-agents/     ← Workspace 2
```

### Useful commands
```bash
# Check status
sudo systemctl status paperclip-default paperclip-api-agents

# Health endpoints
curl http://localhost:3100/api/health
curl http://localhost:3101/api/health

# Live logs
sudo journalctl -u paperclip-default -f

# Run diagnostics
paperclipai doctor --instance=default
paperclipai doctor --instance=api-agents
```

### Claude Code agent config (in Paperclip UI)
- Adapter: `claude_local`
- Working directory: `/home/pi`
- Binary: `/home/pi/.local/bin/claude`
- `dangerouslySkipPermissions`: `true`

</details>
