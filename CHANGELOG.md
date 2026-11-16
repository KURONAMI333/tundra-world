# Changelog

All notable changes to Tundra World follow this file. Versions before 1.0.0
were development-only and not released.

## [3.0.0] - 2026-10-30

Requires Isekai API 3.0.0. The biome list is new (the full set of vanilla cold
biomes plus the ice sheet), so worlds from 1.x do not carry over.

### Added
- **The full set of cold biomes, and an ice sheet inland.** The world now
  generates every vanilla cold biome (taiga, groves, snowy slopes, windswept
  hills, frozen and jagged peaks, stony shores and the cave biomes, alongside the
  five from 1.x), and the far-inland band becomes the ice sheet, Tundra World's
  own biome: one continuous expanse of packed ice.
- **Snow drifting over the ice sheet.** The ice sheet now has a light snowfall
  effect that no vanilla cold biome carries, so the inland ice reads as living
  weather rather than a still white plain.
- **A fog that follows the ice.** The far ice now fades into a white haze at 480
  blocks instead of the vanilla 192, so the open expanse stays readable without
  a hard edge at the render distance. The haze starts at 160 blocks, and each
  biome keeps its own fog colour.
- **Large Biomes and Amplified variants.** The world type list also offers
  Tundra World (Large Biomes) and Tundra World (Amplified), with the same
  packed-ice sheet, melt ponds, erratic boulders and pine groves as the standard
  world, played at a wider biome scale or with taller terrain.
- **Melt ponds in the ice sheet.** Shallow pools of open water now sit in the
  packed ice, roughly one per 70 by 70 blocks of ice sheet, each a few blocks
  deep. They leave the inland ice flat and open, but give the walk across it
  somewhere to stop, and the water does not freeze over.
- **Erratic boulders on the ice sheet.** Grey andesite rocks now break through
  the packed ice every 40 blocks or so, one or two blocks tall and a couple of
  blocks wide. They give the crossing landmarks to steer by, and the sheet stops
  reading as one continuous surface.
- **Pine groves on the ice sheet.** Short pines now stand in small stands, three
  or four together more often than not and a lone tree elsewhere, one stand per
  150 by 150 blocks of ice sheet. Each trunk is five to seven blocks tall with a
  single cone of needles, and they grow only out of the packed ice, so the ice
  still reads as open country with a few places to shelter.

### Changed
- **Tundra World is now a world type, not an overworld replacement.** Create a
  new world with the vanilla world untouched, then pick **Tundra World** in the
  world type list. The vanilla `world_preset/normal` override is gone, so Tundra
  World no longer fights other terrain mods or other Isekai world types over
  the same files. Worlds made by an earlier version keep their explored chunks,
  but unvisited areas generate with the new biomes, so the boundary is a visible
  seam. Play an old save on the version that created it.
- The frozen preset moved to
  `data/frozen_world/worldgen/world_preset/frozen.json`,
  with its own dimension type at `data/frozen_world/dimension_type/frozen.json`
  (vanilla overworld rules) and its own noise settings at
  `data/frozen_world/worldgen/noise_settings/frozen.json` (the vanilla overworld
  noise settings, with the worldshape's surface rule ahead of the vanilla one). The preset is merged into the vanilla
  `world_preset/normal` tag, which is what puts it in the create-world list.
- The worldshape moved from the inline `apply_worldshape` biome modifier to
  `data/frozen_world/isekai/worldshape/frozen.json`, referenced by
  `isekai_api:apply_worldshape_ref`. It applies only to dimensions using the
  Tundra World dimension type (`required_dimension_types`), so vanilla worlds are
  left alone.
- The worldshape's default structure gate is now `isekai_api:solid_floor` with
  `min_clearance` 0, so a structure only generates where a solid block sits
  directly under its start position. It replaces an `isekai_api:y_in_range` from
  Y -64 to 320, which covered the whole world height and accepted every
  candidate. Strongholds are exempt (`isekai_api:always`), so the End stays
  reachable.
- `applies_to` names the `#minecraft:is_overworld` tag instead of the five biome
  keys, so a biome added to the world type later keeps the same sky and fog.

### Removed
- `data/minecraft/worldgen/world_preset/normal.json`
- `atmosphere.has_precipitation` from the worldshape. It repeated the vanilla
  value for each of the five biomes and changed nothing in game.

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
