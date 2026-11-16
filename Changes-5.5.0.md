# #️⃣ Build Information
- Update Name: ``The Drone Update``
- CCTVCraft Version: ``5.5.X``
- API Version: ``NeoForge (26.1.2)``
- Minecraft Version: ``26.1.2``
- MCreator Version: ``2026.2``

# 📌 Changes
## CCTVCraft 5.5.0
- More coming soon, stay tuned!
### API and Development
- Changed MCreator version to 2026.2
- Ported to NeoForge 26.1.2
- Ran some tests to ensure stability.
### Blocks
- Blocks are now added to some related vanilla creative tabs.
- NPCs now spawn when players view cameras at monitors.
- NPCs use the same armor and will work with modded armor.
- NPCs health, max health, oxygen, armor, burn time, is all stored.
- If the NPC dies, the player will exit camera view and die, respawning at their spawn location.
### Commands
- Added a cctvcraft command to hide or show help for controls.
### Entities
- Added the drone entity.
- Drones can be dyed.
- Drones drop the drone item related to their dyed color.
### Items
- Items are now added to some related vanilla creative tabs.
- Added a blade for drone crafting, and blade crafting recipe.
- Added Drone items which can spawn drones and drone crafting recipes.
- Added drone drills and drone drill crafting recipes.
### Overlays
- Added Camera view control help overlay.
### Script
- Added Java code snippets to get the user keybind for control help.
### Variables
- The camera view variable has since been swapped to a string variable.
- Made a converter to swap to the new variable system.
### Fixes
- Fixed issue after porting to Secure doors due to blockstate check changes in newer version.
- Fixed issue where players could move when lockpicking on newer version.