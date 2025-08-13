# Overview
Secure Hatches function similarly to trapdoors but are much larger in size. They span four blocks horizontally and feature built-in stairs within their multi-block structure. This design allows seamless traversal between the hatch and connected stair blocks, making movement smoother and more accessible.

## Permissions
When a block is placed, the placing player becomes its owner. The owner can configure permissions, but when the block is unlocked, its functionality is accessible to anyone.

Once the block is locked, it remains inaccessible — even to the owner — until it is either unlocked or bypassed using Lockpicks.

## Breaking
Only the owner of a block can break it. The required tool depends on the block’s material:
- Wooden blocks – Require a stone axe or better.
- Metal blocks – Require a stone pickaxe or better.

When broken, the block will drop itself, allowing it to be collected and placed again.

## Placement
Secure Hatches are placed away from the player, in the direction the player is facing. Similar to doors, they can be placed with the hinge on the left or right, depending on whether the player is looking more to the left or right at the time of placement.

When placed, the stair block portion of the hatch is positioned first, facing the same direction as the player. If any blocks in the placement area are not part of the replaceable tag, the hatch will not be placed. This prevents both block griefing and accidental removal of non-replaceable blocks.

## Rotations
Secure Hatches support both left and right hinges, as well as open and closed states. The hinge placement is determined by the player’s facing direction and look angle when placing the hatch:
- Facing north and looking slightly east → Right hinge placement.
- Facing north and looking slightly west → Left hinge placement.

This system ensures hinge orientation aligns naturally with the player’s placement intent.

## Redstone
Secure Hatches do not support redstone interaction. This is an intentional design choice to prevent players from using redstone mechanisms to bypass the hatch's security.

## Link USB
Right-clicking a Secure Hatch with a Link USB stores the hatch's dimension, position, and name on the USB. This USB can then be used on a Pinlock to establish a link between the two.

Once linked, entering the correct pincode on the pinlock will toggle the hatch's lock state between locked and unlocked.

## Permission USB
After a block has been placed, its permissions can be modified using a Permission USB. This tool allows the owner to add or remove members from the block’s members list.

## Oxidation
The copper variant of the Secure Hatch follows custom oxidation mechanics, gradually changing appearance over time. It supports:
- Scraping – Removes oxidation and wax.
- Waxing – Prevents further oxidation until scraped.

# Recipes
## Crafting
![Secure Hatch](https://raw.githubusercontent.com/northwesttrees-gaming/cctvcraft5/refs/heads/main/wiki/recipes/crafting/secure_hatch.png)
### Required Resource
``Iron Pinlock``:
- ``x5`` Hatch material (see below)
- ``x1`` [Circuit Board](https://github.com/northwesttrees-gaming/cctvcraft5/wiki/Circuit-Board)

``Full Breakdown``:
- ``x5`` Hatch material (see below)
- ``x2`` Copper Ingots
- ``x2`` Green Dye
- ``x2`` Iron Ingots
- ``x1`` Glass Pane
- ``x1`` Nether Quartz
- ``x1`` Redstone Dust

``Door materials``:
- Acacia Planks
- Bamboo Planks
- Birch Planks
- Cherry Planks
- Copper Ingots
- Crimson Planks
- Dark Oak Planks
- Iron Ingots
- Jungle Planks
- Mangrove Planks
- Oak Planks
- Spruce Planks
- Warped Planks

### Recipe Tags
| Item | Namespace | Tag |
| --- | --- | --- |
| Circuit Board | cctvcraft | components/circuit_board |
| Acacia Planks | c | planks/acacia |
| Bamboo Planks | c | planks/bamboo |
| Birch Planks | c | planks/birch |
| Cherry Planks | c | planks/cherry |
| Copper Ingots | c | ingots/copper |
| Crimson Planks | c | planks/crimson |
| Dark Oak Planks | c | planks/dark_oak |
| Iron Ingots | c | ingots/iron |
| Jungle Planks | c | planks/jungle |
| Mangrove Planks | c | planks/mangrove |
| Oak Planks | c | planks/oak |
| Spruce Planks | c | planks/spruce |
| Warped Planks | c | planks/warped |

# Uses
- [Iron Pinlock](https://github.com/northwesttrees-gaming/cctvcraft5/wiki/Iron-Pinlock)
- [Link USB](https://github.com/northwesttrees-gaming/cctvcraft5/wiki/Link-USB)
- [Lockpicks](https://github.com/northwesttrees-gaming/cctvcraft5/wiki/Lockpicks)
- [Permission USB](https://github.com/northwesttrees-gaming/cctvcraft5/wiki/Permission-USB)

# Videos
| [![Tutorial Video](https://raw.githubusercontent.com/northwesttrees-gaming/cctvcraft5/refs/heads/main/wiki/pages/videos/thumbnial_cctvcraft_5_1_0_video_3.jpg)](https://youtu.be/20dAzg6g6V4) |
| --- |
| CCTVCraft 5.1.0 - Update Video - Part 3 |

# Changes
- ``5.1.0``
  - Added custom models and locked sounds.
  - Added blocks.
  - Added crafting recipes.
  - Added support for pinlocks, permission USB, link USB, and lockpicks.
  - Added picking support.
  - Added block ownership and members support.