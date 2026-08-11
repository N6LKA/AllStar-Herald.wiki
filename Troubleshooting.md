# Troubleshooting

## Check status and logs first

```bash
herald status                 # daemon status and config summary
sudo systemctl status herald  # service status
journalctl -u herald -f       # follow live log output
```

## Missing-file health check

A rotation or scheduled entry whose WAV file no longer exists on disk is flagged rather than failing silently — check `herald status`'s missing-file count, `herald list`, or the "MISSING FILE" badge in the web UI.

## AMI / unkey detection

Herald reads AMI credentials automatically from `/etc/allmon3/allmon3.ini` (Allmon3) or `/etc/asterisk/manager.conf` (Supermon / other frontends) on startup and on every config reload — no credentials belong in `herald.conf` itself. If neither file yields usable credentials, Herald falls back to polling the `rpt stats` kerchunk counter instead, which only catches local RF unkeys (not network keyups) and fires after the courtesy tone rather than at the actual unkey. If tail messages feel "late" or network-triggered announcements aren't firing, that fallback is the most likely cause — double-check the AMI credentials file Herald should be reading from.

## Clipped audio at the start of an announcement

If the first word or two of announcements are getting cut off, the transmitter (and downstream radios) likely doesn't have enough time to key up and settle before Herald starts feeding audio. Set `KeyupLeadInMs` (Global Settings tab, or `herald update-settings --keyup-leadin-ms <n>`) to a short pause in milliseconds — `500` (the default) is half a second, `1000` is a full second. It applies to every announcement type (Tail Messages, Scheduled, Time & Weather, Node ID). Set to `0` to disable it entirely.

## Web UI

- The Allmon3/Supermon page not showing up, or a blank/unstyled page, usually means Apache/PHP isn't installed or enabled the way `install.sh` expects — see [Getting Started](Getting-Started) for what a normal install does.
- All web UI actions run through the `herald` CLI via a narrow `sudo` rule for `www-data` (`/etc/sudoers.d/herald-web`) — if actions silently fail, confirm that file exists and hasn't been altered.

## Filing a bug or feature request

Please [open an issue](https://github.com/N6LKA/AllStar-Herald/issues/new/choose) and pick the Bug Report or Feature Request template — they'll prompt for the details (version, logs, steps to reproduce) that make it much faster to track down. One issue per report is easiest to work through.
