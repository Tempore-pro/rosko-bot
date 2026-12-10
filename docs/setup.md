# Setup

Step-by-step install of Rosko on a fresh Fedora machine. The README has the short version.

## 1. Discord bot
1. Discord Developer Portal → **New Application** → name it (Rosko).
2. **Bot** tab → reset and copy the token (keep it out of any repo).
3. **Bot → Privileged Gateway Intents** → turn on **Message Content Intent**.
4. **OAuth2 → URL Generator** → scope `bot` → open the URL and add the bot to a server you share, so you can DM it.

## 2. Dependencies
```bash
sudo dnf install tmux
curl -fsSL https://bun.sh/install | bash
```
The installer only adds Bun to `~/.bash_profile`. Add it to `~/.bashrc` too, link it into `~/.local/bin`, and restart tmux so no old environment lingers:
```bash
echo 'export BUN_INSTALL="$HOME/.bun"' >> ~/.bashrc
echo 'export PATH="$BUN_INSTALL/bin:$PATH"' >> ~/.bashrc
ln -s ~/.bun/bin/bun ~/.local/bin/bun
tmux kill-server
bash -lc 'which bun'   # should print a path
```

## 3. Plugin
In Claude Code:
```
/plugin install discord@claude-plugins-official
/discord:configure      # paste the bot token; saved to ~/.claude/channels/discord/.env
/discord:access         # set DM policy to allowlist, pair your own account
```
Install Bun first. If the plugin was installed before Bun existed, run `bun install` in the plugin's folder.

If `/plugin` also lists `discord@synced` (synced from your Claude account), disable it in `~/.claude/settings.json`, or `--channels` will skip notifications.

## 4. Working folder and config
```bash
mkdir -p ~/rosko/.claude
cp config/CLAUDE.md ~/rosko/CLAUDE.md
cp config/settings.json ~/rosko/.claude/settings.json
```
Check that no `settings.local.json` disables the plugin, either `~/rosko/.claude/settings.local.json` or, if you ever ran Claude from your home folder, `~/.claude/settings.local.json`.

## 5. Launchers
```bash
install -m 755 scripts/rosko-start scripts/rosko-stop ~/.local/bin/
cp desktop/*.desktop ~/.local/share/applications/
update-desktop-database ~/.local/share/applications 2>/dev/null || true
```
Edit the `Exec=` paths in the `.desktop` files if your home directory isn't `/home/harry`.

## 6. Run
- **Start / open:** app menu → *Rosko*, or `rosko-start`. Creates a detached tmux session (named `rosco`) in `~/rosko` running `claude --channels plugin:discord@claude-plugins-official`, then attaches.
- **Detach:** `Ctrl-b d`. Rosko keeps running.
- **Stop:** app menu → *Stop Rosko*, or `rosko-stop`.

Send the bot a DM from your phone to test.
