# Overview
Aluminum Ore is a block that can be harvested with silk touch and smelted to make Aluminum Ingots.  
  
It is also possible to mine the block with fortune to obtain Raw Aluminum which can also be smelted into the same item.

# Generation
The block generates between two times, details are listed below.

### Normal Generation
- Ore size around 5.
  - Places stone variation if the block is in the ``minecraft:stone_ore_replaceables`` block tag.
  - Places deeplate variation if the block is in the ``minecraft:deepslate_ore_replaceables`` block tag.
- 10 tries per chunk.
- Random XZ within the chunk.
- Triangular distribution between Y level -16 and 112.
- Only in biomes staged with ``minecraft:is_overworld`` biome tag.
- 25% chance to discard the ore if exposed to air.

### Large Generation
- Ore size around 10.
  - Places stone variation if the block is in the ``minecraft:stone_ore_replaceables`` block tag.
  - Places deeplate variation if the block is in the ``minecraft:deepslate_ore_replaceables`` block tag.
- 10 tries per chunk.
- Random XZ within the chunk.
- Triangular distribution between Y level -16 and 112.
- Only in biomes staged with ``minecraft:is_overworld`` biome tag.
- 25% chance to discard the ore if exposed to air.

# Breaking
- Requires a stone pickaxe or better.
- Deepslate variation has a hardness of 4.5
- Stone variation has a hardness of 3
- Deepslate and Stone ores have a blast resistance of 3.
- Mining with silk touch will drop the block.
- Mining the block without fortune or silk touch will drop 1 raw aluminum.
- Mining the block with fortune will drop raw aluminum with a court depending on the level:
  - Fortune 1: 1~2
  - Fortune 2: 1~3
  - Fortune 3: 1~4

# Tags
| Type | Tag |
| --- | --- |
| Block/item | c:ores/aluminum |
| Block | minecraft:needs_stone_tool |
| Block | minecraft:minable_picaxe |

# Uses
- [Aluminum Ingot](https://github.com/northwesttrees-gaming/cctvcraft5/wiki/Aluminum-Ingot)
- [Raw Aluminum](https://github.com/northwesttrees-gaming/cctvcraft5/wiki/Raw-Aluminum)

# Changelog
- ``CCTVCraft 5.0.0``
  - Added Aluminum Ore
  - Added Deepslate Aluminum Ore
  - Added Aluminum Ore features.
  - Added Aluminum Ore loot tables.
  - Added fortune and silk touch support to Aluminum Ore.
  - Added Aluminum Ore generation in the overworld.