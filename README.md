# Paperclip on Raspberry Pi — Installation Report

**Date:** 2026-04-09  
**Machine:** `pi-claw-agent` — Raspberry Pi, Linux ARM64 (aarch64), kernel 6.12.47+rpt-rpi-v8  
**Paperclip version:** 2026.403.0  
**Installed by:** Claude Code (claude-sonnet-4-6)

---

## What is Paperclip?

[Paperclip](https://github.com/paperclipai/paperclip) is an open-source AI agent orchestration platform. It organizes autonomous agents into a structured "company" with org charts, missions, heartbeat scheduling, and cost controls. Supports Claude Code, OpenClaw, Codex, Cursor, Gemini CLI, and HTTP-based agents.

> "If Claude Code is an _employee_, Paperclip is the _company_."

---

## System Prerequisites

| Item | Version / Status |
|---|---|
| OS | Linux ARM64, Raspberry Pi |
| Node.js | v24.14.0 |
| pnpm | 10.33.0 (installed via `get.pnpm.io/install.sh`) |
| Claude Code | v2.1.97 at `/home/pi/.local/bin/claude` |
| OpenClaw | Running as `openclaw-gateway` systemd service |
| Docker | Not installed |
| RAM | 7.6 GB total |
| Disk | 46 GB free |

---

## Installation Steps

### 1. Install pnpm
```bash
curl -fsSL https://get.pnpm.io/install.sh | sh -
source ~/.bashrc
```
Installed to `~/.local/share/pnpm/`. Added to `PATH` via `~/.bashrc`.

### 2. Install paperclipai globally
```bash
export PNPM_HOME="/home/pi/.local/share/pnpm"
export PATH="$PNPM_HOME:$PATH"
pnpm add -g paperclipai
pnpm approve-builds -g --all  # builds @embedded-postgres/linux-arm64 and sharp
```
Binary at: `/home/pi/.local/share/pnpm/paperclipai`

### 3. Onboard both instances
```bash
# Instance 1
paperclipai onboard --yes

# Instance 2
PAPERCLIP_INSTANCE_ID=api-agents paperclipai onboard --yes
```
Each run generates:
- `PAPERCLIP_AGENT_JWT_SECRET` in `~/.paperclip/instances/<id>/.env`
- Master encryption key at `~/.paperclip/instances/<id>/secrets/master.key`
- Embedded PostgreSQL data dir

### 4. Configure instances
Key changes from defaults:
- Instance 2 PostgreSQL port changed from `54329` → `54330` (avoid conflict)
- Instance 2 server port set to `3101`
- Both instances: `host` kept as `127.0.0.1` (required by `local_trusted` mode)
- `PAPERCLIP_PUBLIC_URL` set via `.env.local`

### 5. Systemd services
See [`systemd/`](systemd/) for service files.

```bash
sudo cp systemd/paperclip-default.service systemd/paperclip-api-agents.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now paperclip-default
sudo systemctl enable --now paperclip-api-agents
```

Both services start on boot, after `tailscaled.service`.

### 6. Tailscale access
```bash
# Expose both instances via Tailscale HTTPS (MagicDNS required)
sudo tailscale serve --bg http://localhost:3100
sudo tailscale serve --bg --https=3101 http://localhost:3101
```

Fallback (no MagicDNS): SSH port forward from client machine:
```bash
ssh -L 3100:localhost:3100 -L 3101:localhost:3101 pi@100.115.163.10
# then open http://localhost:3100 in browser
```

---

## Instance Overview

| | Instance 1: `default` | Instance 2: `api-agents` |
|---|---|---|
| **Purpose** | Primary — Claude Code + Featherless agents | OpenClaw integration + API-driven agents |
| **UI (Tailscale)** | `https://pi-claw-agent.tailf8ce6d.ts.net/` | `https://pi-claw-agent.tailf8ce6d.ts.net:3101/` |
| **UI (SSH tunnel)** | `http://localhost:3100` | `http://localhost:3101` |
| **PostgreSQL port** | 54329 | 54330 |
| **Config** | `~/.paperclip/instances/default/config.json` | `~/.paperclip/instances/api-agents/config.json` |
| **Env file** | `~/.paperclip/instances/default/.env.local` | `~/.paperclip/instances/api-agents/.env.local` |
| **Systemd unit** | `paperclip-default.service` | `paperclip-api-agents.service` |
| **Heartbeat** | 30s | 30s |
| **DB backup** | Every 60 min, 30-day retention | Every 60 min, 30-day retention |

---

## Model Providers

| Provider | Status | Notes |
|---|---|---|
| **Featherless AI** | Configured (key pending) | OpenAI-compatible endpoint — set `FEATHERLESS_API_KEY` in `.env.local` |
| **Claude Code (local)** | Available | `claude_local` adapter, binary at `/home/pi/.local/bin/claude` |
| **OpenAI / Codex** | Not configured | Requires separate OpenAI API key from platform.openai.com |
| **OpenClaw** | Pending | `openclaw-gateway` service running — adapter config pending port discovery |

---

## Agent Setup (post-install)

### Claude Code agent (in Paperclip UI)
- Adapter: `claude_local`
- Working directory: `/home/pi`
- Claude binary: `/home/pi/.local/bin/claude`
- `dangerouslySkipPermissions`: `true` (required for headless SSH operation)

### OpenClaw agent
```bash
systemctl status openclaw-gateway  # find port
```
Then add as HTTP adapter pointing to `http://localhost:<port>`.

### Featherless models
Add as custom OpenAI-compatible provider in Paperclip UI:
- Base URL: `https://api.featherless.ai/v1`
- API Key: from `.env.local`

---

## Security Notes

- `.env` and `.env.local` files are `chmod 600` (owner read/write only)
- Deployment mode: `local_trusted` — no auth required, loopback-only binding
- Network boundary: Tailscale (all external access goes through Tailscale VPN)
- `PAPERCLIP_SECRETS_STRICT_MODE` is off (can be enabled later for stricter secret handling)
- Master encryption key at `~/.paperclip/instances/*/secrets/master.key` — **do not lose this**

---

## Useful Commands

```bash
# Service management
sudo systemctl status paperclip-default paperclip-api-agents
sudo systemctl restart paperclip-default
sudo journalctl -u paperclip-default -f

# Health checks
curl http://localhost:3100/api/health
curl http://localhost:3101/api/health

# Tailscale serve status
tailscale serve status

# paperclipai CLI
export PATH="/home/pi/.local/share/pnpm:$PATH"
paperclipai doctor --instance=default
paperclipai doctor --instance=api-agents
```

---

## Known Issues / TODOs

- [ ] Set real `FEATHERLESS_API_KEY` in both `.env.local` files
- [ ] Enable MagicDNS in Tailscale admin for clean HTTPS URLs
- [ ] Discover OpenClaw gateway port and connect as agent
- [ ] Get OpenAI API key if Codex/GPT models needed (separate from ChatGPT Pro)
- [ ] Create first company and agent org chart in Paperclip UI
