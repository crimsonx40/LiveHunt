# Live Hunt v1.0
![Live Hunt hero cover](assets/LiveHunt_Hero_Banner_v1.0.png)

**Live missable tracking across all 7 regions, 8 soft British Kokoro voices that read every readable text aloud, original ambient undertones, offline voice commands, and a streamer-friendly MENU, all on a second-screen overlay for The Witcher 3: Wild Hunt Remastered.**

By **Crimson Gaming** · **100% free, with no paywalls and no locked features.**

> This is an unofficial fan work for The Witcher 3: Wild Hunt and is not affiliated with, endorsed, or sponsored by CD PROJEKT RED.

---

## Downloads

| File | What it is | Where |
|---|---|---|
| `Witcher3LiveHunt_Release_v1.0.zip` | Companion overlay + plug-and-play installer (includes the game mod) | [GitHub Releases v1.0](https://github.com/crimsonx40/LiveHunt/releases/tag/v1.0) |
| `LiveHunt_Player_Guide.pdf` | Player's Guide | [GitHub Releases v1.0](https://github.com/crimsonx40/LiveHunt/releases/tag/v1.0) |
| `Witcher3LiveHunt_NexusMod_v1.0.zip` | Clean game mod only | Nexus Mods (link publishing right after v1.0) |

The game mod is also on Nexus Mods. The companion app lives here on GitHub because Nexus Mods quarantines uploads that contain PowerShell scripts.

**Supported:** Windows 10 (version 2004 or newer) or Windows 11 · The Witcher 3 Steam Remastered (5.0.6) first, plus GOG and Epic Games.

---

## Quickstart

1. Download `Witcher3LiveHunt_Release_v1.0.zip` from [Releases](https://github.com/crimsonx40/LiveHunt/releases/tag/v1.0) and extract it anywhere, for example `C:\LiveHuntOverlay`.
2. Run the installer (it finds Steam first, then GOG, then Epic, and lets you pick your microphone and speakers):
   ```powershell
   powershell -ExecutionPolicy Bypass -File Installer\Install-LiveHuntOverlay.ps1
   ```
3. For 60 fps live tracking, automatic letter/book reading and combat auto-dim, close the game and install the lightweight mod:
   ```powershell
   powershell -ExecutionPolicy Bypass -File Installer\Install-LiveHuntOverlay.ps1 -InstallMod
   ```
4. Double-click `Installer\Launch-LiveHuntOverlay.cmd`, then launch The Witcher 3.

Without `-InstallMod`, Live Hunt runs in **No-Mod Mode** and touches no game files, tracking Geralt from your latest save or a read-only memory probe.

Diagnostics: `Install-LiveHuntOverlay.ps1 -SelfCheck` · Repair: `Install-LiveHuntOverlay.ps1 -Repair` · Re-pick audio: `Install-LiveHuntOverlay.ps1 -ChooseAudio`

---

## Features

### Live Missable & Quest Tracking
- Live map of permanently missable items, unmarked secrets and lore pins across all 7 regions (White Orchard, Velen, Novigrad & Oxenfurt, Skellige, Kaer Morhen, Hearts of Stone, Blood & Wine / Toussaint) on the original unboosted game map artwork, plus a 100% route. 199 tracked entries: 134 missables, unmarked secrets and quests plus 65 lore pins, including the Kaer Morhen set and 5 DLC / Gwent missables.
- 60 fps live mod tracking (SRC: MOD) with a zero-mod save fallback (SRC: SAVE / MEM).
- Found items check off automatically: green check mark, dimmed strikethrough, Found / Collected tag. In Minimal Mode, found pins hide to keep the map clean.
- Missable Guard warns you before points of no return.

### Every Readable Text, 8 Soft British Kokoro Voices
Books, letters, diaries, contracts, notice-board flyers, world posters and signboards, bestiary, characters, glossary, the Places and Tutorials tabs, quest journal entries and bookshelves are read in full. **No robotic Windows voices are used anywhere**; alerts, quest/item updates and the built-in walkthrough also use soft British Kokoro voices.

| Cast | Voice | Reads | Undertone |
|---|---|---|---|
| Days of Yore | **Lily** | Medicine, alchemy, decrees, notices, bounties, newsworthy posts | Soft chamber strings |
| Days of Yore | **Emma** | Formal, chronicle-style letters and books by women | Smooth strings |
| Days of Yore | **Isabella** | Warm, personal, romantic letters and diaries by women | Orchestral harp |
| Days of Yore | **George** | Scholarly, historical, formal letters, lore and books by men | Subtle dramatic cello & strings swells |
| Days of Yore | **Fable** | Soldier, bandit and sailor letters, ballads and tales | Warm lute & harp |
| Townsfolk | **Alice / Daniel / Lewis** | General contracts, village notice-board flyers, everyday requests | - |

### Original Ambient Undertones
Five original mood-matched beds, rendered with the MIT-licensed FluidR3_GM soundfont. They sit about 25 dB under the speech, bloom gently in pauses, play only during letter and book reads, and stop with the voice in combat, cutscenes and NPC dialog.

### Hands-Free Voice Commands (offline)
`"read letter"` / `"read book"` · `"repeat"` · `"stop reading"` · `"stop listening"` · `"start listening"` · `"route mode on"` / `"route mode off"` · `"next stop"`, `"auto read menus on/off"` · `"lore only mode on/off"` · `"stop on book close on/off"` · `"reset defaults"` · `"open walkthrough"`, plus region jumps (including `"Kaer Morhen"`), zoom, `"find Geralt"`, `"minimal mode"` / `"full mode"` and OBS recording commands (`"start recording"`, `"stop recording"`, ...) through OBS WebSocket v5.

### MENU Toggles & Streamer Mode
**Auto-Read Menus** (default ON), **Lore-Only Mode** (default OFF) and **Stop on Book Close** (default ON; closing Inventory without a book popup open does not cut a read) join the MENU, and every toggle works by click and by voice.
Click the gold **MENU** button or say "open menu".

| Section | Switch | Default | What it does |
|---|---|---|---|
| | **Narration** | ON | Master switch for automatic reading |
| | **Ambient Music** | ON | Undertones behind letter/book reads |
| VOICES | **Emma / Isabella / George / Fable / Lily** | ON | Mute or unmute each narrator |
| | **Radar Beep** | OFF | Proximity ping near your target |
| | **Auto-Dim in Combat** | ON | Dims the overlay and stops reads in combat, cutscenes and NPC dialog |
| | **Map Tracking** | ON | Geralt's live position marker |
| | **Route Guidance** | ON | Area directions and the sequential 100% route |
| STREAMER MODE | **Hide from OBS** | **ON** | Windows `WDA_EXCLUDEFROMCAPTURE`: OBS, Discord and recordings don't see the overlay, but you still do. Turn OFF to show it on stream. |
| STREAMER MODE | **Stream Letter Audio** | OFF (private headset) | ON plays letter/book voices and music on your main speakers so OBS records them |
| STREAMER MODE | **Lore & Books** | ON | OFF keeps quest/item tracking while muting letter and book reads |
| | **Reset Defaults** | | Restores the recommended setup |

Streamers can pick and choose what their audience sees and hears, and keep the rest private.

---

## Licenses

| Component | License / source |
|---|---|
| Live Hunt overlay and companion scripts | Original work by Crimson Gaming, free for personal use |
| Kokoro-82M voices (bf_lily, bf_emma, bf_isabella, bm_george, bm_fable, bf_alice, bm_daniel, bm_lewis) | Apache License 2.0 |
| Ambient undertones | 100% original compositions by Crimson Gaming |
| FluidR3_GM soundfont (used to render the undertones) | MIT License, Copyright 2000-2002, 2008 Frank Wen |
| Witcher 3 game assets | None redistributed (no game music, audio or textures) |

Full license record: `undertones\LICENSES_AND_SOURCES.txt` inside the release zip.

---

## More from Crimson Gaming

- **YouTube (primary hub):** https://www.youtube.com/@CrimsonX40
- X: https://x.com/CrimsonX40
- Rumble: https://rumble.com/user/CrimsonGaming

---

*This is an unofficial fan work for The Witcher 3: Wild Hunt and is not affiliated with, endorsed, or sponsored by CD PROJEKT RED.*

*Live Hunt is 100% free, with no paywalls.*

## Permissions / License

**All Rights Reserved — Free Personal Use Only (No Re-uploads, No Rebranding, No Asset Reuse Without Permission, No Commercial Use)**

Copyright (c) 2026 Crimson Gaming. All Rights Reserved. Free for personal, non-commercial use only. You may download and use this mod and companion app for free, and show it in streams or videos with credit to Crimson Gaming (https://www.youtube.com/@CrimsonX40). You may NOT re-upload, redistribute, modify and re-release, rebrand, claim credit for, or monetize/paywall any part of this work without written permission from Crimson Gaming.

Third-party open-source components (Kokoro-82M, Apache-2.0; FluidR3_GM, MIT) keep their own licenses - see `THIRD_PARTY_LICENSES.txt` in the release.
