# Tundra World

Tundra World is a selectable world type that turns the overworld into an ice age: frozen coasts, snowy forests and peaks, and an inland ice sheet of packed ice with melt ponds, erratic boulders and pine stands. It is built on Isekai API.

## Requirements

- Minecraft 1.21.1 with NeoForge.
- Isekai API 3.0.0 or newer, below 4.0.0, as required by the loader metadata.

Create a new world and pick **Tundra World** in the world type list. **Tundra World (Large Biomes)** and **Tundra World (Amplified)** use the same frozen biomes with the vanilla large-biome scale or taller terrain. The vanilla world type stays untouched, so Tundra World can sit alongside other terrain mods and other Isekai world types. Worlds made by an earlier version do not carry over: the biome list changed in 3.0.0, so unexplored chunks generate differently and a visible seam appears at the edge of what you explored. Play an old save on the version that created it.

## How it works

Tundra World ships only datapack JSON.

- `data/frozen_world/worldgen/world_preset/frozen.json` is the world type shown in the create-world screen, with its own dimension type at `data/frozen_world/dimension_type/frozen.json` (vanilla overworld rules) and its own noise settings at `data/frozen_world/worldgen/noise_settings/frozen.json` (the vanilla overworld noise settings with `isekai_api:worldshape_surface_top` added ahead of the vanilla surface rule, so the ice sheet's packed-ice top is placed).
- The biome source is a vanilla-style `multi_noise` limited to cold biomes (frozen and deep frozen ocean, frozen river, snowy beach, stony shore, snowy plains, ice spikes, taiga, snowy taiga, grove, snowy slopes, windswept hills, gravelly hills and forest, frozen and jagged peaks, and the three cave biomes) plus Tundra World's own `frozen_world:ice_sheet` (`worldgen/biome/ice_sheet.json`), which takes the far-inland band.
- `data/frozen_world/isekai/worldshape/frozen.json` is the worldshape, applied only to dimensions using the Tundra World dimension type (`required_dimension_types`), so a vanilla world in the same save is left alone. It reaches its biomes through the `#minecraft:is_overworld` tag, so any biome that ends up in the world type gets the same sky and fog. Structures generate only where a solid block sits directly beneath the structure's start position; strongholds are always allowed.
- The ice sheet carries shallow melt ponds (`configured_feature/melt_pond.json` and `placed_feature/melt_pond.json`): the vanilla lake feature with packed ice as its barrier and water as its fluid, so the pool cuts into the ice. Nothing in the world type freezes the surface back over, so the water stays open.
- Erratic boulders dot the ice sheet (`configured_feature/glacial_erratics.json` and `placed_feature/glacial_erratics.json`): the vanilla block pile of andesite, one or two blocks tall, placed only where the block underneath is packed ice, about 40 blocks apart.
- Short pines grow in small stands on the ice sheet (`configured_feature/ice_pine.json` and `placed_feature/ice_pine.json`): the vanilla tree feature with a spruce trunk five to seven blocks tall and a single cone of needles, placed in groups of two to four where the ground is packed ice. The trunk and the dirt under it are both packed ice, so no dirt patch shows through the sheet.
- The preset is merged into the vanilla `world_preset/normal` tag, which is what puts it in the create-world list. The Large Biomes and Amplified presets copy the same biome source and differ only in their `generator.settings`.

## License

[All Rights Reserved](LICENSE). Modpack inclusion is allowed without permission or credit.

## Downloads and support

Downloads: [CurseForge](https://www.curseforge.com/minecraft/mc-mods/tundra-world) · [GitHub Releases](https://github.com/KURONAMI333/tundra-world/releases/tag/v3.0.0).

For bugs and questions, comment on the [CurseForge page](https://www.curseforge.com/minecraft/mc-mods/tundra-world) or DM [@kuronami333 on X](https://x.com/kuronami333).

[Source](https://github.com/KURONAMI333/tundra-world) · [License](LICENSE)
