<div align="center">

# 🌙 Luna

**A full-featured in-game music player for Roblox executors.**  
Spotify links · YouTube downloads · synced lyrics · persistent playlist

---

</div>

## Overview

Luna is a Lua executor script that runs a complete music player inside any Roblox game. Drop audio files into your workspace, search and download from YouTube, or paste a Spotify link — it handles the rest. Lyrics are fetched automatically from multiple trusted sources and displayed in-game with kinetic line animations.

## Quick Start

Paste into your executor and run:

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/johnnygoodboy333-blip/Luna/main/Luna.lua", true))()
```

> Tested on Synapse X, KRNL, Fluxus, and Solara. Requires an executor with `writefile`, `readfile`, and `httpRequest` support.

---

## Features

| Feature | Details |
|---|---|
| 🎵 **Local Playlist** | Plays MP3, OGG, WAV from your executor workspace |
| 📺 **YouTube Import** | Search by name or paste a URL — downloads and saves the MP3 |
| 🟢 **Spotify Links** | Paste a Spotify track URL, metadata is read and the track is found on YouTube |
| 📝 **Synced Lyrics** | LRC-timed lyrics with kinetic animations, auto-corrects MV silent intros |
| 🌍 **World Lyrics** | 3D billboard lyrics parented to your camera |
| 💾 **Persistent State** | Queue, settings, and metadata survive restarts via `state.json` |
| 🔀 **Shuffle / Loop** | Full playback controls with queue management |
| 🎨 **Mini Player** | Compact pill mode that stays out of the way |

---

## Lyric Sources

Lyrics are fetched in priority order. First hit wins and is cached to disk as an `.lrc` file.

| Priority | Source | Notes |
|---|---|---|
| A | **LRCLIB** | Open, accurate, timestamped LRC |
| A2 | **Musixmatch** | Largest commercial lyric database |
| A3 | **AZLyrics** | Reliable English lyrics |
| B | **NetEase Cloud Music** | Strong coverage for C-pop and anime |
| C | **Kugou** | Secondary Chinese LRC source |
| D | **QQ Music / Megalobiz** | Additional fallbacks |
| E | **YouTube Closed Captions** | Official and auto-generated subtitles |
| F | **Whisper / Auto ASR** | Last resort — transcribes the audio |

---

## File Structure

After first run, SherPlayer creates the following in your executor workspace:

```
SherPlayer/
├── Local Playlist/        ← put your audio files here
├── YouTube Downloads/     ← auto-downloaded tracks land here
├── Covers/                ← album art cache
├── Lyrics/                ← cached .lrc files
└── System/
    ├── state.json         ← playlist, settings, and metadata
    ├── fallback.png
    └── debug_log.txt
```

---

## How Spotify Works

SherPlayer **does not stream from Spotify directly** — Spotify's audio is DRM-locked and requires an authenticated session their SDK doesn't expose.

What actually happens:

1. You paste a Spotify track URL
2. SherPlayer reads the track title and artist from Spotify (oEmbed → embed page → JSON-LD fallback)
3. It searches YouTube for `"Artist - Title official audio"` and downloads that MP3

Pasting a Spotify link is a convenience shortcut so you don't have to find the YouTube URL yourself.

---

## Changelog

> Luna is a fork of [xzyp music player](https://github.com/VenezziaX/xzypmusicplayerfun).

- **Rebrand** — all `xzyp` folder paths renamed to `SherPlayer` on disk; all UI labels, log strings, and display names rebranded to `Luna`
- **Feat: Rayfield loading screen** — Rayfield is loaded first and shows `"Luna | In-Game Music Player"` with a crescent moon icon before the main UI boots
- **Fix: Spotify status messages** — the old code showed `"No Spotify support"` even when Spotify detection was working correctly; messages are now accurate and use the correct status colors
- **Feat: Spotify triple-fallback** — `fetchSpotifyTrackById` now tries oEmbed → embed page JSON scrape → HTML JSON-LD parse, so cold oEmbed failures don't silently kill the import
- **Fix: MV intro silence auto-detection** — after lyrics load, a coroutine samples `Sound.PlaybackLoudness` every 100ms for up to 12 seconds; if ≥1.5s of silence is detected before audio starts, all cue times are automatically shifted forward via `RT.autoIntroOffset`
- **Fix: Playlist save hardened** — `writefile` now wrapped in pcall with an ID-based filename fallback; delete button cleans `State.titles` and `State.meta` so removed songs don't reappear on next run
- **Feat: Musixmatch + AZLyrics** — two new trusted lyric sources added at priority A2 and A3, ahead of the Chinese databases

---

## Credits

Original script by [VenezziaX](https://github.com/VenezziaX) — thanks for the base.  
Sample track courtesy of hypergamy vw6222. Default cover from weao.
