# Updating Herald

The installed version is shown in the web UI's Global Settings tab, with a **Check for Updates** button that compares it against the latest `main` release on GitHub. Herald also checks automatically once a day in the background; if a newer release is available, an "Update available" badge appears in the header — clicking it jumps to the Global Settings tab.

An **Update Herald** button runs the actual update without needing to SSH in:

- Always installs from `main`, never `develop` — the same tested release channel as a fresh install
- Downloads and runs the same `install.sh` a manual update would
- Restarts the service, and verifies it actually comes back up on the new version (a real post-restart health check — service active *and* version file matches — not just "the restart command didn't error") before reporting success
- Runs in the background so the page doesn't hang waiting on it; a live progress panel shows each stage (backing up → downloading → installing → restarting → done)
- The button is disabled server-side (not just in the browser) while an update is genuinely in flight, so a second click — or a second browser tab — can't start a duplicate update on top of it
- Backs up your current config before making any changes — see [Backup & Restore](Backup-and-Restore)

A brief service restart (a few seconds) happens as part of any update — expected, not an error.

## Manual / CLI Update

Same commands `install.sh` itself uses, if you'd rather update over SSH:

```bash
curl -fsSL -H "Cache-Control: no-cache" https://raw.githubusercontent.com/N6LKA/AllStar-Herald/main/install.sh | sudo bash
```

See [Getting Started](Getting-Started) for what the installer does — running it again over an existing install is how both the web UI's Update button and a manual update work under the hood.
