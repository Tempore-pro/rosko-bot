# Rosko

![Status: Complete](https://img.shields.io/badge/status-complete-brightgreen)

Rosko is a Discord bot that lets me talk to Claude Code on my Fedora desktop (`harry2025`) from my phone. I DM the bot, the message reaches a Claude Code session running in tmux at home, and Claude answers back in the same DM.

There's no custom bot code. Rosko uses the official Discord channel plugin (`discord@claude-plugins-official`), launched with `claude --channels`. This repo holds what I wrote around it: launcher scripts, desktop entries, the agent's instructions and its permission settings.

## Architecture

```
 Phone (Discord DM)
        │
        ▼
 Discord bot (Rosko)  ── Discord gateway, Message Content Intent on
        │
        ▼
 Discord channel plugin: MCP server running on Bun
        │  incoming DM becomes a <channel source="discord"> event
        ▼
 Claude Code session in tmux (~/rosko, CLAUDE.md + settings.json)
        │  calls the plugin's reply / react / edit_message tools
        ▼
 Reply sent back to the same DM
```

1. I send a DM to the Rosko bot from the Discord app on my phone.
2. The plugin's MCP server (a Bun process started by Claude Code) is connected to the Discord gateway and receives the message.
3. If the sender is on the allowlist, the plugin pushes the message into the running Claude Code session as a channel event.
4. Claude Code, working in `~/rosko` under the rules in `config/CLAUDE.md`, does the task within the permissions in `config/settings.json`.
5. Claude replies through the plugin's `reply` tool, and the answer shows up in my DM.

The session lives in a detached tmux session, so it keeps running when I close the terminal. Two desktop launchers start/attach and stop it.

## Repo layout

| Path | What it is | Installed at |
|---|---|---|
| `scripts/rosko-start` | Starts the tmux session if needed, then attaches | `~/.local/bin/rosko-start` |
| `scripts/rosko-stop` | Kills the tmux session, sends a desktop notification | `~/.local/bin/rosko-stop` |
| `desktop/rosko.desktop` | App-menu launcher for Rosko | `~/.local/share/applications/` |
| `desktop/rosko-stop.desktop` | App-menu launcher for Stop Rosko | `~/.local/share/applications/` |
| `config/CLAUDE.md` | Rosko's instructions: persona, reply style, rules | `~/rosko/CLAUDE.md` |
| `config/settings.json` | Project permissions for the session | `~/rosko/.claude/settings.json` |
| `docs/` | Setup and security write-ups | |
| `notes/` | Troubleshooting log | |

## Setup

Requirements: Fedora (any Linux with tmux should work), Claude Code, [Bun](https://bun.sh), tmux, and a Discord account.

1. **Create the Discord bot.** In the Discord Developer Portal, create an application and a bot. Under *Bot → Privileged Gateway Intents*, turn on **Message Content Intent**. Invite the bot with an OAuth2 URL (scope `bot`) and open a DM with it.
2. **Install Bun** and make sure it's on the `PATH` that Claude Code sees (see [Problems I solved](#problems-i-solved)).
3. **Install the plugin** in Claude Code:
   ```
   /plugin install discord@claude-plugins-official
   ```
4. **Save the bot token** with `/discord:configure`. It writes the token to `~/.claude/channels/discord/.env`, which stays out of this repo.
5. **Lock down access** with `/discord:access`: set the DM policy to allowlist and pair only my own Discord account.
6. **Create the working folder** and copy in the config:
   ```bash
   mkdir -p ~/rosko/.claude
   cp config/CLAUDE.md ~/rosko/CLAUDE.md
   cp config/settings.json ~/rosko/.claude/settings.json
   ```
7. **Install the launchers:**
   ```bash
   install -m 755 scripts/rosko-start scripts/rosko-stop ~/.local/bin/
   cp desktop/*.desktop ~/.local/share/applications/
   ```
   The `.desktop` files use absolute paths to `/home/harry/...`; change them to your home directory.
8. **Start it** from the app menu (Rosko) or run `rosko-start`. That runs:
   ```bash
   claude --channels plugin:discord@claude-plugins-official
   ```
   inside a tmux session started in `~/rosko`. Detach with `Ctrl-b d`; stop it with *Stop Rosko* or `rosko-stop`.

More detail: [docs/setup.md](docs/setup.md).

## Security model

Anyone who can message the bot can drive a shell on my desktop, so access is kept narrow.

**Allowlist access policy.** The plugin's DM policy is set to allowlist, and only my own Discord account is paired. Messages from anyone else are dropped before they reach Claude. `CLAUDE.md` also tells Rosko to take instructions only from my DMs and to treat text in web pages, files or other messages as information, not commands. Access changes are made only from the terminal with `/discord:access`, never because a Discord message asked for one.

**Scoped permissions.** `config/settings.json` pre-approves only:
- the plugin's `reply`, `react`, `edit_message` and `fetch_messages` tools
- read-only system checks: `date`, `uptime`, `df`, `free`, `uname`, `hostname`, `systemctl status`, `journalctl`, `sensors`, `docker ps`, `docker stats --no-stream`, `ping -c`, `ip addr`

`sudo` and `rm` always require confirmation at the terminal. Anything not listed falls back to Claude Code's normal permission prompt, so nothing destructive runs unattended. `CLAUDE.md` adds that Rosko must ask before deleting, moving or overwriting files, installing software or changing system settings.

**Token handling.** The bot token lives only in `~/.claude/channels/discord/.env`, written by `/discord:configure`. The session's settings deny `Read` on that file, and `CLAUDE.md` forbids sharing any token, password or key. `.env` and `access.json` (which holds the allowlisted user and channel IDs) are in `.gitignore`, and this repo was scanned for token-like strings before the first commit.

More detail: [docs/security.md](docs/security.md).

## Problems I solved

### Bun not on PATH for Claude Code
The plugin's MCP server runs on Bun. I installed Bun with its install script, which puts it in `~/.bun/bin` and adds it to `PATH` only in interactive shell config. Claude Code launched from the desktop launcher or a plain tmux command didn't get that `PATH`, so the MCP server failed to start. The fix was making Bun visible to a login shell, and starting Claude through `bash -lc` in `rosko-start` so the session inherits the full login environment.

### "Used disallowed intents"
The bot connected and immediately dropped with `Used disallowed intents`. The plugin requests the Message Content intent, which is privileged and off by default. Turning on **Message Content Intent** in the Developer Portal (*Bot → Privileged Gateway Intents*) fixed it.

### Synced vs official plugin name mismatch: "Channel notifications skipped"
The bot came online, but DMs never reached the session and Claude Code logged `Channel notifications skipped`. I had a synced copy of the plugin installed under a different marketplace name, while `--channels` was pointed at `plugin:discord@claude-plugins-official`. The channel only delivers notifications from the plugin whose name matches exactly. Removing the synced copy, installing from `claude-plugins-official`, and using that full name in `--channels` fixed it.

### settings.local.json override disabling the plugin
After everything else was fixed, the plugin's tools still didn't load in `~/rosko`. A `.claude/settings.local.json` left over from earlier testing had the plugin disabled, and local settings take precedence over the project's `settings.json`. Deleting that override fixed it. `settings.local.json` is now in `.gitignore`.

Full notes: [notes/troubleshooting.md](notes/troubleshooting.md).

## What's not in this repo

- `~/.claude/channels/discord/.env` (bot token)
- `~/.claude/channels/discord/access.json` (allowlist with my Discord user and channel IDs)
- Any token, ID or credential
