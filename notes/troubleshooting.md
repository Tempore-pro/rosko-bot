# Troubleshooting log
> Written while the bot was named Rosko (renamed to Wisp on 2026-12-10). Kept as-is as a historical log.

Problems hit while setting up Rosko, in the order I hit them.

## Bun not on PATH for Claude Code
- **Symptom:** The plugin's MCP server failed with `Executable not found in $PATH: bun`; no Discord tools in the session.
- **Cause:** Bun's install script put it in `~/.bun/bin` and added it to `~/.bash_profile` only, not `~/.bashrc`. Claude Code had been started from a terminal opened before the install, and the tmux server kept that old environment. The first plugin install also happened before Bun existed, so the plugin's packages were never installed.
- **Fix:**
  1. Added the `BUN_INSTALL` and `PATH` lines to `~/.bashrc`.
  2. Symlinked `~/.bun/bin/bun` into `~/.local/bin`.
  3. Ran `tmux kill-server` and started from a fresh terminal.
  4. Ran `bun install` in the plugin folder.
- **Afterward:** Added `bash -lc` to `rosko-start` as an extra safeguard. It wasn't the original fix.
- **Check:** `bash -lc 'which bun'` prints a path.

## "Used disallowed intents"
- **How I found it:** Ran `bun server.ts` by hand in the plugin folder to test it outside Claude Code.
- **Symptom:** Rosko stayed offline. Running `bun server.ts` by hand printed `discord channel: login failed: Error: Used disallowed intents`. The login was rejected outright; the bot never connected.
- **Cause:** The plugin requests the privileged Message Content intent, which is off by default.
- **Fix:** Developer Portal → Bot → Privileged Gateway Intents → turn on **Message Content Intent**. The bot then logged in as Rosko#0364.

## "Channel notifications skipped"
- **Symptom:** Bot showed "typing" in Discord, but messages never reached the session. MCP log:
  `Channel notifications skipped: you asked for plugin:discord@claude-plugins-official but the installed plugin is discord@synced`
- **Cause:** Two copies of the Discord plugin were installed. `discord@synced` came from my Claude account's synced plugins and was the one actually running, but I launched with `--channels plugin:discord@claude-plugins-official`.
- **Fix:** Disabled `discord@synced` in `~/.claude/settings.json` and kept the official plugin enabled.

## settings.local.json disabling the plugin
- **Symptom:** After disabling the synced copy, Discord disappeared from `/mcp` entirely.
- **Cause:** `~/.claude/settings.local.json` had `"discord@claude-plugins-official": false`. Because I was running Claude Code from `/home/harry`, that file counted as project-local settings and overrode the user setting. Not sure exactly how it got created; most likely from toggling plugins in the `/plugin` menu while working from my home folder.
- **Fix:** Removed the entry (the file is now `{}`), restarted Claude Code, and `/mcp` showed the plugin connected.
- **Lesson:** Run Rosko from its own folder (`~/rosko`), which the launcher now does.

## Small things
- The tmux session is named `rosco` (with a c) in both scripts. It works because both agree; rename both if you change it.
