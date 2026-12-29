# Dota Analytics for Windows

Post-game analysis of your own ranked Dota 2 matches: best vs worst game on the same hero, net worth and
gold/XP pacing, early-game map movement, itemization, recurring mistakes, hero pool against the meta at your
rank, and patch notes with buffs and nerfs read for your heroes.

It only reads finished matches (OpenDota and replays). It never reads or touches the running game.

## Download

**[Latest release](https://github.com/kjegger16gulayao-dotcom/dota-analytics-windows/releases/latest)**

- `DotaAnalytics-Setup-<version>.exe`: installs for your Windows user only, no administrator rights needed.
  Running a newer setup updates the installed app in place and keeps your data.
- `DotaAnalytics-Portable-<version>.exe`: runs without installing.

The installers aren't code-signed yet, so Windows SmartScreen may show "Windows protected your PC". Choose
**More info → Run anyway** if you trust this download.

## Privacy

You sign in on Steam's own page; the app only receives your public Steam ID. Your match data stays on your PC.
Game-wide data (meta, builds, patch notes) comes from a public daily file:
[dota-analytics-data](https://github.com/kjegger16gulayao-dotcom/dota-analytics-data).

## Phone

The Android app signs in with Steam on its own, or pairs with this PC by QR code to add map movement and item timings:
[dota-analytics-android](https://github.com/kjegger16gulayao-dotcom/dota-analytics-android).

---
Match data from [OpenDota](https://www.opendota.com). Dota 2 is a trademark of Valve Corporation; this project
is not affiliated with or endorsed by Valve.
