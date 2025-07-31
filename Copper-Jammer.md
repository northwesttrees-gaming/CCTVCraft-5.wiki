# Overview
The Copper Jammer block is used to disrupt camera connections, temporarily turning off the camera and preventing people from viewing the camera's location.

## Oxidization
Copper Jammers, over time, will oxidize. This impacts the range, cutting the range in half each time it weathers. The effects can be reversed by right-clicking on the block with any axe. 
  
***In version 5.1***, the oxization system was overhauled to use a point system. Copper blocks in CCTVCraft use this new system, which is explained on [this wiki page](https://github.com/northwesttrees-gaming/cctvcraft5/wiki/Oxidization-System).

***In version 5.0***, the oxidization time depends on the block stage of oxidation. Copper Jammers have the most resistance, taking 72000 game ticks or 3 days without sleeping to change to the exposed stage. The exposed stage has 48000 ticks or 2 days without sleeping. The weathered stage has 24000 ticks without sleeping. And the oxidized version will not progress.

## Jamming Distance
As mentioned above, the oxidation stage will impact the radius that the jammer can disable cameras. Copper Jammers have a radius of 64 blocks. Exposed Copper Jammers have a radius of 32 blocks. Weathered Copper Jammers have a radius of 16 blocks, and Oxidized Copper Jammers have a radius of 0 blocks.

## On/Off States
Right-clicking on the block will toggle the copper jammer on and off. When in the on state, cameras will, over time, detect the jammer being in the on state and then become disabled. Turning off the jammer will, over time, restore the state of the camera to the state before it was disabled.

## Breaking
Breaking a Copper Jammer requires a stone pickaxe or better. When the block is dropped, the oxidation properties are stored as well as the remaining time for the block to change states. Breaking this block also takes some time to break, so it's recommended to have an Iron or better tool to break the block.

# Recipes
## Crafting
![Copper Jammer](https://raw.githubusercontent.com/northwesttrees-gaming/cctvcraft5/refs/heads/main/wiki/recipes/crafting/copper_jammer.png)
### Required Resource
``Copper Jammer``:
- ``x5`` Copper Ingots
- ``x1`` [EMP Component](https://github.com/northwesttrees-gaming/cctvcraft5/wiki/EMP-Component)

``Full Breakdown``:
- ``x5`` Copper Ingots
- ``x2`` Iron Ingots
- ``x2`` Iron Nuggets
- ``x2`` Nether Quartz
- ``x2`` Redstone Dust
- ``x1`` Ender Pearl

### Recipe Tags
| Item | Namespace | Tag |
| --- | --- | --- |
| Copper Ingots | c | ingots/copper |
| EMP Component | cctvcraft | components/emp |

# Uses
- [Simple Wall Camera](https://github.com/northwesttrees-gaming/cctvcraft5/wiki/Simple-Wall-Camera)

# Videos
| [![Tutorial Video](https://raw.githubusercontent.com/northwesttrees-gaming/cctvcraft5/refs/heads/main/wiki/pages/videos/thumbnial_cctvcraft_5_0_0_video_3.png)](https://youtu.be/htABr4DhniU) |
| --- |
| CCTVCraft 5.0.0 - Update Video - Part 3 |

# Changes
- ``5.0.0``
  - Added Copper Jammer
  - Copper Jammers disrupt camera connections to Monitors
  - Copper Jammers will oxidize over time.
  - Using an Axe on a weathered, exposed or oxidized copper jammer will repair it.
  - Copper Jammers have a radius of 64 blocks.
  - Exposed Copper Jammers have a radius of 32 blocks.
  - Weathered Copper Jammers have a radius of 16 blocks.
  - Oxidized copper Jammers do not disrupt cameras.
  - Copper Jammers can be toggled on and off.