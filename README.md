# Gates of Hell: Ostfront - CheatsMod 2.6 Reworked (v1.069.0 + MACE)

An English-only, modernized rework of **CheatsMod 2.6** for **Call to Arms - Gates of Hell: Ostfront (v1.069.0)** and **MACE** (plus BM Mod, 01 WAVE, Realism Sound Pack, Mount Everything, and Conquest).

See [CHANGELOG.md](./CHANGELOG.md) for the full list of fixes and changes.

## Install

1. Copy `mod/` into your game's `mods/` directory (for example, `Call to Arms - Gates of Hell\mods\cheatsmod_26_1069_fix`).
2. *(Optional, for MACE users wanting Japanese infantry/squads/crews)* Also copy `mace_infantry_addon/` into `mods\cheatsmod_mace_infantry` and activate **CheatsMod 2.6 - MACE Japan Infantry Addon** **after** `CheatsMod 2.6` (with **MACE** enabled). Without this addon, CheatsMod still spawns all `75` Japanese vehicles/artillery (crewed via fallback) and all `88` all-faction MACE unique vehicles when MACE is active, and runs 100% safely in Vanilla without MACE!
3. In the in-game **Mods** menu, disable the original Steam Workshop `CheatsMod 2.6` and activate **CheatsMod 2.6 (1.069 + Conquest Fix)** after **MACE**.

### Recommended Load Order (with MACE)

1. `MACE`
2. `BM Mod - Gates of Hell`
3. `BM Mod - MACE Compat Patch`
4. `Everything Stays - MACE`
5. `BM Mod + Everything Stays - MACE Compat` *(optional merged `entitymanager.set`)*
6. `01 WAVE`
7. `Wobble's Sounds` *(or your preferred sound mod)*
8. `Mount Everything`
9. `CheatsMod 2.6 (1.069 + Conquest Fix)`
10. `CheatsMod 2.6 - MACE Japan Infantry Addon` *(optional, requires MACE)*

## Features & Fixes

* **Persistent UI in Conquest (v1.069.0 `SceneGameView.xml`):**
  * Moved `gui_gc_reinforcement` into an independent upper-right panel (`cheat_reinforcement_layer`) outside `unitspawn_layer`, so the Cheat Menu **never disappears** when all Conquest call-in waves are deployed.
* **Automatic Human Player Detection (Solo & Co-op/Multiplayer):**
  * Automatically detects the active human player slot (`0`–`7`) at mission start via `autoassign` + Conquest's `_user` tag, and targets all human players in Co-op/MP without buffing AI bots.
* **100% English Localization:**
  * Removed `_说明.txt`, rewrote `singlecheats.pot` (`Language: en`), and cleaned all hardcoded Chinese strings from `cheats.mi`, `m_cheats.mi`, and `option_tags.mi`.
* **Conquest Quality-of-Life:**
  * **Instant Win (Conquest):** Triggers `gameover_request_player_win$ = 1` to finish and win the active Conquest battle immediately with full rewards.
  * **2000 CP Call-In Budget:** `resources_*.set` starts with `2000` CP (`Limit 2000`, `PointsPerSecond 2.0`) so all 5 waves, airstrikes, and emplacements can be deployed immediately.
* **Fixed & Reworked Cheats:**
  * **Max Veterancy:** Sets all alive friendly infantry, gun crews, and vehicle crews to Level 8 (`veterancy 8`).
  * **Instant Vehicle Repair (`Repair All Vehicles`):** Restores `body`, `turret`, `gun`, `engine`, `trackleft`, `trackright`, `wheel`, `shield`, `mantlet`, and `cabin` to `work`.
  * **Instakill & Range/Accuracy (`extension.mod`):** Fixed broken MoW:AS2 modifier syntax to valid v1.069.0 syntax (`armor {scale 0.01}`, `aim_range {scale 3}`, `accuracy {scale 5}`), fixed swapped Aimrange ON/OFF icons, and added `1s`–`1.5s` delays to continuous loops.
  * **Destroy Enemy Armor:** Re-enabled trigger with `{count -1}` across all player slots.
  * **OP Armory Chest (`Support → Armory Chest`):** Spawns a standalone equipment chest with **no auto-resupply aura** (so dropped soldier gear never auto-refills while you swap loadouts), stocked with **99×** of every faction's top AT launchers, Panzerfaust 100s, assault rifles (`StG 44 Scoped`, `FG-42 Scoped`, `AVT-40`, `PPSh-41 Drum`, `Suomi SJR Drum`, `BAR`, `Thompson 50-rd`, `De Lisle`), portable MGs (`MG 42 AP`, `M1919A6`, `DT`/`DP`, `Bren Drum`, `Lahti M/26`), snipers (`G43 Scope`, `M1903A4`, `Enfield No.4 T`, `Mosin M27 Scope`), `SN-40` steel body armor, flamethrowers + fuel, an **off-map 240mm / 203mm VT artillery call-in flare pistol**, heavy demolition charges, AT/WP/smoke/frag grenades, repair kits, morphine, tank sandbag kits, medical tents, `0.1s` instant mines, and **dedicated ammo for every firearm**.
  * **Fast Mines + Shift-Queueable Engineer:** Direct mine spawn drops **8 armed mines** in `0.2s`, and the **Fast Mine Engineer** in the Support menu spawns with **40 AT + 40 AP lightweight instant-plant (`0.1s`) mines** so you can hold **Shift** and queue entire minefields.
  * **FPS-Friendly Ammo Box & Working Infinite Ammo:** Replaced the laggy 300-item scan with universal `/properties/resupply.inc` (`radius 30`, `resupplyPeriod 3`) and fixed Infinite Ammo to spawn/remove an invisible global resupply entity (`radius 500`).

## Rebuilding from Source

The `scripts/` folder contains the Python scripts used to build and patch the `.pak` archives from a local Gates of Hell `v1.069.0` + MACE installation:

* `scripts/build_base_1069.py` — extracts fresh `v1.069.0` + MACE `.mi` maps and patches `SceneGameView.xml`.
* `scripts/rework_cheatsmod.py` — applies the English translation, player auto-detection, Conquest instant win/budget, fast mines, and trigger/modifier fixes to `mod/`.
