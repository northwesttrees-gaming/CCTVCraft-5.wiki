# Overview
The Iron Pinlock is a block used to lock or unlock compatible blocks in CCTVCraft. It works with any block that supports the locking feature, including the Secure Safe, Secure Door, and Secure Hatch. By connecting an Iron Pinlock to these blocks, players can control access, enhancing security within their builds.

## Breaking
An Iron Pinlock can only be broken using a stone pickaxe or a stronger tool. When destroyed, it will drop itself, allowing it to be picked up and placed again elsewhere.

## Placement
It can be placed on any block face, though it looks better on walls. It supports north, east, south and west rotations.

## Animations
When a button is pressed in the GUI, the corresponding button on the block will animate simultaneously. This visual feedback reflects the exact button being pressed.

> [!NOTE]
> Other players observing the Iron Pinlock in use may be able to see which buttons are pressed and in what sequence, potentially revealing the passcode.

## Bypassing
When a block is locked, players can attempt to bypass its security using lockpicks. Successfully picking the player is granted temporary access to the block. For more details, see the Lockpicks page. The lockpicks item is consumed on use.

If the pincode is known, the player can also enter it to bypass the pinlock. However, without knowing the correct code, this method is typically more difficult than using lockpicks.

## Linking
Using a Link USB on a device, then on a pinlock, will share the device’s information with the pinlock. Each pinlock supports only one link at a time, but the linked device can connect to multiple pinlocks.

This design allows for setups with multiple pinlocks controlling the same device, enabling features such as locking from both sides of a wall or providing remote access.

## Pincodes
A pincode is a 4-digit number stored in the pinlock as a NeoForge NBT variable. When the Enter button is pressed, the pinlock compares the entered code to its stored pincode. If they match, the block’s state is toggled (locked ↔ unlocked).

The owner of the block can change the pincode by first entering 0000, then entering the desired new code. By default, all pinlocks use the pincode 5555.

# Recipes
## Crafting
![Iron Pinlock](https://raw.githubusercontent.com/northwesttrees-gaming/cctvcraft5/refs/heads/main/wiki/recipes/crafting/iron_pinlock.png)
### Required Resource
``Iron Pinlock``:
- ``x6`` Iron Ingots
- ``x1`` [Display](https://github.com/northwesttrees-gaming/cctvcraft5/wiki/Display)
- ``x1`` [Circuit Board](https://github.com/northwesttrees-gaming/cctvcraft5/wiki/Circuit-Board)
- ``x1`` Stone Button

``Full Breakdown``:
- ``x9`` Iron Ingots
- ``x4`` Nether Quartz
- ``x2`` Copper Ingots
- ``x2`` Glowstone Dust
- ``x2`` Green Dye
- ``x2`` Iron Nuggets
- ``x1`` Glass Pane
- ``x1`` Stone

### Recipe Tags
| Item | Namespace | Tag |
| --- | --- | --- |
| Button | cctvcraft | components/button |
| Circuit Board | cctvcraft | components/circuit_board |
| Display | cctvcraft | components/display |
| Iron Ingots | c | ingots/iron |

# Uses
- [Link USB](https://github.com/northwesttrees-gaming/cctvcraft5/wiki/Link-USB)
- [Lockpicks](https://github.com/northwesttrees-gaming/cctvcraft5/wiki/Lockpicks)
- [Permission USB](https://github.com/northwesttrees-gaming/cctvcraft5/wiki/Permission-USB)
- [Secure Door](https://github.com/northwesttrees-gaming/cctvcraft5/wiki/Secure-Door)
- [Secure Hatch](https://github.com/northwesttrees-gaming/cctvcraft5/wiki/Secure-Hatch)
- [Secure Safe](https://github.com/northwesttrees-gaming/cctvcraft5/wiki/Secure-Safe)

# Videos
| [![Tutorial Video](https://raw.githubusercontent.com/northwesttrees-gaming/cctvcraft5/refs/heads/main/wiki/pages/videos/thumbnial_cctvcraft_5_1_0_video_1.jpg)](https://youtu.be/oNQurrmD8NI) |
| --- |
| CCTVCraft 5.1.0 - Update Video - Part 1 |

# Changes
- ``5.1.0``
  - Added block animations for each button.
  - Added custom textures and model
  - Added block
  - Added crafting recipe.
  - Added support for secure door, secure hatch and secure safe blocks.
  - Added block ownership and members support.