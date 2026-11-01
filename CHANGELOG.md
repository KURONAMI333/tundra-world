# Changelog

All notable changes to Tundra World follow this file. Versions before 1.0.0
were development-only and not released.

## [3.0.0] - 2026-10-30

Requires Isekai API 3.0.0. World generation is unchanged: the same frozen-only
biomes, the same terrain as vanilla overworld (same noise settings), and the same
sky and fog colors as 1.1.0.

### Changed
- **Tundra World is now a world type, not an overworld replacement.** Create a
  new world with the vanilla world untouched, then pick **Tundra World** in the
  world type list. The vanilla `world_preset/normal` override is gone, so Tundra
  World no longer fights other terrain mods or other Isekai world types over
  the same files. Worlds made by an earlier version keep their biomes and
  terrain almost unchanged.
- The frozen preset moved to
  `data/frozen_world/worldgen/world_preset/frozen.json` (same biome source),
  with its own dimension type at `data/frozen_world/dimension_type/frozen.json`
  (vanilla overworld rules) and its own noise settings at
  `data/frozen_world/worldgen/noise_settings/frozen.json` (an exact copy of the
  vanilla overworld noise settings). The preset is merged into the vanilla
  `world_preset/normal` tag, which is what puts it in the create-world list.
- The worldshape moved from the inline `apply_worldshape` biome modifier to
  `data/frozen_world/isekai/worldshape/frozen.json`, referenced by
  `isekai_api:apply_worldshape_ref`. It applies only to dimensions using the
  Tundra World dimension type (`required_dimension_types`), so vanilla worlds are
  left alone.

### Removed
- `data/minecraft/worldgen/world_preset/normal.json`

## [1.1.0] - 2026-08-05

Requires Isekai API 2.x. No world-generation change: terrain, biomes, ores,
structures and surface blocks are identical to 1.0.0.

### Changed
- Worldshape and biome-source `"type"` ids use the canonical `isekai_api:`
  prefix (the bare `isekai:` prefix is deprecated in Isekai API 2.x).
- The build resolves Isekai API from its raw-URL maven repo, so this repo
  builds without a sibling checkout.

## [1.0.0] - 2026-05-28

First public release. Datapack-only all-frozen overworld built on Isekai API.
