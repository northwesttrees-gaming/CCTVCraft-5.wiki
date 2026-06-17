> [!IMPORTANT]
> This page is for a upcoming version of the mod.

> [!WARNING]
> ### The change!
> Camera USBs and Link USBs will migrate to a relative position system to support structures.
> ### Possible issues:
> This will most likely require pinlocks and cameras to have their data re-added to the USB item for older saves.
> ### Why this change?
> It will be possible to make structures with linked security systems opening doors up to structures in the future.

# #️⃣ Build Information
- Update Name: ``Sound The Alarm Update``
- CCTVCraft Version: ``5.4.X``
- API Version: ``NeoForge (1.21.8)``
- Minecraft Version: ``1.21.8``
- MCreator Version: ``2025.3``

# 📌 Changes
## CCTVCraft 5.4.0
### Blocks
- Added Alarm, CD Player, and Utility Panel blocks.
- Camera and copper jammer block states have been reworked.
- Cameras now display a yellow light when they are jammed.
- Utility Panels supports Link USB and Camera USB items.
- Utility Panels can support up to 16 USB items.
- Utility Panels now use upgrades to control how many slots for USBs.
### Items
- Added class C, B, A, and S upgrade chips.
- Added Document, Music, and Empty Discs.
- Camera USB now can be placed in utility panels.
- Link USB now supports alarms and utility panels.
- Upgrade chips are use to unlock more feature for devices.
### Sounds
- Added industrial, sci-fi, and siren alarm sounds.
### UI
- Added support for music editor app for the monitor from DiscsNTunes addon mod.
- Added support for colored monitor frames around the ui.
- Updated the size of the ui for the monitor.
- Updated the monitors desktop, camera and drive screens.
- Updated several icons and buttons for the monitor ui.
- The camera app now has support for camera information including camera dimension, camera position, and the direction the camera is facing.
- The camera app now has support for camera distance using the Taxicab system between different devices.
- The camera app can now select cameras from the utility panel.
# Backend
- Permission system now also stores the owners display name. Will require the device to be re-placed to update variables.