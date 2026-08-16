# Time & Weather Announcements

A built-in, enhanced take on the classic `saytime.pl` / `weather.sh` scripts many ASL3/AllStar repeaters have run for years, so there's no separate program to install and keep in sync.

## Features

- Announces the current time (12- or 24-hour, with an optional "Good morning/afternoon/evening" smart greeting) and/or current weather conditions — time only, weather only, or both, independently configurable
- Runs on the same cron-style schedule as Scheduled Announcements (top of every hour by default, but any pattern works) and **takes priority over Scheduled Announcements** if both are due at the same moment
- Also triggerable **on demand over DTMF** ([see DTMF Setup below](#dtmf-setup)), independent of the schedule
- Weather can come from NOAA METAR, Open-Meteo, your own WeatherFlow Tempest station, or any Personal Weather Station uploading to Weather Underground (including a Tempest station also configured to feed WU) — Tempest, Open-Meteo, and METAR all include wind speed/direction/gust in addition to temperature, feels-like, humidity, and condition
- **Two modes**:
  - **Recordings** (default) builds the announcement from a pre-recorded sound pack — fast, fixed wording
  - **Custom Templates** lets you write your own message(s) with tags (`{smart_greeting}` `{time}` `{conditions}` `{temperature}` `{feels_like}` `{humidity}` `{wind_speed}` `{wind_gust}` `{callsign}`), rendered fresh with Piper TTS each time at an adjustable speech speed (0.5x–2.0x, per message); with more than one message configured, a different one is picked at random each occurrence (never the same one twice in a row). A tag left blank because the current provider/reading has no data for it (e.g. no gust, or a provider with no wind at all) is silently omitted rather than failing the whole message.
- **Top-of-the-hour phrasing** — in 12-hour format, choose whether an exact-hour time (e.g. 3:00) says "Three PM" (default) or "Three O'Clock PM"; no effect any other minute. 24-hour format always says "hundred hours" at the top of the hour (e.g. "Sixteen Hundred Hours").
- **Minute pronunciation** (Custom Templates mode) — choose "Oh" or "Zero" for single-digit minutes, e.g. "Four Oh Six" vs "Four Zero Six" (12-hour) or "Sixteen Oh Six" vs "Sixteen Zero Six" (24-hour)
- **Test with any time, not just right now** — the Test button (and `herald test-timeweather --at HH:MM`) can preview as if it were any time of day, so checking things like the o'clock phrasing above or the smart-greeting boundaries doesn't mean waiting for the real clock to get there

## DTMF Setup

To trigger Time & Weather on demand from the radio, map a function code to `herald play-timeweather` in your node's `rpt.conf`:

```
[functions]
71 = cmd,/usr/local/bin/herald play-timeweather
```

- `71` is just an example — pick any function code not already used elsewhere in your `[functions]` stanza.
- No leading `*` in the code. `*` is your node's `funcchar` (the default) — you dial it on the radio (e.g. `*71`) to tell app_rpt "a function code follows," but app_rpt strips it off before matching against the stanza, so it isn't part of the config line itself.
- The `cmd,` prefix is required — without it, app_rpt tries to interpret the line as one of its built-in function types instead of running a command, and it silently fails to do anything.
- No `sudo` needed in the command — `play-timeweather` is deliberately built to run without root, so it's safe to call directly from `rpt.conf`.
- Apply the change with `sudo asterisk -rx "module reload app_rpt.so"`.

## How It Works

Time & Weather Announcements use the same cron-based path as Scheduled Announcements, but are checked first, so they take priority if both are due at the same moment — the Scheduled entry simply retries on the next poll cycle rather than being skipped. The announcement audio (time and/or weather, per config) is regenerated fresh every time it plays, unlike a fixed recording. It can also be triggered on demand via the DTMF function set up above, independent of the cron schedule — logged to Playback History as a normal occurrence (not a test), without suppressing the next real scheduled occurrence.

In **Custom Templates mode**, the daemon computes when the schedule will next fire and starts rendering the chosen message with Piper `LookaheadSeconds` ahead of that moment (as a background process, so it never blocks unkey detection or anything else in the poll loop) — by the time the scheduled minute arrives, the file is already sitting there ready to play, same instant feel as Recordings mode. If the node is keyed when that moment arrives, it waits for unkey exactly like a Scheduled Announcement; if rendering somehow isn't finished in time, the daemon gives it a short grace period before skipping that occurrence rather than playing nothing or a broken file. DTMF and Test plays render synchronously on demand instead, since those already run outside the daemon's shared poll loop.

## SkywarnPlus

There is no dedicated Time & Weather weather provider for reading a classic SkywarnPlus install's already-fetched data — use a `TimeWeather.Weather.Provider` directly if you want weather announcements independent of your SkywarnPlus setup. See [Tail Messages → SkywarnPlus Integration](Tail-Messages#skywarnplus-integration) for how the WX tail-message alert itself works.

### Play WX Alert After Announcement

By default, a SkywarnPlus/-NG alert only plays reactively, through the Tail Message system, when someone actually keys up the repeater (see [Tail Messages](Tail-Messages)) — if the repeater sits quiet, an active alert can go unannounced. Turning on `TimeWeather.PlayWxAlertAfterAnnounce` closes that gap: once a scheduled Time & Weather announcement finishes, Herald checks for an active alert and, if there is one, plays it immediately afterward — independent of repeater activity.

```yaml
TimeWeather:
  PlayWxAlertAfterAnnounce: true
```

- Scoped to the real hourly (or however-often-configured) scheduled occurrence only — a DTMF-triggered or Test playback of Time & Weather never forces an alert to play.
- The Tail Message system automatically holds off for the duration of the forced alert playback, so it never plays a second time right afterward off the same unkey.
- Off by default — with it off, alert coverage relies entirely on the Tail Message system's normal unkey-triggered behavior (including `NetworkKeyupTrigger`, if enabled, which itself often ends up triggering after a Time & Weather or Scheduled announcement's own transmission).

See [Configuration Reference](Configuration-Reference) for every field.
