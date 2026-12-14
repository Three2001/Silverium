# Silverium — Silver Palace Mod Hub

**Created & maintained by 3**

Silverium is a free, open-source Windows mod manager built specifically for **Silver Palace** — combining clean XXMI character subfolder organization, live in-game `F10` hot-reloading, an integrated GameBanana Discover browser, shader-hash clash detection, and a Day-1 UE5 `Engine.ini` optimizer inside a Victorian nocturnal desktop app.

---

## Core Features

- **Clean XXMI Character Subfolders** — Organizes mods into `Playable Characters/<Character>`, `NPCs`, `Weapons & Relics`, `UI & System`, and `Unassigned` inside `%APPDATA%\XXMI Launcher\SPMI\Mods` using zero-copy Windows directory junctions or `DISABLED ` prefixes.
- **Multi-Format Mod Support** — Handles XXMI `.ini` character mods, Unreal Engine 5 `.pak` mods (`Content\Paks\~mods`), and Win64 `.asi` plugins with official game binary protection and UAC fallback.
- **Live GameBanana Browser (Game ID 24145)** — Browse, filter (with configurable NSFW blur/hide), inspect previews, and 1-click download & auto-install mods directly from [GameBanana Silver Palace](https://gamebanana.com/games/24145).
- **Live `F10` In-Game Hot-Reload & `.ini` Keybind Switcher** — Toggle mods or rebind `[Key...]` hotkeys while Silver Palace is running and push instant `F10` reloads without Alt-Tabbing.
- **Clash Detection, Rollback & Bisect Troubleshooter** — Detects `[TextureOverride...]` shader-hash and same-character collisions, creates 1-click rollback backups, and includes a binary-search broken-mod troubleshooter.
- **Day-1 UE5 `Engine.ini` Optimizer** — Apply safe clarity, fog/shadow, stutter-mitigation, and frame-pacing presets with automatic `Engine.ini.silverium.bak` backup & restore.
- **Cloud DB Sync** — Pulls roster updates, supporter Honor Roll entries, and release notifications from `cloud-db.json`.

---

## Installation

1. Download the latest **`Silverium Setup 1.0.0.exe`** from [GitHub Releases](https://github.com/Three2001/Silverium/releases/latest).
2. Run the installer *(if Windows SmartScreen appears on an unsigned build, click **More info -> Run anyway**)*.
3. Launch **Silverium** — your Silver Palace launcher, UE5 shipping binary, `~mods` folder, `Engine.ini` directory, and `XXMI Launcher` paths are auto-detected on first launch.

### Building from Source

```powershell
npm install
npm run typecheck
npm run build
npm run dist:win
```

---

## Community & Support

Silverium is **100% free forever**. If you'd like to support ongoing development by **3**:

- **Discord Community:** https://discord.gg/52KjpjsNu9
- **GameBanana (Silver Palace):** https://gamebanana.com/games/24145
- **Patreon:** https://www.patreon.com/3vr
- **Ko-fi:** https://ko-fi.com/B1L02CEG2K
- **GitHub:** https://github.com/Three2001/Silverium
