<div align="center">

# Nexus

**Every game you own. One monochrome launcher. ~7 MB while you play.**

A single portable `Nexus.exe` that finds your games across every launcher in under 0.2 s,
gives each one a real cover, and then gets out of the way: while you're gaming the whole UI shuts
down, and only a ~7 MB tray icon remains.

[**Download Nexus.exe**](https://github.com/Piercyn/nexus/releases/latest/download/Nexus.exe) · Windows 10 / 11 · Free · No installer

</div>

---

## Why Nexus

| | Nexus | Typical Electron launcher |
| --- | --- | --- |
| RAM while gaming | **7.9 MB private RAM** (UI fully closed) | 150–400 MB |
| Browser processes while gaming | **0 WebView2 processes** | 4–8 Chromium |
| Library scan (Steam, Epic, Riot, GOG, Ubisoft, EA, Battle.net, Rockstar, Xbox, shortcuts) | **< 0.2 s** | seconds |
| Install | **None**: one portable exe, auto-updating | installer + updater service |

> Measured on Windows 11 with private working set (what Task Manager calls "Memory"). The UI is a
> WebView2 window that is **destroyed**, not hidden, the moment a game starts, and rebuilt
> instantly when you return.

## Features

- **Every launcher, one grid.** Steam (with playtime), Epic, Riot, GOG, Ubisoft Connect, EA app, Battle.net, Rockstar, Xbox / Game Pass, and desktop and Start-menu shortcuts. Duplicates merge automatically.
- **Automatic live covers.** New games appear with real art, live, without a restart. The order is:
  1. Steam's local cache;
  2. the Steam CDN;
  3. SteamGridDB, with your own optional key;
  4. strict Steam Store matching;
  5. a crisp 256 px icon on a dark collectible card.
- **Command palette** (`Ctrl K`). Launch any game, run any action, or type a song name and press Enter to play it.
- **Built-in music player.**
  - Full tracks (never 30-second previews), streamed instantly with nothing saved to disk.
  - Synced full-screen lyrics with click-to-seek.
  - Queue with drag-to-reorder, Fisher-Yates shuffle, repeat, Liked Songs and history.
  - Media keys; music can keep playing while you game through Windows' native player.
- **Discord Rich Presence** (optional). Shows "Playing Elden Ring via Nexus" or the song you're listening to. When it's off, Nexus never opens Discord's pipe.
- **Collections.** Favorites, Recently Played, Installed, and your own tags (Multiplayer, Chill…).
- **Details drawer.** Custom display name, launch arguments, cover from a file or URL, open the install folder.
- **Controller support.** Navigate, launch, favorite and roulette with a gamepad.
- **Surprise Me.** Press `R` and Nexus picks a game for you with a little roulette.
- **Playtime stats.** Total tracked time, most played game, live engine RAM.
- **Backup & restore.** Favorites, names, launch arguments, collections, hidden games and Liked Songs, all in one JSON file.
- **Auto-updates.** Signed and verified. One click: Install & Restart.
- **Monochrome design** with three accents (Monochrome, Ice Blue, Warm Platinum), a 60 fps boot sequence and subtle glass UI sounds.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `Ctrl K` | Command palette: games, actions, or type a song |
| `↑ ↓ ← →` / `Enter` | Navigate / launch |
| `F` | Favorite the selected game |
| `R` | Surprise Me (random game) |
| `/` or `Ctrl F` | Search |
| `F5` | Rescan libraries |
| `Esc` | Close the current overlay |

**Music tab** (and while lyrics or the queue are open):

| Key | Action |
| --- | --- |
| `Space` | Play / pause |
| `←` / `→` | Seek ±5 s |
| `Shift ←` / `Shift →` | Previous / next track |
| `L` | Full-screen lyrics |
| `Q` | Queue |
| `S` | Shuffle |
| `M` | Mute |
| `Ctrl L` | Like the current track |

**Gamepad:**

| Button | Action |
| --- | --- |
| D-pad / left stick | Navigate |
| A | Launch |
| B | Back |
| X | Favorite |
| Y | Surprise Me |
| LB / RB | Switch platform filter |
| Start | Command palette |

## Privacy

Nexus has no account, no telemetry and no analytics.

| Network request | When it happens |
| --- | --- |
| Cover art (Steam CDN, Steam Store search, SteamGridDB if you add a key) | When a game has no cover |
| Song search (iTunes Search API) and audio streams | When you use the music player |
| Lyrics (lrclib.net) | When you open lyrics |
| One update check (GitHub Releases) | Once per launch |
| First-run download of the open-source audio helper [yt-dlp](https://github.com/yt-dlp/yt-dlp) into `%LOCALAPPDATA%\Nexus\bin` | Once, on first run |

Your library and settings stay on your PC (`%APPDATA%\com.nexus.launcher`).

## Install

1. Download [**Nexus.exe**](https://github.com/Piercyn/nexus/releases/latest/download/Nexus.exe).
2. Run it. That's it: no installer, no account. Nexus updates itself from here on.

Requirements: Windows 10 / 11 (x64) with the WebView2 runtime (preinstalled on both).

### Windows SmartScreen

Nexus is an independent app without a paid EV code-signing certificate (yet), so Windows may
show *"Windows protected your PC"* the first time. Click **More info → Run anyway**.

You don't have to take our word for it:

- Every release lists the **SHA-256** of `Nexus.exe`. Check it with `Get-FileHash .\Nexus.exe -Algorithm SHA256`.
- The exe carries full version info (*Nexus Game Launcher* · Piercyn) and every in-app update is cryptographically signed and verified before it's installed.
- VirusTotal scan of the latest release: *link added with each release*.

Found a bug or have an idea? [Open an issue](https://github.com/Piercyn/nexus/issues/new).

## License

Proprietary freeware © 2026 Piercyn. All rights reserved: free to download and use, but not to copy, modify or redistribute. Game names and artwork belong to their respective owners. Nexus is
not affiliated with Valve, Epic Games, Riot Games, Discord or any other platform it supports.
