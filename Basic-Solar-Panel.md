# Overview
The Basic Solar Panel generates a small amount of energy from dawn to dusk and is divided by 2 at dawn and dusk. Weather also has an impact on the amount of energy generated and no energy is generated at night. See below for a full list of conditions for energy.

### Limitations 
- Will only work with aluminum wires.

### Features
- Supplies low grid power.

# Time 
| Name | Min Time | Max Time |
| --- | --- | --- |
| Dawn | 23000 | 23999 |
| Day | 0 | 11999 |
| Dusk | 12000 | 12999 |
| Night | 13000 | 22999 |

# Energy
Energy is calculated based on the weather and time of day. Also there are some conditions when the block generates energy.
1. The block must be able to see the sky.
2. The block below can receive energy from the top of the block.
3. The block below is in the ``c:cables/aluminum`` block tag or it has a blockstate property called ``energy_up`` set to true.
4. The time must be dawn, day or dusk, Eg: the time must not be between 13000 and 22999 (night).

| Time | Weather | Energy |
| --- | --- | --- |
| Dawn/Dusk | Clear | 20 |
| Dawn/Dusk | Rain | 10 |
| Dawn/Dusk | Thunder | 5 |
| Day | Clear | 40 |
| Day | Rain | 20 |
| Day | Thunder | 10 |
| Night | Clear | 0 |
| Night | Rain | 0 |
| Night | Thunder | 0 |

# Crafting
The recipe requires 4 aluminum ingots, 3 glass blocks, 1 circuit board and 1 aluminum cable.  
  
![Basic Solar Panel](https://raw.githubusercontent.com/northwesttrees-gaming/cctvcraft5/refs/heads/main/wiki/recipes/basic_solar_panel_crafting.png)  

### Tags
| Item | Tag |
| --- | --- |
| [Aluminum Cable](https://github.com/northwesttrees-gaming/cctvcraft5/wiki/Aluminum-Cable) | c:cables/aluminum |
| [Aluminum Ingot](https://github.com/northwesttrees-gaming/cctvcraft5/wiki/Aluminum-Ingot) | c:ingots/aluminum |
| [Circuit Board](https://github.com/northwesttrees-gaming/cctvcraft5/wiki/Circuit-Board) | cctvcraft:resources/circuit_board |
| [Glass](https://minecraft.wiki/w/Glass) | c:glass_blocks/colorless |


# Uses
- None

# Changes
- ``CCTVCraft 5.0.0``
  - Added the Basic Solar Panel block
  - Added the assets for the Basic Solar Panel
  - Added support for the Basic Solar Panel to generate energy for the block below.
  - Added blockstates to the Basic Solar Panel block to indicate the weather of the world.