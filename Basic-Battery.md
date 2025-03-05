# Overview
The Basic Battery is a low-grid device used to store large amounts of energy for your electrical grids.

### Limitations 
- Will only work with low-grid blocks.

### Features
- Stores grid power.
- Aluminum Battery Cells can be charged or discharged here.

# Energy Stats
| Max Send | Max Receive | Max Storage | Initial Storage |
| --- | --- | --- | --- |
| 400 | 400 | 40,000 | 0 |

# Energy
1. The block will distribute energy to connected devices or cables on sides with connections.
2. The block below is in the ``c:cables/aluminum`` block tag or it has a blockstate property called ``energy_(side)`` set to true.
3. The ``energy_(sides)`` blockstates sides consist of up, down, north, east, south, and west eg: energy_up.
4. The sides depend on the rotation of the block.

# Crafting
The recipe requires 4 aluminum ingots, 2 aluminum cables, 2 circuit boards and 1 aluminum battery cell.  
  
![Basic Battery](https://raw.githubusercontent.com/northwesttrees-gaming/cctvcraft5/refs/heads/main/wiki/recipes/basic_battery_crafting.png)  

### Tags
| Item | Tag |
| --- | --- |
| [Aluminum Battery Cell](https://github.com/northwesttrees-gaming/cctvcraft5/wiki/Aluminum-Battery-Cell) | c:cells/aluminum_battery |
| [Aluminum Cable](https://github.com/northwesttrees-gaming/cctvcraft5/wiki/Aluminum-Cable) | c:cables/aluminum |
| [Aluminum Ingot](https://github.com/northwesttrees-gaming/cctvcraft5/wiki/Aluminum-Ingot) | c:ingots/aluminum |
| [Circuit Board](https://github.com/northwesttrees-gaming/cctvcraft5/wiki/Circuit-Board) | cctvcraft:resources/circuit_board |

# Uses
- None

# Changes
- ``CCTVCraft 5.0.0``
  - Added the Basic Battery block
  - Added the assets for the Basic Battery
  - Added support for the Basic Battery to send and receive energy based on the block rotation.
  - Added blockstates to the Basic Battery to display bars on the front of the block for how much energy is stored.