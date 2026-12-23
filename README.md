# Tarn

**All your games in one place. A crosshair, better colors and your music next to them. And while you play, only a tray icon is left.**

Tarn is one file for Windows 10 and 11. No installer, no account, no telemetry.

[**Download Tarn.exe**](https://github.com/Piercyn/Kinetic/releases/latest/download/Tarn.exe)

> **Tarn was called Kinetic, and Nexus before that.** Same app, same data. If you already have it, it updates by
> itself: your games, playtime, crosshairs, playlists and settings stay where they are, and there is nothing to
> reinstall. Your file keeps its name (`Kinetic.exe`) until you rename it.

A tarn is a small, still mountain lake. What you play rises from it, everything else sinks under it.

## While you play

When a game starts, the window closes completely, browser engine included. What stays is a tray icon, your crosshair,
your colors and, if you like, your music. When the game ends, the window comes back.

| Measured on Windows 11 | |
| --- | --- |
| Memory while a game runs | 1.4 MB half a minute into a game, a few MB later on |
| Browser processes while a game runs | none |
| From double-click to usable, startup screen off | 0.66 s |
| Size of the file | 7.9 MB |

## What it does

**Games**
- Finds what is installed: Steam, Epic, Riot, GOG, Ubisoft Connect, EA app, Battle.net, Rockstar, Xbox and shortcuts. Doubles are merged.
- Finds covers by itself. You can choose your own.
- Starts the game directly when that is safe. Games with anti-cheat always start through their own launcher.
- Playtime per game and per week, collections, favorites, names and launch options of your own.
- Works with a controller, and from anywhere with `Alt Space`.

**Crosshair**
- 124 crosshairs, all adjustable: lines, dot, frame, brackets, outline, glow. Or let it make one up.
- A normal Windows overlay: clicks go through it, it never takes focus, and nothing is injected into a game.
- Per game, switching on when the game starts. Share one as a `TARN-` code. Codes from Kinetic and Nexus still work.

**Vibrance**
- Saturation, contrast, brightness, gamma, warmth and lighter shadows, with 31 presets and your own.
- On AMD it uses the driver, so it costs no frames and works in exclusive full screen. On other cards it uses the Windows color filter.
- Your original colors always come back: when you turn it off, when you quit, and after a crash.

**Display**
- Other resolutions and refresh rates, with a preview of how they fill your screen.
- A change you don't confirm goes back by itself.

**Music**
- Searches the official catalog, YouTube and SoundCloud together, and says where each result comes from.
- Playlists, liked songs, a queue, synced lyrics and media keys. Nothing is saved to disk.

**Streaming and performance**
- Controls OBS: scenes, sound, recording and streaming. A password is kept in Windows Credential Manager.
- Stream-Proof hides the crosshair or the window from recordings, and checks that Windows really does it.
- Live processor, graphics card, memory and network, with a plain sentence about what is holding your PC back.

**And**
- A search for everything (`Ctrl K`): games, pages, commands, songs.
- Backups in one file, with a preview before you restore and a safety copy of what you had.
- Updates that install themselves, checked against a signature, and never during a game.

## Shortcuts

| Key | |
| --- | --- |
| `Alt Space` | Open the search from anywhere |
| `Alt C`, `Alt ]` | Crosshair on or off, next crosshair |
| `Alt V` | Vibrance on or off |
| `Ctrl K` | Search and commands |
| `Ctrl 1` to `Ctrl 9` | Go to a page |
| Arrow keys, `Enter`, `F` | Choose, play, favorite |
| `/` | Search your games |
| `R` | A random game |
| `F5` | Look for new games |

On the Music page: `Space` play or pause, arrows to seek, `Shift` with arrows for the previous or next song, `L` lyrics,
`Q` queue, `S` shuffle, `M` mute, `Ctrl L` like.

## What it asks the internet for

| | When |
| --- | --- |
| Covers: Steam, and SteamGridDB if you add your own key | A game has no cover yet |
| Songs: iTunes Search, and YouTube and SoundCloud through [yt-dlp](https://github.com/yt-dlp/yt-dlp) | You search or play music |
| Lyrics: lrclib.net | You open lyrics |
| New versions: GitHub Releases | At startup, and every 10 minutes while it runs |
| yt-dlp itself | Once, on the first start |

Your library and settings stay on your PC.

## Is it safe?

Windows may say it doesn't know this app: the file isn't signed with a paid certificate. Choose **More info**, then
**Run anyway**. To check your download, compare it with the SHA-256 in the release notes:

```powershell
Get-FileHash .\Tarn.exe -Algorithm SHA256
```

Found a problem? [Tell us](https://github.com/Piercyn/Kinetic/issues/new).

## License

Proprietary freeware. Copyright (c) 2026 Piercyn. All rights reserved: free to download and use, but not to copy, modify or
redistribute. Names and artwork of games belong to their owners. Tarn is not affiliated with Valve, Epic Games, Riot
Games, Apple, YouTube, SoundCloud or any other platform it works with.
