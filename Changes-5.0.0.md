# #️⃣ Build Information
- Update Name: ``Your On Camera Update``
- CCTVCraft Version: ``5.0.0``
- API Version: ``Minecraft Forge (1.20.1)``
- Minecraft Version: ``1.20.1``
- MCreator Version: ``2024.4``

# 📌 Changes
## CCTVCraft 5.0.0
### Blocks
- Added camera block called Simple Wall Camera
- Simple Wall Cameras can be dyed.
- Simple Wall Cameras can be toggled on/off
- Simple Wall Cameras use permissions.
- Added Simple Monitor
- Simple Monitor has its UI.
- Simple Monitor has a Camera and a drive app.
- The Simple Monitor can be dyed.
- The Simple Monitor can be toggled on and off.
- The Simple Monitor requires a keyboard to be added.
- Added Copper Jammer
- Copper Jammers disrupt camera connections to Monitors
- Copper Jammers will oxidize over time.
- Using an Axe on a weathered, exposed or oxidized copper jammer will repair it.
- Copper Jammers have a radius of 64 blocks.
- Exposed Copper Jammers have a radius of 32 blocks.
- Weathered Copper Jammers have a radius of 16 blocks.
- Oxidized copper Jammers do not disrupt cameras.
- Copper Jammers can be toggled on and off.

### Resources
- Added a keyboard item.
- Added an EMP Component for jammer recipes.
- Added a Circuit Board for several recipes.
- Added a Lens for camera recipes.
- Added a Display for monitor recipes.

### Tools
- Added a new tool called Camera USB
- Camera USBs store Camera data by right-clicking on the camera when it's in the on state.
- Camera USBs can be used in the Monitor Drive App.
- Monitor Camera Apps use the Camera USB data to link cameras to the monitor.
- Added a new tool called Permission USB
- The permission USB works on some blocks to allow other players permission to use the block.
- Permission USBs have support for adding and removing permissions after a block is placed.

### Key Binds
- Added Camera key binds for rotating cameras left and right.
- Added camera key bind for exiting camera view mode.

### Commands
- Added the cctvcraft command.
- Added the members command for managing default permissions.
- Added members list command to check for block and the default members list.
- Added members add, remove and clear for default member lists.
- Added Wiki command to quickly open the official GitHub Wiki site.

### NOTES
- CCTVCraft 5.x is its standalone mod and is not the same as CCTVCraft 4.x
- CCTVCraft 4.x is now discontinued from development due to Game changes that broke several features in Minecraft 1.20.x
- We suggest making a new world to use CCTVCraft 5.x when migrating from CCTVCraft 4.x
- Version 5.0.0 will be the only supported version for Minecraft Forge. We will be porting to NeoForge in the next update!

## CCTVCraft 5.0.1
### Fixes
- Fixed a message that spammed the console/logs when a player views the camera.