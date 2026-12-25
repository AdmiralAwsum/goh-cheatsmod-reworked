# Changelog

## 2.6 Reworked — MACE-Only Unified Release, 16-Slot Support & Codebase Audit Fixes

* **Unified Single Mod (MACE-Only):**
  * Integrated all `31` Japanese single infantry, squad, and authentic tank/artillery crew templates (`mace_humans.mi` / `mace_human_tags.mi`) directly into the main mod and removed the separate `CheatsMod 2.6 - MACE Japan Infantry Addon` submod.
  * Removed the runtime MACE probe (`cheatsmod_mace_probe`) so Imperial Japan and all `88` all-faction MACE unique vehicles are active immediately at mission start with zero startup delay.
  * Restored MACE's `16` Frontlines `.mi` map overrides in `resource/map/multi.pak`.
  * Updated documentation and Steam Workshop page to state clearly that this mod is targeted exclusively at **MACE** (Vanilla and other overhaul mods are not supported).
* **16-Player Slot Expansion (`0`–`15`):**
  * Expanded auto player detection, Settings player switcher (`Player 1`–`Player 16`), all cheats, and all unit spawners from `8` slots (`0`–`7`) to all `16` GEM2 player slots (`0`–`15`) to fix long Dynamic Conquest sessions where the engine assigns the human player to slot `8+`.
* **Codebase Audit Bug Fixes:**
  * **Armory Chest Overflow Fix (`armory_cheatsmod.def`):** Removed invalid `99` quantity counts from non-stackable weapons and tools (which previously overflowed the box with Panzerschrecks on item #1 and dropped the remaining 102 items). All `37` firearms/launchers/flamethrowers now spawn loaded (`filled`/`filling`) alongside generous stackable ammo, grenades, flares, bandages, repair kits, and `0.1s` cheat mines inside `{Size 36 24}` so 100% of all `103` items fit cleanly with spare space for gear swapping.
  * **US Medium Tank #9 Rearm Fix:** Fixed copy-paste bug in `cheats/tanks/american/medium/9` (`M4A3 (105) HVSS`) where the trigger rearmed `cheats/tanks/american/medium/8` instead of itself, causing it to stop working after the first spawn.
  * **`m_cheats.mi` Player Slot Alignment Fix:** Normalized all `10` legacy player blocks (`0`–`15`) in `m_cheats.mi`, fixing original CheatsMod 2.6 off-by-one/duplicated `0`–`7` → `1`–`8` mappings.
  * **Repair Vehicles Log Spam Fix:** Excluded `{prop ammo_crate}` from `cheats/active/repair` vehicle selectors, eliminating 33× `Component "..." not found in ammo_cheatsmod_global` warnings in `game.log` on every Repair click.
  * **Dead Script Cleanup:** Removed dead `outdated_game_cheat` button show call and `15` dead `{"trigger"}` calls referencing removed legacy triggers.

## 2.6 Reworked — OP Armory Chest (All-Faction Weapons, Gear & Ammo)

* **New Support Menu Option — `Armory Chest` (`cheat_armory` → `armory_cheatsmod`):**
  * Added a dedicated **Armory Chest** button right above **Ammo Box** in the **Support** menu (icon: `inf_crate_usa`), spawning a standalone equipment chest with **no auto-resupply aura** so you can freely drop or swap a soldier's existing rifle, clips, and grenades without an ammo aura immediately refilling their pockets.
  * Sized at `{Size 36 22}` (`{weight 10000000}`) with **103 stacked slots** (`21/22` rows packed, `90` free cells for swapping old gear), **99×** of every weapon, launcher, Panzerfaust, armor, flamethrower, flare gun, grenade, satchel, and tool, plus high-capacity dedicated ammo stacks (`500`–`9,999` rounds, `200` rockets, `9,900` flamethrower fuel, `99` artillery flares) for every firearm in the chest:
    * **AT Launchers & Rifles (All 5 Factions):** `panzershreck_54`, `panzerfaust_100`, `bazooka_m9a1` (HEAT-B + WP), `recoilless_m18` (57mm Recoilless Rifle + HEAT/HE), `piat` (HEAT-A), `ptrs`, `boys_mk1` (AP2), `pzb_39`.
    * **Assault Rifles & Elite Full-Auto:** `stg44_scope`, `stg44`, `fg42_scope`, `avt40`, `ppsh41_drum`, `bar_bipod`, `thompson_m1928a1_50`, `m1_carbine`, `suomi_m31_sjr_drum`, `lanchester_mk1_2`, `sten_mk6` (suppressed), `de_lisle_carbine` (suppressed).
    * **Portable Machine Guns:** `mg42_belt` (AP belts), `browning_m19a6`, `dt_bipod`, `dp_bipod`, `bren_mk2_drum`, `m26`.
    * **Snipers & Semi-Autos:** `g43_scope` (`rifle_ger gewehr` 10-rd mags), `svt40`, `mosin_scope`, `mosin_m27_scope`, `m1903a4` (AP clips), `enfield_no4_mk1t`.
    * **OP Special Gear:** `sn40_body_armor` (wearable steel breastplate), `fmw_41_flame_thrower` / `roks_3_flame_thrower` / `m2_flame_thrower` + `9,900` fuel, `flaregun_anm8` with `99`× **240mm** & `99`× **203mm VT Airburst** off-map artillery call-in flares, and silenced `welrod` pistol.
    * **Heavy Demolition & Grenades:** `geballteladung_3kg`, `satchel_charge_usa`, `satchel_charge_rus`, `dynamite_ger_x7`, `hafthohlladung`, `m24_geballteladung`, `rpg43`, `no82` Gammon, `m32_satchel` Kasapanos, WP (`m15_wp`), smokes (`nbk39`, `anm8_smoke`, `rdg1_smoke`), and frags (`m24_splinter`, `mk2`, `f1`).
    * **Pioneer, Medic, Recon & Instant Mines:** `repair_kit`, `morphine` (revive), all-faction bandages, `mine_detector`, `wirecutters`, `binocular`, `shovel_ger`, `sandbag_vehicle` (tank sandbag armor kit), `tent_kit` (medic tent), plus CheatsMod's `0.1s` instant-plant AT/AP mines (`m1a1_cheat`, `s_cheat`).
  * Automatically assigned to the active player slot (`cheat_options-player$`) and tagged `cheat_delete` so **Clear Cheated** removes spawned chests cleanly.
  * 100% vanilla-asset based — works identically in Vanilla, all DLCs, and MACE with zero crashes.
* **Dedicated Pure Resupply Crates Preserved:**
  * Kept **Support → Ammo Box** (`ammo_cheatsmod`), **Support → Paradrop Ammo** (`paradrop_ammo_ger`), and **Cheats → Infinite Ammo** (`ammo_cheatsmod_global`) as clean, dedicated FPS-friendly resupply crates separate from the Armory Chest.
* **Native Tooltips & Localization (`desc_cheatsmod.pot`):**
  * Added English entity & item hover tooltips for `armory_cheatsmod`, `ammo_cheatsmod`, `ammo_cheatsmod_global`, and the `0.1s` instant AT/AP cheat mines (`m1a1_cheat`, `s_cheat`), and updated the **Support** menu tooltip.

## 2.6 Reworked — Japan, UK & MACE Integration

* **Imperial Japan Faction & All-Faction MACE Unique Vehicles (MACE-Safe):**
  * Added **Imperial Japan** (`slot 7`, Rising Sun flag icon) with `75` vehicles & artillery (`16` BTR/Trucks, `11` Light Tanks, `19` Medium Tanks, `9` Heavy Tanks including Ro-Go / Chi-Se / Ho-Ri / O-I, and `20` Artillery/AA/AT guns including `320mm Type 98` & `45cm` Rockets).
  * Added `88` unique **MACE** vehicles & artillery across **Germany, USA, Finland, USSR, UK, and Other/Special (France & Sweden)** (Maus, E-100, Wanze, T29/T30/T34/T95, Little David, IS-3/IS-4M/IS-6/IS-7/T-42, Char 2C, ARL-44, SAV m/43, etc.).
  * **100% Vanilla/Non-MACE Safe:** Added a runtime `cheatsmod_mace_probe` check (`type_21_rocket_booster_stat`) so Japan & `[MACE]` menus remain hidden when MACE is not loaded, and base `mod/` includes zero MACE-only `{Human}` templates.
  * Added optional `mace_infantry_addon/` (`cheatsmod_mace_infantry`) unlocking `10` Japanese single infantry roles, `8` Japanese squads, and authentic Japanese tank/artillery crews (`cheat_jpn_crew` / `cheat_jpn_artm`); without the addon, Japanese vehicles cleanly fall back to `cheat_german_crew` / `cheat_german_artm`.
* **UK / Commonwealth Faction & Menu Fixes:**
  * Added UK/Commonwealth faction (`67` vehicles/artillery + `10` single infantry + `8` squads) and fixed `tankgetsfilled` missing `cheat_brit_crew`, `cheat_brit_artm`, `cheat_jpn_crew`, and `cheat_jpn_artm` crew conversions.
  * Fixed Single Units (`10` roles per faction), pinned `Back` (`cheat_return`) to the top of submenus, and fixed misidentified vehicle/squad labels.

## 2.6 Reworked (v1.069.0)

* **UI & Map Update (v1.069.0):**
  * Rebuilt `SceneGameView.xml` from base game `v1.069.0` with an independent `cheat_reinforcement_layer` so the Cheat Menu persists after all Conquest waves are called in.
  * Rebuilt `resource/map/multi.pak` (388 maps, preserving MACE's 16 Frontlines maps) and `resource/map/single.pak` (91 missions) from `v1.069.0` + MACE.
* **Auto Player Detection & Co-op Support:**
  * Added `cheats/auto_detect_player` using `autoassign` + `_user` tag detection across player slots `0`–`7`.
  * Updated friendly cheat selectors to target `{select {player "X"} {tag _user}}`.
* **English-Only Cleanup:**
  * Removed `_说明.txt`, translated `singlecheats.pot` to English (`Language: en`), and stripped Chinese labels from `cheats.mi`, `m_cheats.mi`, and `option_tags.mi`.
* **Conquest Additions:**
  * Added **Instant Win (Conquest)** button (`gameover_request_player_win$ = 1`).
  * Added `resources_*.set` with `2000` starting/max CP and `2.0` CP/sec regeneration.
* **Cheat & Performance Fixes:**
  * Fixed `extension.mod` syntax for Instakill (`armor {scale 0.01}`) and Range & Accuracy (`aim_range {scale 3}`, `accuracy {scale 5}`), and fixed swapped Aimrange ON/OFF icons.
  * Added `cheats/active/repair` trigger and exposed **Repair All Vehicles** in the Cheats menu.
  * Re-enabled `cheats/destroyarmor` with `{count -1}`.
  * Fixed **Max Veterancy** (`veterancy 8`) selector to include vehicle/gun crews and Conquest `_user` units.
  * Added **Fast Mine Engineer** (40 AT + 40 AP `0.1s` mines, Shift-queueable) and doubled direct mine spawns to 8 mines per click with `0.2s` arming.
  * Rewrote `cheat_supply.inc` using MACE's `/properties/resupply.inc` to eliminate FPS drops and added working **Infinite Ammo** global resupply entity.
