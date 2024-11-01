# Overview
The **LEG Cable** is a cost-effective block that offers the same energy transfer rate as any standard CCTVCraft aluminum cable. This wire is encased in a protective insolation shell, providing added durability compared to exposed cables. It can connect seamlessly to a variety of devices, both for receiving and extracting energy, making it a versatile and affordable choice for energy management.

## Power Distribution
Power distribution follows a set order when attempting to transfer energy to connected blocks:
1. Primary Direction: Power is first distributed to the block below, provided it supports energy transfer.
2. Secondary Directions: If additional energy remains, the system attempts to send it to adjacent blocks in the following sequence:
    - North
    - East
    - South
    - West
3. Final Direction: If there is still excess energy and the block above supports energy transfer, the remaining power will be sent there.

## Energy Transfer Verification
When a block is considered for energy transfer, the system follows these verification steps:
1. Energy Reception Check: The block is checked to confirm if it can receive energy.
2. Wire Type Validation: The block must fall under one of the following tags:
    - cctvcraft:wires/aluminum, which applies to aluminum wires.
    - Forge and NeoForge Compatibility: Blocks must match the equivalent Forge and NeoForge tags for aluminum wires.
3. Device Compatibility: If the block does not match the aluminum wire tags, it is then checked against the cctvcraft:energygrid/low tag, which includes devices compatible with the energy grid.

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
| Item | cctvcraft | wool/black | neoforge, forge, minecraft |
| Item | neoforge | wool/black | minecraft:black_wool |
| Item | forge | wool/black | minecraft:black_wool |
| Item | minecraft | wool/black | minecraft:black_wool |

### Recipe Settings
| Setting | Value |
| --- | --- |
| Recipe type | Crafting |
| Registry | cctvcraft:leg_cable_crafting |
| Recipe namespace | cctvcraft |
| Recipe group | leg_cable |
| Crafting book category | Misc |
| Is crafting shapeless | false |

# Properties
| Property | Value |
| --- | --- |
| Creative tab | CCTVCraft |
| Hardness | 0.5 |
| Resistance | 0.5 |
| Rotation | All |
| Requires correct tool | False |
| Tool type | Axe |
| Tool tier | None |
| Drops | Self |
| Sound | Metal |
| Map color | Black |
| Piston | Destroy |
| AI pathfinding | Rail |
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
| Block | Bolean | cablesAluminumNorth | Used in the script for model connection. |
| Block | Bolean | cablesAluminumEast | Used in the script for model connection. |
| Block | Bolean | cablesAluminumSouth | Used in the script for model connection. |
| Block | Bolean | cablesAluminumWest | Used in the script for model connection. |
| Block | Bolean | cablesAluminumUp | Used in the script for model connection. |
| Block | Bolean | cablesAluminumDown | Used in the script for model connection. |

# Minecraft Tags
> [!NOTE]
> These tags may be used by other mods or in CCTVCraft.

| Type | Namespace | Path | Tags & Items |
| --- | --- | --- | --- |
| Block/item | cctvcraft | wires/aluminum | neoforge, forge |
| Block/item | neoforge | wires/aluminum | cctvcraft:leg_cable |
| Block/item | forge | wires/aluminum | cctvcraft:leg_cable |

# Changes
### CCTVCraft 5
- ``1.0.0``
  - Added the LEG Cable block.
  - Added the LEG Cable texture and model.
  - Added the LEG Cable crafting recipe.
  - Added the LEG Cable block and item tags for CCTVCraft, Forge, and NeoForge.