# Configuration Reference

Config file: `/etc/asterisk/scripts/herald/herald.conf`

| Setting | Default | Description |
|---|---|---|
| `Node` | _(required)_ | Your AllStarLink node number |
| `Debug` | `false` | Enable verbose debug logging |
| `KeyupLeadInMs` | `500` | Global silent pause (milliseconds) played before every announcement — Tail Messages, Scheduled, Time & Weather, Node ID, everything — so the transmitter and downstream radios have time to key up and settle before the real audio starts. Set to `0` to disable |
| `TailMessage.Enable` | `true` | Enable/disable tail message function |
| `TailMessage.MinInterval` | `300` | Minimum seconds between tail messages |
| `TailMessage.NetworkKeyupTrigger` | `false` | When enabled, tail messages also fire after a connected AllStar node unkeys (not just local RF); requires AMI |
| `TailMessage.Rotation` | _(empty)_ | List of rotation entries (WAV file paths, or dicts with `File` plus optional `Days`/`TimeStart`/`TimeEnd`/`Node`) |
| `TailMessage.Rotation[].Days` | _(always eligible)_ | Optional: `daily` (default) or a list, e.g. `[tuesday]` — restricts this entry to those days |
| `TailMessage.Rotation[].TimeStart` / `TimeEnd` | _(none)_ | Optional: `HH:MM` window this entry is eligible in; omit either side for open-ended |
| `TailMessage.Rotation[].Node` | _(daemon's `Node`)_ | Optional: target a specific node number for this entry (multinodes= setups) |
| `TailMessage.Rotation[].Enabled` | `true` | Set to `false` to disable an entry without removing it; re-enable with `herald toggle-rotation <name>` or the web UI |
| `TailMessage.Rotation[].Speed` | `1.0` | TTS speech-speed multiplier, `0.5`-`2.0` (ignored on file-uploaded entries; takes effect the next time the entry's audio is (re)generated) |
| `TailMessage.Rotation[].Weight` | `1` | How many times more often than a `Weight: 1` entry this one plays, `1`-`10`. Weighted entries are interleaved across the rotation cycle (never played back-to-back just because of a high weight) |
| `TailMessage.SkywarnPlus.Enable` | `true` | Enable SkywarnPlus WX tail integration |
| `TailMessage.SkywarnPlus.WxTailFile` | `/var/lib/skywarnplus-ng/data/wx-tail.wav` | Path to the WX tail WAV — matches SkywarnPlus-NG's own default; set to `/tmp/SkywarnPlus/wx-tail.wav` for the classic fork |
| `TailMessage.SkywarnPlus.SilenceThreshold` | `5000` | File size (bytes) to distinguish active alerts from silence |
| `TailMessage.SkywarnPlus.NGEnable` | `false` | See [Tail Messages → SkywarnPlus-NG integration](Tail-Messages#skywarnplus-ng-integration) — needed alongside `WxTailFile` above when running NG, not needed for the classic fork |
| `TailMessage.SkywarnPlus.NGApiBase` | `http://127.0.0.1:8100` | NG's local dashboard API |
| `TailMessage.SkywarnPlus.NGPollIntervalSec` | `30` | How often Herald polls NG's API for change detection |
| `Scheduled[].Name` | _(required)_ | Unique name for the scheduled announcement |
| `Scheduled[].Cron` | _(required)_ | 5-field cron expression: `MIN HOUR DOM MON DOW` |
| `Scheduled[].File` | _(required)_ | Path to WAV file to play |
| `Scheduled[].PlayMode` | `local` | `local` (this node only) or `global` (all connected/linked nodes) |
| `Scheduled[].Node` | _(daemon's `Node`)_ | Optional: target a specific node number for this entry (multinodes= setups) |
| `Scheduled[].Enabled` | `true` | Set to `false` to disable an entry without removing it; re-enable with `herald toggle-schedule <name>` or the web UI |
| `Scheduled[].Speed` | `1.0` | TTS speech-speed multiplier, `0.5`-`2.0` (ignored on file-uploaded entries) |
| `TimeWeather.PlayWxAlertAfterAnnounce` | `false` | If a SkywarnPlus/-NG alert is active, force-play it immediately after every scheduled Time & Weather announcement finishes, independent of repeater activity. The Tail Message system holds off during and right after so the alert doesn't play twice. See [Time & Weather Announcements](Time-and-Weather-Announcements) for the rest of that section's settings |

**AMI credentials** are never stored in `herald.conf`. The daemon reads them automatically at startup and on every config reload from `/etc/allmon3/allmon3.ini` (Allmon3 users) or `/etc/asterisk/manager.conf` (Supermon and other frontends). If neither file yields usable credentials, herald falls back to the legacy CLI kerchunk counter (local RF unkeys only).

## Example Config

```yaml
Node: "YOUR_NODE_NUMBER"
Debug: false
KeyupLeadInMs: 500

TailMessage:
  Enable: true
  MinInterval: 300
  NetworkKeyupTrigger: false
  Rotation:
    - /etc/asterisk/scripts/herald/announcements/tail-messages/tail1.wav
  SkywarnPlus:
    Enable: true
    WxTailFile: /var/lib/skywarnplus-ng/data/wx-tail.wav
    SilenceThreshold: 5000

Scheduled:
  - Name: "ARRL Audio News"
    Cron: "30 7 * * 6"           # Saturdays at 7:30 AM
    File: /etc/asterisk/scripts/herald/announcements/scheduled/arrl-news.wav
    Enabled: true

  - Name: "Second Saturday Breakfast Net"
    Cron: "0 8 8-14 * 6"         # 2nd Saturday (DOM 8-14, DOW 6) at 8:00 AM
    File: /etc/asterisk/scripts/herald/announcements/scheduled/breakfast-net.wav
    Enabled: true
```

Tail Messages and Scheduled Announcements each store their audio in their own subdirectory under `announcements/` (`tail-messages/` and `scheduled/`) — this keeps the two from ever colliding on a filename just because an entry in each happens to share a name. Entries created before this existed still work fine from wherever they already are; editing an entry (even without changing anything) moves it into the correct subdirectory automatically.

## Files

| Path | Description |
|---|---|
| `/etc/asterisk/scripts/herald/herald.py` | Main daemon (also exposes CLI subcommands used by `herald`) |
| `/etc/asterisk/scripts/herald/version.txt` | Version file |
| `/usr/local/bin/herald` | Management command |
| `/etc/asterisk/scripts/herald/herald.conf` | Configuration file |
| `/etc/asterisk/scripts/herald/herald.state` | Runtime state (rotation index, last played time, playback history) |
| `/etc/asterisk/scripts/herald/auth.json` | Standalone web UI login (username + bcrypt password hash) - see [Standalone Web UI](Standalone-Web-UI) |
| `/etc/asterisk/scripts/herald/herald-disabled` | Disable flag (presence disables tail messages) |
| `/etc/asterisk/scripts/herald/announcements/tail-messages/` | Tail Message announcement WAV files |
| `/etc/asterisk/scripts/herald/announcements/scheduled/` | Scheduled Announcement WAV files |
| `/etc/systemd/system/herald.service` | systemd service unit |
| `/var/www/html/herald/` | Shared UI fragment/JS and JSON API (PHP) |
| `/var/www/html/herald/img/` | Logo assets (icon + banner), used by the Allmon3/Supermon page headers |
| `/usr/share/allmon3/herald.html` | Allmon3 entry point (installed alongside Allmon3's own `index.html`) |
| `/var/www/html/supermon/herald.php` | Supermon entry point (installed alongside Supermon's own `index.php`) |
| `install.sh` / `uninstall.sh` (repo root) | Installer / uninstaller — not installed on the node itself |
| `/etc/sudoers.d/herald-web` | Narrow passwordless sudo rule for `www-data` to run `herald` |
| `/opt/piper/` | Piper TTS binary |
| `/var/lib/piper-tts/` | Piper voice models (shared with SkywarnPlus-NG / asl3-tts) |
