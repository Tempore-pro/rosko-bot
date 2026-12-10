# Troubleshooting log

Problems hit while setting up Rosko, in the order I hit them.

## Bun not on PATH for Claude Code
- **Symptom:** Discord plugin's MCP server failed to start; no Discord tools in the session.
- **Cause:** Bun's installer adds `~/.bun/bin` to `PATH` in interactive shell config only. Claude Code started from a launcher or a bare tmux command didn't inherit it.
- **Fix:** Make Bun visible to login shells and launch Claude with `bash -lc "claude --channels ..."` in `rosko-start`.
- **Check:** `bash -lc 'which bun'` prints a path.

## "Used disallowed intents"
- **Symptom:** Bot connected, then disconnected with `Used disallowed intents`.
- **Cause:** The plugin requests the privileged Message Content intent, which is off by default.
- **Fix:** Developer Portal → Bot → Privileged Gateway Intents → turn on **Message Content Intent**.

## "Channel notifications skipped"
- **Symptom:** Bot online, DMs sent, nothing arrives in the session; log shows `Channel notifications skipped`.
- **Cause:** A synced copy of the plugin was installed under a different name than the one passed to `--channels` (`plugin:discord@claude-plugins-official`). Notifications are only delivered for the exact plugin name given.
- **Fix:** Remove the synced copy, install `discord@claude-plugins-official`, and use that full name in `--channels`.
- **Check:** `/plugin` lists `discord@claude-plugins-official` and no other Discord plugin.

## settings.local.json disabling the plugin
- **Symptom:** Everything else correct, but the plugin's tools don't load in `~/rosko`.
- **Cause:** An old `~/rosko/.claude/settings.local.json` from testing disabled the plugin. Local settings override the project's `settings.json`.
- **Fix:** Delete the override (or remove the plugin entry from it).
- **Check:** `ls ~/rosko/.claude/` shows only `settings.json`.

## Small things
- The tmux session is named `rosco` (with a c) in both scripts. It works because both agree; rename both if you change it.
