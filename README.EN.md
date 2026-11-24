Русский: [README.md](README.md)

# gwd_anomaly_map — "Anomaly Map"

A GlobalWar test addon: one console command shows or hides the icons of all the anomalies of all levels on the PDA
map. Lua script, strings and an XMLOverride patch of `map_spots` only; no base files are replaced.

## Command

| Command | What it does |
|---|---|
| `gwd_anomaly_map` | toggle |
| `gwd_anomaly_map 1` (`on`, `true`) | show |
| `gwd_anomaly_map 0` (`off`, `false`) | hide |

## How it works

- **What is an anomaly.** All the server objects of alife are walked; an anomaly is an object whose section has a
  `class` starting with `ZS_` or `Z_` (the same rule as `gw_spawner`), except campfires (`Z_CFIRE`), team bases
  (`Z_TEAMBS`) and radiation / psy fields (`Z_RADIO`, `ZS_RADIO`).
- **All levels.** A mark is put on the server object (`level.map_add_object_spot`); the engine takes the level and the
  position from it, so the anomalies of offline levels are shown too.
- **Icons.** Own spot types `gwd_anomaly_map_electro` / `_fire` / `_acid` / `_gravity` (the icons of the detector) —
  the patch `configs/ui/mod_map_spots[_16]_gwd_anomaly_map.xml`. The kind is guessed by the name of the section,
  gravity by default. The hint of a mark is the section of the anomaly.
- **Save.** The marks are not saved (the types have no `store`, they are put without `_ser`), so a save loads without
  the addon. The flag "shown" is kept in `addons.state`; after a load and a level change the marks are put again
  (`actor_on_first_update`).
- **Unload.** `on_unload` takes back the subscription, the marks and the command.
- Anomalies that appear after the command (e.g. from `gwd_dynamic_anomalies`) get a mark after the command is run again
  or after a load.

## Files

- `addon.ltx`, `catalog/` — manifest and catalog card;
- `gamedata/scripts/gwd_anomaly_map_main.script` — all the logic;
- `gamedata/configs/ui/mod_map_spots_gwd_anomaly_map.xml`, `mod_map_spots_16_gwd_anomaly_map.xml` — spot types;
- `gamedata/configs/text/{rus,eng}/st_gwd_anomaly_map.xml` — strings.
