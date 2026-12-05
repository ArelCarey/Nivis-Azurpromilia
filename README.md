<div align="center">

# Nivis

**Azur Promilia utility tool for Windows x64.**

<p>
  <b>English</b> &nbsp;|&nbsp;
  <a href="./README.zh-CN.md">简体中文</a> &nbsp;|&nbsp;
  <a href="./README.zh-TW.md">繁體中文</a> &nbsp;|&nbsp;
  <a href="./README.ja.md">日本語</a>
</p>

<p>
  <a href="https://discord.gg/bD4PcgvSU">
    <img src="https://img.shields.io/badge/Discord-Join%20Server-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join Discord" />
  </a>
  <img src="https://img.shields.io/badge/v1.0.1-111111?style=for-the-badge" alt="v1.0.1" />
</p>

</div>

---

## Requirements

- **Discord verification is required.** Join the server first before running the loader:
  <a href="https://discord.gg/bD4PcgvSU"><img src="https://img.shields.io/badge/Discord-Join-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord" align="absmiddle" /></a>
- First launch will open your browser to sign in with Discord and check if you're in the server. After that your login is remembered locally (run `Nivis-Loader.exe --logout-discord` to switch accounts).
- Older loader versions are automatically disabled once a newer release is out.

## Usage

1. Join the Discord server above.
2. Run `Nivis-Loader.exe` (it automatically requests Administrator privileges via UAC).
3. Wait until loading hits `100%` and tells you to open the game (any already-running `AzurPromilia.exe` will be closed automatically before waiting).
4. Launch `AzurPromilia.exe`. The loader injects automatically and closes once done.

**Default Hotkeys**
- `Insert` / `/` — Toggle menu (collapses into a small movable icon when hidden)
- `End` — Stop everything and restore defaults

---

## Features

### Combat
- **God Mode** — Take no damage
- **Stealth** — Stay undetected by enemies
- **Fast Break** — Quickly drain enemy toughness
- **Always Crit** — Guaranteed critical hits
- **Multi-Hit** — Extra damage hits per attack (`2–10`)
- **No Skill CD / Infinite Energy / No Catch-Ball CD**
- **Force Leave Combat** & **Kibo Duel Instant Win** (with hotkey)
- **Kill Aura** — Auto-attack enemies in range (`5–80m`, max `1–20` targets, `0.2–2.0s` interval); skips Shiny Kibos by default with toggles for Shiny & Variant Kibos

### Movement & Teleport
- **Map Teleport** — Hover anywhere on the world map (including across different Big World maps) and press the hotkey to teleport and snap to ground (optional auto-close map)
- **Free Flight** — `WASD` move, `Space` / `Ctrl` up & down, `Shift` boost (`5–60 m/s`)
- **Move Speed** — Ground speed multiplier (`1.0x–10.0x`)
- **XYZ & Quest Teleport** — Enter coordinates, grab current position, ground snap, or jump straight to your tracked quest
- **Custom Waypoints** — Save up to `32` named spots locally

### Visual & ESP
- **ESP** — Runs at native game FPS (`30–500m` range): Box, HP bar, Name, Distance, Interactable items
- **Shiny Kibo Marker** — Shows Shiny / Variant Kibos at any distance
- **Kibo Egg Overlay** — Shows eggs across the map with off-screen direction arrows, independent of ESP
- **Purple / Random Chest Overlay** — Shows unopened daily random / purple chests across the current Big World map with 3D icons and off-screen direction arrows, independent of ESP
- **FPS Unlocker** — Disable VSync, uncapped or custom cap (`30–360 FPS`)
- **Hide Game UI** — Clean screen for screenshots
- **Combat Filters** — Skip ultimate camera cut-ins, hide damage numbers

### World & Farming
- **Game Speed** (`0.2x–5.0x`) & **Lock World Time** (`00:00–23:59`)
- **No Monster Aggro** — Monsters won't attack on sight
- **Auto-Fishing** — Auto-cast and reel when fishing, with catch counter
- **Auto-Pickup** (`1–70m`, `0.2–3.0s`) — Individual filters for drops & Kibo eggs (silent pickup), breakables/resources, chests, and oculus/collectibles
- **Auto-Puzzle** (`10–120m`, `0.3–5.0s` delay) — Auto-solve nearby puzzles, claim rewards, or solve/teleport from the nearby list
- **Kibo Egg Radar** — Scans the whole map for both specific and normal Kibo eggs (ignores decorative props), with nearest-egg teleport and a sorted list
- **Purple / Random Chest Radar & Teleport** — Automatically scans the entire current Big World map (ignoring AOI distance) for unopened random / purple chests with live refresh, 3D icons, off-screen direction arrows, nearest-chest teleport, and a distance-sorted one-click teleport list
- **Auto-Capture Kibo (Catalog Auto-Collection)** — Reads real server-side Kibo catalog progress, filters to capturable wild Kibos labeled by Big World map (with search & "incomplete rewards only" filter), automatically searches and switches across Big World maps to teleport to habitats, throws Star-Bond Cards (4 card strategies or specific card, configurable retries), and stops upon reaching the target collection count with optional auto-claim of catalog rewards

### Auto-Explore
- Automated route for the current map covering **Transfer Points**, **Collectibles**, **Chests**, and **Puzzles**
- Option to auto-claim regional exploration rewards when done
- Adjustable stop delay (`0.8–2.5s`), "Waypoints Only" mode, and instant Stop

### Story, Quests & Utilities
- **Auto-Skip Story**:
  - Auto-skip cutscenes, NPC dialogues, and tutorial popups
  - Force-unlock skip on unskippable scenes & auto-confirm skip prompts
  - Auto-pick dialogue choices & auto-skip operation guides
  - Story speed multiplier (`1.0x–5.0x`)
  - One-click **Skip Now**, **Skip Guide**, and **Story Unstuck**
- **Complete Current Quest** — Step-by-step or continuous progression for the tracked quest
- **Tools** — Task Rescue, Star-Vein Team Heal, Clear Map Fog, Cycle Weather, Collectible Outlines, One-Click Daily & All Rewards
- **Portable Panels** — Quick shortcuts for Shop, Entrust Shop, Cooking, Mail, Party, Kibo Box, Home Center, Home Tech, and Quick Craft

### Workspace & Settings
- **Story Protection** — One-click pause for combat, auto-skip, and automation when you want to watch story (customizable hotkey)
- **UI Fonts & Scale** — `9` built-in curated font presets with instant live switching, UI scale (`0.80x–1.50x`), feature search, custom hotkeys, and local config save/load (`%APPDATA%\Nivis\config.ini`)
