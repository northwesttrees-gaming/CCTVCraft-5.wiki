# Overview
The **Aluminum Copper Cable** is a cost-effective block that offers the same energy transfer rate as any standard CCTVCraft copper cable. This wire is encased in a protective aluminum shell, providing added durability compared to exposed cables. It can connect seamlessly to a variety of devices, both for receiving and extracting energy, making it a versatile and affordable choice for energy management.

# Recipes
## Crafting
### Recipe
![Recipe 1](https://github.com/northwesttrees-gaming/cctvcraft/blob/main/wiki/images/recipes/aluminum_copper_cable_crafting.png)
### Recipe Tags
> [!NOTE]
> Though recipes are under the cctvcraft namespace tags from both Forge and NeoForge namespaces are imported for compatibility.

| Type | Namespace | Path | Tags & Items |
| --- | --- | --- | --- |
| Item | cctvcraft | ingots/aluminum | neoforge, forge |
| Item | neoforge | ingots/aluminum | cctvcraft:aluminum_ingot |
| Item | forge | ingots/aluminum | cctvcraft:aluminum_ingot |
| Item | cctvcraft | ingots/copper | neoforge, forge |
| Item | neoforge | ingots/copper | minecraft:copper_ingot |
| Item | forge | ingots/copper | minecraft:copper_ingot |

### Recipe Settings
| Setting | Value |
| --- | --- |
| Recipe type | Crafting |
| Registry | cctvcraft:aluminum_copper_cable_crafting |
| Recipe namespace | cctvcraft |
| Recipe group | copper_cable |
| Crafting book category | Misc |
| Is crafting shapeless | false |

# Properties
| Property | Value |
| --- | --- |
| Creative tab | CCTVCraft |
| Hardness | 5 |
| Resistance | 6 |
| Rotation | All |
| Requires correct tool | True |
| Tool type | Pickaxe |
| Tool tier | Stone |
| Drops | Self |
| Sound | Metal |
| Map color | Iron |
| Piston | Normal |
| AI pathfinding | Blocked |
| Waterloggable | True |
| Tick rate | 1 |
| Is tile entity | true |
| Initial energy | 0 |
| Energy capacity | 192 |
| Max send energy | 32 |
| Max recive energy | 32 |

# Block Properties
| Name | Type | Value | Default |
| --- | --- | --- | --- |
| axis | Enum | none, c, cc | none |
| model | Enum | n, e, i, l, lt, t, tx, x, f, s | n |

# NBT Variables
| Scope | Type | Name | Use |
| --- | --- | --- | --- |
| Block | Bolean | cablesCopperNorth | Used in the script for model connection. |
| Block | Bolean | cablesCopperEast | Used in the script for model connection. |
| Block | Bolean | cablesCopperSouth | Used in the script for model connection. |
| Block | Bolean | cablesCopperWest | Used in the script for model connection. |
| Block | Bolean | cablesCopperUp | Used in the script for model connection. |
| Block | Bolean | cablesCopperDown | Used in the script for model connection. |

# Minecraft Tags
> [!NOTE]
> These tags may be used by other mods or in CCTVCraft.

| Type | Namespace | Path | Tags & Items |
| --- | --- | --- | --- |
| Block/item | cctvcraft | wires/copper | neoforge, forge |
| Block/item | neoforge | wires/copper | cctvcraft:aluminum_copper_cable |
| Block/item | forge | wires/copper | cctvcraft:aluminum_copper_cable |

# Changes
### CCTVCraft 5
- ``1.0.0``
  - Added the Aluminum Copper Cable block.
  - Added the Aluminum Copper Cable texture and model.
  - Added the Aluminum Copper Cable crafting recipe.
  - Added the Aluminum Copper Cable block and item tags for CCTVCraft, Forge, and NeoForge.