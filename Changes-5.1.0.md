> [!NOTE]
> # 🚧 Work In Progress!
> Things will be subject to change on this page!

# #️⃣ Build Information
- CCTVCraft Version: ``5.1.X``
- API Version: ``NeoForge (1.21.1)``
- Minecraft Version: ``1.21.1``
- MCreator Version: ``2025.2``

# 📌 Changes
## CCTVCraft 5.1.0
### API and Development
- Ported to NeoForge 1.21.1
- Ported to MCreator 2025.2
### Assets
- Renamed some monitor ui textures.
### Blocks
- Mod Copper block types now oxidize using a more complex system.
- Added a new block called Iron Pinlock.
- Added new secure doors, hatches and safes.
- Copper Jamers now uses the new oxidization mechanics.
- Secure blocks that are copper oxidize over time.
- Secure blocks that are copper can be waxed and scraped.
- Pinlock buttons play animations when the buttons in the UI are pressed.
- Pinlocks have a default pin code of 5555.
- The owner of the block can change the Pinlock pin codes. 
- To change the PIN code type 0000, then type the new PIN code.
### Items
- Added a new item called Link USB.
- Added a new item called Lockpicks.
- Link USBs are used to pass data between blocks.
### UI
- Removed the Permission USB UI remove members checkbox.
- Added Iron Pinlock UI
- Added an add button to the Permission USB UI.
- Added a remove button to the Permission USB UI.
- Added a clear button to the Permission USB UI.
- Added an overlay for lockpicking mechanics.
- Permission USB buttons will not show for non-block owners.
- Permission USB will now only open for the owner of the block.
### Advancements
- Added 8 Advancements
### Game Rules
- Added game rule for dynamic pin drop speeds.
- Added game rule for lockpicking time in seconds.
- Added game rule for default pin drop speed.
### Crafting
- Recipes will now unlock when collecting critical components for crafting them.
### Mechanics
- Added lockpicking mechanics.
### Fixes
- Removed some print messages from testing the Permission USB GUI.
### Known Issues
- Porting from Forge to NeoForge will break NBT variables. Blocks can be broken and placed to update them. Items require to be remade.
- Copper Jammers blocks may require breaking/placing to have some mechanics update.
- It's Possible to interact with blocks when lockpicking and some other UI screens through keybinds.