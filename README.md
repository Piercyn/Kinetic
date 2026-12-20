<div align="center">

# Kinetic

**Every game you own. One monochrome launcher. A pro crosshair studio. ~8 MB while you play.**

Kinetic is a single portable `Kinetic.exe`. It finds your games across every launcher in under 0.2 s
and gives each one a real cover. Then it gets out of the way: while you're gaming the whole UI shuts
down, leaving only a tray icon of about 8 MB.

[**Download Kinetic.exe**](https://github.com/Piercyn/Kinetic/releases/latest/download/Kinetic.exe) · Windows 10 / 11 · Free · No installer

*Formerly Nexus. Existing installs update in place and keep all of their data.*

</div>

---

## Why Kinetic

| | Kinetic | Typical Electron launcher |
| --- | --- | --- |
| RAM while gaming | **7.9 MB private RAM** (UI fully closed) | 150–400 MB |
| Browser processes while gaming | **0 WebView2 processes** | 4–8 Chromium |
| Library scan (Steam, Epic, Riot, GOG, Ubisoft, EA, Battle.net, Rockstar, Xbox, shortcuts) | **< 0.2 s** | seconds |
| Install | **None**: one portable exe, auto-updating | installer + updater service |

> Measured on Windows 11 with the private working set (what Task Manager calls "Memory"). The UI is a
> WebView2 window that is **destroyed**, not hidden, the moment a game starts. It is rebuilt
> instantly when you return.

## Features

- **Every launcher, one grid.**
  - Steam (with playtime), Epic, Riot, GOG, Ubisoft Connect, EA app, Battle.net, Rockstar, Xbox / Game Pass, and desktop and Start-menu shortcuts.
  - Duplicates merge automatically.
  - Multi-drive aware.
- **Crosshair Studio.**
  - A native Windows overlay that is click-through and never steals focus.
  - It follows your game's monitor and is DPI-aware.
  - Layers: lines (plus, T or X), center dot, outer ring or arcs, brackets, outline and glow.
  - Ships with 36 presets.
  - Halo / shadow, flip, a 50–200 % size scaler, and favorites (`Alt ]` can cycle only those).
  - Six preview backgrounds, including a 4× pixel grid.
  - `KINETIC-` share codes.
  - Per-game profiles that switch on when a game launches.
  - `Alt C` toggles the overlay; `Alt ]` cycles presets.
- **Color & Vibrance.**
  - Real-time saturation (0–200 %), contrast, brightness and gamma.
  - On AMD GPUs it uses the driver's own color controls: no FPS cost, and it also works in exclusive-fullscreen games. On other GPUs it uses the Windows color filter.
  - 7 pro presets, `Alt V`, and per-game presets that switch on at launch and off at exit.
  - Your original colors are always restored: when switched off, on Quit, and even after a crash.
  - An interactive preview studio: three original scenes (island, sandstone, night interior) with a draggable before/after divider. The preview is a simulation; your screen only changes when Vibrance is on.
- **Direct launch.** Steam games start their own `.exe` when that's safe, skipping the Steam client UI. Games with anti-cheat (Easy Anti-Cheat, BattlEye, …) always launch through their platform.
- **Quick Launch from anywhere** (`Alt Space`). Kinetic opens its command palette over whatever you're doing.
- **Automatic live covers.** New games get real art, live, without a restart. Kinetic tries these sources in order:
  1. Steam's local cache;
  2. the Steam CDN;
  3. SteamGridDB, with your own optional key;
  4. strict Steam Store matching;
  5. a crisp 256 px icon on a dark collectible card.
- **Command palette** (`Ctrl K`). Launch any game, run any action, or type a song name and press Enter to play it.
- **Built-in music player.**
  - Search three sources at once: the official catalog (Apple's iTunes Search API), YouTube and SoundCloud. Filter with **All · Official · YouTube · SoundCloud**; every result shows its source (`OFFICIAL`, `YT`, `SC`).
  - Remixes, live, acoustic, slowed and sped-up versions stay separate results; identical uploads of the same recording are grouped.
  - Full tracks streamed instantly with nothing saved to disk. Tracks a provider only offers as a short clip are labelled `PREVIEW`.
  - Synced full-screen lyrics.
  - Local playlists with drag-to-reorder.
  - A queue, shuffle, repeat and Liked Songs.
  - Media keys.
- **Playtime intelligence.**
  - Total time, this week, top game of the week, last session and launch count.
  - Sessions survive a crash or power loss.
- **One Kinetic, always.** Opening `Kinetic.exe` again brings the running Kinetic to the front (even from the tray) instead of starting a second copy or a second tray icon.
- **Collections, details drawer, controller support, and Surprise Me** (`R`).
- **Backup & restore.**
  - One JSON file holds favorites, names, launch arguments, collections, hidden games, Liked Songs, playlists and crosshairs.
  - You see a preview before restoring, and an automatic rollback copy is saved.
- **Auto-updates.** Signed and verified. One click: Install & Restart. A *What's New* card appears once after each update.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `Alt Space` | Quick Launch from anywhere (falls back to `Ctrl Shift N` if taken) |
| `Alt C` / `Alt ]` | Toggle crosshair overlay / next crosshair preset (global) |
| `Alt V` | Toggle Color & Vibrance (global) |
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

## Privacy

Kinetic has no account, no telemetry and no analytics.

| Network request | When it happens |
| --- | --- |
| Cover art (Steam CDN, Steam Store search, SteamGridDB if you add a key) | When a game has no cover |
| Song search: iTunes Search API, plus YouTube and SoundCloud searches through the open-source [yt-dlp](https://github.com/yt-dlp/yt-dlp) | When you search in the music player (SoundCloud only with the All or SoundCloud filter) |
| Audio streams (YouTube / SoundCloud / iTunes previews) | When you play a song |
| Lyrics (lrclib.net) | When you open lyrics |
| Update check and release notes (GitHub Releases) | Once per launch |
| First-run download of the open-source audio helper [yt-dlp](https://github.com/yt-dlp/yt-dlp) into `%LOCALAPPDATA%\Kinetic\bin` | Once, on first run |

Your library and settings stay on your PC.

## Install

1. Download [**Kinetic.exe**](https://github.com/Piercyn/Kinetic/releases/latest/download/Kinetic.exe).
2. Run it. That's it: no installer, no account. Kinetic updates itself from here on.

Requirements: Windows 10 / 11 (x64) with the WebView2 runtime (preinstalled on both).

### Windows SmartScreen and antivirus

Kinetic is an independent app. The exe is **not** code-signed with a paid certificate, so Windows may
show *"Windows protected your PC"* the first time. Click **More info → Run anyway**.

You don't have to take our word for it:

- Every release lists the **SHA-256** of `Kinetic.exe`. Check your download with:
  `Get-FileHash .\Kinetic.exe -Algorithm SHA256`
- The exe carries full version info (*Kinetic Game Launcher* · Piercyn).
- Every in-app update is verified against a signature before it's installed.
- You can upload the exe to [VirusTotal](https://www.virustotal.com/) yourself. A few lesser-known
  engines sometimes flag unsigned, newly released apps; that is a heuristic, not a detection.

Found a bug or have an idea? [Open an issue](https://github.com/Piercyn/Kinetic/issues/new).

## License

Proprietary freeware. Copyright (c) 2026 Piercyn. All rights reserved: free to download and use, but not to copy, modify or redistribute. Game names and artwork belong to their respective owners. Kinetic is
not affiliated with Valve, Epic Games, Riot Games, Apple, YouTube, SoundCloud or any other platform it supports.
