# Overview
This is a UI page for the [Simple Monitor](https://github.com/northwesttrees-gaming/CCTVCraft-5/wiki/Simple-Monitor)

As of 5.4 it is possible to view a camera and use many features in the app from event logging, permissions, members, and info screens for various information about the device. It's also still possible to view the camera from the monitor like in older versions. In this version it's possible to link up to 16 devices to the camera using a single utility panel.
  
Before 5.4 Simple Monitor had support for 4 cameras. It was also possible to remotely turn on and off the cameras as well as see the camera's current status. There are also two actions for the camera app.

## Camera App Setup
1. Craft and place a utility panel.
2. Add a upgrade chip to the tech slot for the utility panel next to the switch.
3. Turn on the utility panel.
4. Place your camera.
5. Turn the camera on.
6. Right-click the camera with the Camera USB.
7. Add the Cameras USB to the device slot in the ultility panel.
8. Right-click the Utility Panel with a Link USB then Right-click on the Monitor you wish to link the utility panel with.

Assuming the utility panel is on you will see the camera show up in the camera app. If not change the page until you see more buttons or confirm your utility panel is on.

## Page Buttons
- Position Information: Displays the dimension, position and block rotation.
- Distance Information: Displays the distance between the utility panel, monitor and camera.
- Permission Information: Displays the owner's display name, the owners online status, the devices permission, and the permission for the player viewing the device page.
- Device Logs: This displays devices logs that the owner has enabled under the logging app.
- Device Event Log Settings: This opens the page for device event logging, enable or disable event logging which shows under Device Logs info screen.
- Member Permission Settings: Add, remove and list member display names that can use this device.
- Change Privacy Settings: Enable/Disable Privacy, this blocks member access from using the camera when private.
- View Camera: Enters Camera view mode.
- Select Previous Device: Cycles the selected utility panel device slot backwards.
- Select Next Device: Cycles the selected utility panel device slot forwards.
- Toggle Switch: Turns on/off the camera from the monitor.
- Status Light: Shows the state the monitor is currently in.
- Distance Bar: Show how close the device is from the monitor lower bars are closer to the monitor.

## Device Event Log Settings
- Log Camera Viewing: When enabled, when a camera is viewed, a record is stored to the device.
- Log Camera Jamming: When enabled, when a camera is jammed using a jammer, a record is stored to the device.
- Log Permission Changes: When enabled, when the permission changes for the device, a record is stored to the device.
- Log State Changes: When enabled, when the camera turns on or off, a record is stored to the device.
- Log Member Changes: When enabled, when a member is added or removed, a record is stored to the device.

## Member Permission Settings
- Add Member: Adds the player display name from the input box to allow that member permission to the device.
- Remove Member: Removes the player display name from the input box to revoke that members permission to the device.
- List Members: Prints out a list of display names added to the device.
- Input Box: Case sensitive, used to type the display name of the member you wish to add or remove permission for the device.