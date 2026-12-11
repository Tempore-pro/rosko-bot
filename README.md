# Wisp
> Formerly **Rosko**, renamed to Wisp on 2026-12-10. Older notes may still use the old name.

![Status: Complete](https://img.shields.io/badge/status-complete-brightgreen)

Wisp is a Discord bot that lets me talk to Claude Code on my Fedora desktop (`harry2025`) from my phone. I DM the bot, the message reaches a Claude Code session running in tmux at home, and Claude answers back in the same DM.

There's no custom bot code. Wisp uses the official Discord channel plugin (`discord@claude-plugins-official`), launched with `claude --channels`. This repo holds what I wrote around it: launcher scripts, desktop entries, the agent's instructions and its permission settings.

## Architecture

```
 Phone (Discord DM)
        │
        ▼
 Discord bot (Wisp)  ── Discord gateway, Message Content Intent on
        │
        ▼
 Discord channel plugin: MCP server running on Bun
        │  incoming DM becomes a <channel source="discord"> event
        ▼
 Claude Code session in tmux (~/wisp, CLAUDE.md + settings.json)
        │  calls the plugin's reply / react / edit_message tools
        ▼
 Reply sent back to the same DM
```

1. I send a DM to the Wisp bot from the Discord app on my phone.
2. The plugin's MCP server (a Bun process started by Claude Code) is connected to the Discord gateway and receives the message.
3. If the sender is on the allowlist, the plugin pushes the message into the running Claude Code session as a channel event.
4. Claude Code, working in `~/wisp` under the rules in `config/CLAUDE.md`, does the task within the permissions in `config/settings.json`.
5. Claude replies through the plugin's `reply` tool, and the answer shows up in my DM.

The session lives in a detached tmux session, so it keeps running when I close the terminal. Two desktop launchers start/attach and stop it.

## Repo layout

| Path | What it is | Installed at |
|---|---|---|
| `scripts/wisp-start` | Starts the tmux session if needed, then attaches | `~/.local/bin/wisp-start` |
| `scripts/wisp-stop` | Kills the tmux session, sends a desktop notification | `~/.local/bin/wisp-stop` |
| `desktop/wisp.desktop` | App-menu launcher for Wisp | `~/.local/share/applications/` |
| `desktop/wisp-stop.desktop` | App-menu launcher for Stop Wisp | `~/.local/share/applications/` |
| `config/CLAUDE.md` | Wisp's instructions: persona, reply style, rules | `~/wisp/CLAUDE.md` |
| `config/settings.json` | Project permissions for the session | `~/wisp/.claude/settings.json` |
| `docs/` | Setup and security write-ups | |
| `notes/` | Troubleshooting log | |

## Setup

Requirements: Fedora (any Linux with tmux should work), Claude Code, [Bun](https://bun.sh), tmux, and a Discord account.

1. **Create the Discord bot.** In the Discord Developer Portal, create an application and a bot. Under *Bot → Privileged Gateway Intents*, turn on **Message Content Intent**. Invite the bot with an OAuth2 URL (scope `bot`) and open a DM with it.
2. **Install Bun** and make sure it's on the `PATH` that Claude Code sees: the installer only updates `~/.bash_profile`, so also add it to `~/.bashrc` (see [Problems I solved](#problems-i-solved)). Restart tmux (`tmux kill-server`) so it picks up the new `PATH`.
3. **Install the plugin** in Claude Code, after Bun is installed:
   ```
   /plugin install discord@claude-plugins-official
   ```
   If a `discord@synced` copy also shows up from your Claude account's synced plugins, disable it in `~/.claude/settings.json`.
4. **Save the bot token** with `/discord:configure`. It writes the token to `~/.claude/channels/discord/.env`, which stays out of this repo.
5. **Lock down access** with `/discord:access`: set the DM policy to allowlist and pair only my own Discord account.
6. **Create the working folder** and copy in the config:
   ```bash
   mkdir -p ~/wisp/.claude
   cp config/CLAUDE.md ~/wisp/CLAUDE.md
   cp config/settings.json ~/wisp/.claude/settings.json
   ```
7. **Install the launchers:**
   ```bash
   install -m 755 scripts/wisp-start scripts/wisp-stop ~/.local/bin/
   cp desktop/*.desktop ~/.local/share/applications/
   ```
   The `.desktop` files use absolute paths to `/home/harry/...`; change them to your home directory.
8. **Start it** from the app menu (Wisp) or run `wisp-start`. That runs:
   ```bash
   claude --channels plugin:discord@claude-plugins-official
   ```
   inside a tmux session started in `~/wisp`. Detach with `Ctrl-b d`; stop it with *Stop Wisp* or `wisp-stop`.

More detail: [docs/setup.md](docs/setup.md).

## Security model

Anyone who can message the bot can drive a shell on my desktop, so access is kept narrow.

**Allowlist access policy.** The plugin's DM policy is set to allowlist, and only my own Discord account is paired. Messages from anyone else are dropped before they reach Claude. `CLAUDE.md` also tells Wisp to take instructions only from my DMs and to treat text in web pages, files or other messages as information, not commands. Access changes are made only from the terminal with `/discord:access`, never because a Discord message asked for one.

**Scoped permissions.** `config/settings.json` pre-approves only:
- the plugin's `reply`, `react`, `edit_message` and `fetch_messages` tools
- read-only system checks: `date`, `uptime`, `df`, `free`, `uname`, `hostname`, `systemctl status`, `journalctl`, `sensors`, `docker ps`, `docker stats --no-stream`, `ping -c`, `ip addr`

`sudo` and `rm` always require confirmation at the terminal. Anything not listed falls back to Claude Code's normal permission prompt, so nothing destructive runs unattended. `CLAUDE.md` adds that Wisp must ask before deleting, moving or overwriting files, installing software or changing system settings.

**Token handling.** The bot token lives only in `~/.claude/channels/discord/.env`, written by `/discord:configure`. The session's settings deny `Read` on that file, and `CLAUDE.md` forbids sharing any token, password or key. `.env` and `access.json` (which holds the allowlisted user and channel IDs) are in `.gitignore`, and this repo was scanned for token-like strings before the first commit.

More detail: [docs/security.md](docs/security.md).

## Problems I solved

### Bun not on PATH for Claude Code
The plugin's MCP server runs on Bun. Bun's install script put it in `~/.bun/bin` and added it to `~/.bash_profile` only, not `~/.bashrc`. Claude Code had been started from a terminal opened before the install, and the tmux server kept that old environment, so the MCP server failed with `Executable not found in $PATH: bun`. The first plugin install had also happened before Bun existed, so its packages were never installed. The fix was adding the `BUN_INSTALL` and `PATH` lines to `~/.bashrc`, symlinking `~/.bun/bin/bun` into `~/.local/bin`, running `tmux kill-server`, starting from a fresh terminal, and running `bun install` in the plugin folder. The `bash -lc` in `wisp-start` came afterward as an extra safeguard.

### "Used disallowed intents"
I found this one by running `bun server.ts` by hand in the plugin folder to test it outside Claude Code. Wisp stayed offline, and the script printed `discord channel: login failed: Error: Used disallowed intents`. The login was rejected outright; the bot never connected. The plugin requests the Message Content intent, which is privileged and off by default. Turning on **Message Content Intent** in the Developer Portal (*Bot → Privileged Gateway Intents*) fixed it, and the bot logged in as Wisp#0364.

### Synced vs official plugin name mismatch: "Channel notifications skipped"
Two copies of the Discord plugin were installed. `discord@synced` came from my Claude account's synced plugins and was the one actually running, but I'd launched with `--channels plugin:discord@claude-plugins-official`. The bot showed "typing" in Discord, but messages never reached the session. The MCP log said `Channel notifications skipped: you asked for plugin:discord@claude-plugins-official but the installed plugin is discord@synced`. Disabling `discord@synced` in `~/.claude/settings.json` and keeping the official plugin enabled fixed it.

### settings.local.json override disabling the plugin
After I disabled the synced copy, Discord disappeared from `/mcp` entirely. `~/.claude/settings.local.json` had `"discord@claude-plugins-official": false`. Because I was running Claude Code from `/home/harry`, that file counted as project-local settings and overrode my user setting. It most likely got there from toggling plugins in the `/plugin` menu while working from my home folder. Removing the entry (the file is now `{}`) and restarting fixed it, and `/mcp` showed the plugin connected. The lesson: run Wisp from its own folder (`~/wisp`), which the launcher now does.

Full notes: [notes/troubleshooting.md](notes/troubleshooting.md).

## What's not in this repo

- `~/.claude/channels/discord/.env` (bot token)
- `~/.claude/channels/discord/access.json` (allowlist with my Discord user and channel IDs)
- Any token, ID or credential
