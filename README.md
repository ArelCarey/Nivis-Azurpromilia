<div align="center">

# Nivis — Azur Promilia

**A monochrome, high-FPS utility suite & single-EXE loader for Azur Promilia (Windows x64).**

<p>
  <b>English</b> &nbsp;|&nbsp;
  <a href="./README.zh-CN.md">简体中文</a> &nbsp;|&nbsp;
  <a href="./README.zh-TW.md">繁體中文</a> &nbsp;|&nbsp;
  <a href="./README.ja.md">日本語</a>
</p>

<p>
  <a href="https://discord.gg/bD4PcgvSU">
    <img src="https://img.shields.io/badge/Discord-Join%20Server-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join Discord Server" />
  </a>
  <img src="https://img.shields.io/badge/Version-1.0.0-111111?style=for-the-badge" alt="Version 1.0.0" />
  <img src="https://img.shields.io/badge/Platform-Windows%20x64-111111?style=for-the-badge&logo=windows&logoColor=white" alt="Windows x64" />
</p>

</div>

---

## Discord Verification Required

> [!IMPORTANT]
> **Nivis Loader requires Discord server membership verification before it can launch.**
>
> 1. Join the official Discord server first:
>    <a href="https://discord.gg/bD4PcgvSU"><img src="https://img.shields.io/badge/Discord-Join%20Official%20Server-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord" align="absmiddle" /></a> &nbsp; (`https://discord.gg/bD4PcgvSU`)
> 2. Run `Nivis-Loader.exe`. It first verifies that you are using the latest version (`version.json`), then opens your browser for Discord OAuth2 authorization.
> 3. Once your membership in the server is verified, your token is encrypted locally with Windows DPAPI (you will not need to re-authorize on every launch; membership is still checked on startup).
> 4. To switch Discord accounts, run `Nivis-Loader.exe --logout-discord` to clear the local login cache.

---

## Quick Start

1. Join the Discord server via the badge above.
2. Launch `Nivis-Loader.exe` **before** starting the game (or while the game is closed).
3. Wait for version check, Discord verification, and data loading (`0%–100%`) to complete.
4. When prompted **"现在可以打开游戏进程"** (Ready to launch the game), start `AzurPromilia.exe` — the loader attaches automatically and closes itself once initialized.
5. In-game default controls:
   - `Insert` or `/` — Show / Hide the Nivis workspace (collapses to a draggable snowflake button when hidden)
   - `End` — Stop active features and restore default state

---

## Feature Overview

### 1. Workspace & Global Controls
- **Monochrome Nivis Workspace**: Minimalist black-and-white UI with subtle snowfall, smooth page transitions, and a collapsible floating snowflake dock.
- **Global Master Switch**: One-click pause/resume for all features while preserving every toggle and parameter.
- **Story Protection (`Story Focus`)**: Safely pauses combat, auto-skip story, and world automation during important cutscenes while retaining non-intrusive visual/movement options.
- **Overview Dashboard & Instant Search**: Live counters for active modules, exploration progress, auto-skip status, egg radar count, automation stats, and instant keyword navigation.
- **Seamless Scene Transitions**: Enabled features automatically stay active and re-apply across map/world teleports and loading screens.

### 2. Combat
- **Survival & Offense**:
  - God Mode (damage immunity)
  - Stealth (avoid enemy detection)
  - Fast Break (rapidly deplete enemy toughness)
  - Always Crit (100% critical hits)
  - Multi-Hit (replay damage instances on hit, configurable `2–10` hits)
- **Skills & Resources**:
  - No Skill Cooldown
  - Infinite Energy
  - No Catch-Ball Cooldown
- **Quick Combat Actions**:
  - Force Leave Combat
  - Kibo Duel Instant Win (button + customizable hotkey)
- **Kill Aura**:
  - Automatic area attack with configurable radius (`5–80m`), max targets per tick (`1–20`), and trigger interval (`0.2–2.0s`)
  - Built-in Shiny & Special/Variant Kibo protection toggles (avoids Shiny Kibos by default)

### 3. Movement & Teleport
- **Map Cursor Teleport**: Open the world map, hover over any destination, and press the hotkey to teleport with automatic ground snapping and optional auto-close map.
- **Free Movement (Flight)**: 3D movement (`WASD` move, `Space` / `Ctrl` ascend & descend, `Shift` boost) with configurable speed (`5–60 m/s`).
- **Ground Movement Speed**: Adjustable running/sprinting speed multiplier (`1.0x–10.0x`).
- **Coordinate & Quest Teleport**: Manual `X / Y / Z` teleport with ground-snap toggle, one-click read current coordinates, and instant teleport to tracked quest target.
- **Custom Waypoints**: Save up to `32` named coordinates locally with one-click teleport and delete.

### 4. Visual & ESP
- **Native Game-FPS ESP**: Synchronized with native game framerate (`120/144/240+ FPS`, zero jitter) with configurable range (`30–500m`), Box, Health Bar, Display Name, Distance, and Interactable Item markers.
- **Unlimited-Range Shiny Kibo Indicator**: Native 3D HUD indicator for Shiny and Variant Kibos regardless of distance.
- **Whole-Map Kibo Egg Icons**: Independent of the ESP toggle; borderless floating egg markers with off-screen directional indicators and real-time disappearance after pickup.
- **Framerate & UI**: Unlock FPS & disable VSync (unlimited or `30–360 FPS` cap), Hide Game UI for clean screenshots.
- **Combat Visual Filters**: Disable Ultimate Camera Cut-ins, Hide Combat Damage Numbers.

### 5. World & Automation
- **Time & Environment**: Global Game Speed multiplier (`0.2x–5.0x`), Lock World Time (`00:00–23:59`).
- **Aggro & Auto-Fishing**: No Monster Aggro (peaceful exploration), Auto-Fishing (auto-cast & auto-reel with live status and catch counter).
- **Silent Auto-Pickup**: Configurable range (`1–70m`) and interval (`0.2–3.0s`) with separate toggles for:
  - Normal Items / Drops / Kibo Eggs (silent server pickup without F-key animation)
  - Breakables / Resource Nodes
  - Nearby Chests
  - Oculus / Special Collectibles
- **Standalone Auto-Puzzle**: Proximity auto-solve + one-click solve nearby, configurable detection range (`10–120m`) and delay (`0.3–5.0s`), auto-claim full-star/tier rewards, plus a live nearby puzzle list with direct Solve & Teleport buttons.
- **Whole-Map Kibo Egg Radar**: Full-map server & table scan covering both specific and normal/pooled Kibo Eggs, one-click teleport to nearest egg, and a scrollable distance-sorted egg list.

### 6. Auto-Explore
- **Current-Map Automated Route**: 3-phase progress tracking (`Transfer Points` → `Chests & Collectibles` → `Puzzles`).
- **Selectable Targets**: Transfer Points, Collectibles, Chests, Puzzles, and Auto-Claim Regional Exploration Level Rewards.
- **Route Controls**: Configurable per-stop wait delay (`0.8–2.5s`), "Unlock Waypoints Only" mode, and an always-available Stop control.

### 7. Story, Tasks & Utilities
- **Auto-Skip Story**:
  - Auto-skip story cutscenes, NPC dialogues, and tutorial popups (triggered only in safe playback states to avoid softlocks)
  - Force-unlock skip buttons on unskippable cutscenes & auto-confirm skip popups
  - Auto-select dialogue branches and interact options
  - Auto-skip operation guides
  - Story playback speed multiplier (`1.0x–5.0x`)
  - One-click **Skip Current Story**, **Skip Operation Guide**, and **Story Unstuck** (available even under Story Protection)
- **Direct Task Completion**: Single-step or continuous tracked-quest progression with Stop control and automatic skip for server-validated/key-reward mechanics.
- **Scene & Task Tools**: Task Rescue, Star-Vein Team Heal, Clear Map Fog, Cycle Scene Weather, Collectible Outline Toggle, One-Click Daily & All Rewards.
- **Portable Panels (9 Shortcuts)**: Shop, Entrust Shop, Cooking, Mail, Party Formation, Kibo Box, Home Center, Home Tech, Quick Craft.

### 8. Settings & Persistence
- **UI Scale**: `0.80x–1.50x` dynamic scaling.
- **Local Configuration**: Save & load all settings and custom waypoints at `%APPDATA%\Nivis\config.ini`.
- **Customizable Hotkeys**: Menu Toggle, Master Switch, Story Protection, Map Teleport, and Kibo Duel Instant Win.

---

<div align="center">
  <sub>Need help or updates? Join our <a href="https://discord.gg/bD4PcgvSU">Discord Server</a>.</sub>
</div>
