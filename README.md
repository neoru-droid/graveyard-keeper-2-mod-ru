# Graveyard Keeper 2 - Keeper's Folio / Фолиант Хранителя v1.0 (EN | RU, Native Mod)

Native code mod (`modinfo.json` + `0Harmony.dll`) for **Graveyard Keeper 2** (`v1.012.9+`, Steam / GOG / Epic). Zero `.exe` files, zero launch options required on Windows, Steam Deck, or Linux, instant `EN | RU` switch inside the overlay, `80% / 100% / 125%` scale, gamepad `L3 + R3`, and full `Alt+0` rollback.

![Keeper's Folio v1.0 for Graveyard Keeper 2](docs/screenshots/mod_01_comfort_ru.png)

## Features (v1.0)

- **Comfort (QoL)**: Loot & tech orb magnet (`x2 / x3 / Zone`), fast sleep & rest (`x2 / x3 / x5`), smart item stacks (`x2 / x5 / x10` with exact restore), gentle tools (`50%` or zero wear with restore), free building move without dismantling, and a 6-day week Calendar Mini-HUD (weekday, daily NPC, live clock, active mode pills).
- **Live Alchemy Grimoire**: reads all formulas directly from `GameBalance.Me`, with `ё -> е` search, Red / Green / Blue rune filters, and a "No spoilers" toggle.
- **Homestead & Save Backups**: workbench craft queue acceleration (`x10 / x20 / x50`), zombie & auto-craft speed (`x1.5 / x2.0 / x3.0`), auto-collect tech orbs, zone-wide chest storage, and 3-slot offline save snapshots (`AppData\LocalLow\Lazy Bear Games\Graveyard Keeper 2`).
- **Sandbox (OFF by default, manual opt-in)**: `+10 Gold`, `+50 R/G/B` tech points, `+25 Faith`, full energy / stamina / HP, clear insanity, invincibility, run speed (`x1.4 / x1.8`), time of day controls (pause / morning / noon / night), and a sanitized item spawner.

## Screenshots

| Comfort QoL & 6-Day Calendar HUD | Live Alchemy Grimoire |
| :---: | :---: |
| ![Comfort QoL and Calendar HUD](docs/screenshots/mod_01_comfort_ru.png) | ![Live Alchemy Grimoire](docs/screenshots/mod_02_grimoire_ru.png) |

| Homestead, Zombies & 3-Slot Save Backup | Steam Deck 80% scale (1280x800) |
| :---: | :---: |
| ![Homestead and Save Backups](docs/screenshots/mod_03_homestead_ru.png) | ![Steam Deck 80% UI](docs/screenshots/mod_04_deck_80.png) |

## Install / Установка

### Windows (Steam / GOG / Epic)
1. Close `Graveyard Keeper 2`.
2. Press `Win+R`, open `%USERPROFILE%\AppData\LocalLow\Lazy Bear Games\Graveyard Keeper 2`, and create `Mods\Code` inside if it does not exist yet (the game does not create `Mods\Code` automatically).
3. Extract `GraveyardKeeper2-Folio-Nexus-v1.0.zip` and copy the `GraveyardKeeper2Folio` folder into:
   ```text
   %USERPROFILE%\AppData\LocalLow\Lazy Bear Games\Graveyard Keeper 2\Mods\Code\
   ```
4. Launch the game and press `F1` or `F2` (`L3 + R3` on gamepad). Press `ESC` to close, `Alt+0` to reset all active modes.

### Steam Deck / Linux
1. Copy `GraveyardKeeper2Folio` into:
   ```text
   ~/.local/share/Steam/steamapps/compatdata/4358690/pfx/drive_c/users/steamuser/AppData/LocalLow/Lazy Bear Games/Graveyard Keeper 2/Mods/Code/
   ```
2. Launch the game (no `WINEDLLOVERRIDES` needed for Native mods) and press `F1` or `L3 + R3`.

### Uninstall / Удаление
Delete the `GraveyardKeeper2Folio` folder from `Mods\Code\`. Game files are never modified.

## VirusTotal

| File | Result | Report |
| :--- | :---: | :--- |
| `GraveyardKeeper2-Folio-Nexus-v1.0.zip` | 0 / 67 | [Open](https://www.virustotal.com/gui/file/165d894686b3058ba8edc0f927ab77c054080504a2dc996b238d2c7047524728) |
