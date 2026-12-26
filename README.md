# Gates of Hell: Ostfront - CheatsMod 2.6 Reworked (MACE Edition, v1.069.0)

An English-only, modernized rework of **CheatsMod 2.6** for **Call to Arms: Gates of Hell - Ostfront (v1.069.0)**, built specifically for **[MACE](https://steamcommunity.com/sharedfiles/filedetails/?id=2905667604)** and **Dynamic Conquest** (Solo & Co-op).

> **Note:** This mod is **targeted exclusively at MACE** and requires **MACE** to be enabled. Vanilla and other overhaul mods are **not supported**.

See [CHANGELOG.md](./CHANGELOG.md) for the full list of fixes and changes.

## Install

1. Copy `mod/` into your game's `mods/` directory (for example, `Call to Arms - Gates of Hell\mods\cheatsmod_26_1069_fix`).
2. In the in-game **Mods** menu, disable the original Steam Workshop `CheatsMod 2.6` and activate **CheatsMod 2.6 (1.069 + Conquest Fix)** **after** **MACE**.

### Load Order

1. `MACE` *(Required)*
2. `CheatsMod 2.6 (1.069 + Conquest Fix)` *(Load last)*

## Features & Fixes

* **Full MACE Integration (Single Unified Mod):**
  * **Imperial Japan (7th Faction):** Fully integrated into the main mod with `10` single infantry roles, `8` infantry squads, authentic Japanese tank & artillery crews, and `75` vehicles & artillery — no separate addon required.
  * **88 All-Faction MACE Unique Vehicles & Artillery:** Spawnable across Germany, USA, Finland, USSR, UK / Commonwealth, and Other / Special (Maus, E-100, Wanze, T29/T30/T34/T95, Little David, IS-3/IS-4M/IS-6/IS-7/T-42, Char 2C, ARL-44, SAV m/43, etc.).
  * **UK / Commonwealth (6th Faction):** `10` single infantry roles, `8` squads, and `67` vehicles & artillery.
  * **MACE Map Support:** Rebuilt `single.pak` (`91` missions) and `multi.pak` (`388` maps) from `v1.069.0` + DLCs + MACE's `16` Frontlines maps.
* **Persistent UI in Conquest (v1.069.0 `SceneGameView.xml`):**
  * Moved `gui_gc_reinforcement` into an independent upper-right panel (`cheat_reinforcement_layer`) outside `unitspawn_layer`, so the Cheat Menu **never disappears** when all Conquest call-in waves are deployed.
* **16-Slot Automatic Human Player Detection (Solo & Co-op/Multiplayer):**
  * Automatically detects the active human player slot across all `16` GEM2 player slots (`0`–`15`) via `autoassign` + Conquest's `_user` tag (fixing long Conquest sessions where the engine assigns players to slot `8+`), without buffing AI bots. Manual slot override (`0`–`15`) is also available in Settings.
* **100% English Localization:**
  * Removed `_说明.txt`, rewrote `singlecheats.pot` (`Language: en`), and cleaned all hardcoded Chinese strings from `cheats.mi`, `cheats_dcg.mi`, `m_cheats.mi`, and `option_tags.mi`.
* **Conquest Quality-of-Life:**
  * **Instant Win (Conquest):** Triggers `gameover_request_player_win$ = 1` to finish and win the active Conquest battle immediately with full rewards.
  * **2000 CP Call-In Budget:** `resources_*.set` starts with `2000` CP (`Limit 2000`, `PointsPerSecond 2.0`) so all 5 waves, airstrikes, and emplacements can be deployed immediately.
* **Fixed & Reworked Cheats:**
  * **Max Veterancy:** Sets all alive friendly infantry, gun crews, and vehicle crews to Level 8 (`veterancy 8`).
  * **Instant Vehicle Repair (`Repair All Vehicles`):** Restores all 33 vehicle components (`body`, `turret`, `aux_turret*`, `gun*`, `engine*`, `transmission`, `track*`, `wheel*`, `shield*`, `mantlet`, `cabin`, `fuel`, `ammo`) on friendly, captured/stolen, and repairable battlefield wrecks without healing active enemy vehicles or touching ammo crates.
  * **Instakill & Range/Accuracy (`extension.mod`):** Fixed broken MoW:AS2 modifier syntax to valid v1.069.0 syntax (`armor {scale 0.01}`, `aim_range {scale 999}`, `accuracy {scale 999}`), fixed swapped Aimrange ON/OFF icons, and added `1s`–`1.5s` delays to continuous loops.
  * **Destroy Enemy Armor:** Re-enabled trigger with `{count -1}` across all 16 player slots.
  * **OP Armory Chest (`Support → Armory Chest`):** Spawns a standalone equipment chest with **no auto-resupply aura** (so dropped soldier gear never auto-refills while you swap loadouts), stocked with **99×** loaded all-faction AT launchers, Panzerfaust 100s, assault rifles (`StG 44 Scoped`, `FG-42 Scoped`, `AVT-40`, `PPSh-41 Drum`, `Suomi SJR Drum`, `BAR`, `Thompson 50-rd`, `De Lisle`), portable MGs (`MG 42 AP`, `M1919A6`, `DT`/`DP`, `Bren Drum`, `Lahti M/26`), snipers (`G43 Scope`, `K98k Scope`, `M1903A4`, `Enfield No.4 T`, `Mosin M27 Scope`), `SN-40` steel body armor, flamethrowers + fuel, an **off-map 240mm / 203mm VT artillery call-in flare pistol**, demolition charges, AT/WP/smoke/frag grenades, repair kits, morphine, tank sandbag kits, medical tents, `0.1s` instant mines, and **high-capacity matching ammo stacks for every firearm**.
  * **Fast Mines + Shift-Queueable Engineer:** Direct mine spawn drops **8 armed mines** in `0.2s`, and the **Fast Mine Engineer** in the Support menu spawns with **40 AT + 40 AP lightweight instant-plant (`0.1s`) mines** so you can hold **Shift** and queue entire minefields.
  * **FPS-Friendly Ammo Box & Working Infinite Ammo:** Replaced the laggy 300-item scan with universal `/properties/resupply.inc` (`radius 30`, `resupplyPeriod 3`) and fixed Infinite Ammo to spawn/remove an invisible global resupply entity (`radius 500`).

## Rebuilding from Source

The `scripts/` folder contains the Python scripts used to build and patch the `.pak` archives from a local Gates of Hell `v1.069.0` + MACE installation:

* `scripts/build_base_1069.py` — extracts base `v1.069.0` assets and patches `SceneGameView.xml`.
* `scripts/rework_cheatsmod.py` — applies the English translation, 16-slot player auto-detection, integrated MACE Japan infantry/vehicles, Conquest instant win/budget, OP Armory Chest, fast mines, map rebuilds, and trigger/modifier fixes to `mod/`.
