# Overview
Both [Aluminum Ore](https://github.com/northwesttrees-gaming/cctvcraft/wiki/Aluminum-Ore) and Aluminum Deepslate Ore are generated using the same feature, with the Deepslate variation appearing exclusively below Y level 0.
- Silk Touch: When mined with Silk Touch, the ore block itself will drop, allowing for strategic collection and storage.
- Drops: Mining these ores yields 1 to 3 pieces of [Raw Aluminum](https://github.com/northwesttrees-gaming/cctvcraft/wiki/Raw-Aluminum) without Silk Touch and is affected by the Fortune enchantment.

# Properties
| Property | Value |
| --- | --- |
| Creative tab | CCTVCraft |
| Hardness | 4.5 |
| Resistance | 3 |
| Rotation | None |
| Requires correct tool | True |
| Tool type | Pickaxe |
| Tool tier | Stone |
| Drops | Loot Table |
| Sound | Stone |
| Map color | Deepslate |
| Piston | Normal |
| AI pathfinding | Blocked |

# Ore Generation
Aluminum Ore generates in clusters of up to 9 blocks using specific generation features. The generation process follows these steps:

1. Generation Attempts: The ore feature will attempt to generate ``10 times`` per chunk.
2. Position Randomization: Each attempt randomizes the X and Z coordinates within the chunk.
3. Height Distribution: The height is set using a triangular distribution, with a minimum Y level of ``-24`` and a maximum Y level of ``56``.
4. Biome Restriction: Aluminum Ore only generates in biomes under the ``minecraft:is_overworld`` biome tag, ensuring it appears exclusively in the Overworld.
  
- The block will try to replace blocks with the ``minecraft:stone_ore_replaceables`` block tag above the Y level of 0.
- If this fails it will try to replace blocks with the ``minecraft:deepslate_ore_replaceables`` block tag below the Y level of 0.

# Loot Table Drops
### Without Silk Touch
- When the block is mined without silk touch it can drop between 1 and 3 Raw Aluminum.
- Raw aluminum is also affected by fortune.
### With Silk Touch
- When the block is mined with silk touch, it will drop itself.
- Is not affected by fortune.
### Loot Table Properties
| Property | Value |
| --- | --- |
| Registry name | blocks/deepslate_aluminum_ore |
| Namespace | cctvcraft |
| Loottable type | Block |

# Minecraft Tags
> [!NOTE]
> These tags may be used by other mods or in CCTVCraft.

| Type | Namespace | Path | Tags & Items |
| --- | --- | --- | --- |
| Block | cctvcraft | recipes/aluminum | cctvcraft:aluminum_deepslate_ore |

# Changes
### CCTVCraft 5
- ``1.0.0``
  - Added the Aluminum Deepslate Ore.
  - Added the Aluminum Deepslate Ore texture.
  - Added the Aluminum Deepslate Ore Loottable.
  - Added the Aluminum Deepslate Ore block tag.