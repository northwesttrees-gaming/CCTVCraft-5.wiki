# Overview
The Simple Monitor is a block that has many uses. The block can be used to view cameras, though they support apps which CCTVCraft will expand on with updates. See below for what apps are supported right now.

## Keyboard
The monitor requires a [Keyboard](https://github.com/northwesttrees-gaming/cctvcraft5/wiki/Keyboard) to be added to the block. This will add mesh to the monitor, which looks like a Keyboard. This will then allow players to turn on the monitor once it has been added.

## Turning On/Off
To turn on the monitor, a keyboard must first be added to the monitor. Once added, right-clicking on the monitor will turn the monitor on. To turn the monitor off, it is possible to open the monitor UI and press the IO button on the task bar to turn off and close the monitor screen. It is also possible to press ESC while viewing the monitor screen to exit the monitor while leaving the monitor on.

## Permisions
Some apps require monitor and/or device permissions to use. One example is to add a camera; the camera must be owned by the same person, or the person must have permission to monitor the camera they are connecting to. Viewing a camera also requires permission for both the monitor and the camera. Permission can be for members or as owners and just requires the player to have access to the device.

## Breaking
Breaking a Simple Monitor without a keyboard will only drop the monitor. If the keyboard is attached, it will drop the keyboard as well as the monitor. Depending on the colour of the monitor, the correct monitor colour will be dropped for the block broken. It also requires a stone pickaxe or better to break the block. Breaking this block also takes some time to break, so it's recommended to have an Iron or better tool to break the block.

# Apps and Menus
There are a few apps and menus that make up the monitor. Main ones being Desktop, Drive and Camera apps. Many apps have an X button on the top right of the window, which can return the player to the desktop menu.

## Desktop
The desktop app allows you to select apps directly from the start-up screen without much hassle. It also has an IO button to turn off the monitor.

## Drive App
The drive app allows you to place a USB drive into the drive slot, which contains data. This data can then be used by another app, such as the Camera app, to use the data stored.

## Camera App
The Simple Monitor has support for 4 cameras. It is also possible to remotely turn on and off the cameras as well as see the camera's current status. There are also two actions for the camera app.

### Adding A Camera
1. To add a camera, the [Camera USB](https://github.com/northwesttrees-gaming/cctvcraft5/wiki/Camera-USB) must contain data about the camera.
2. The camera on the USB must be in the same dimensions as the monitor.
3. The Camera USB must be in the slot in the drive app.
4. Enable the add camera mode using the + button, which will outline the button.
5. Click the camera button A, B, C, or D to assign the camera to the slot.

### Removing A Camera
1. Select the remove camera mode using the - button, which will outline the button.
2. Select the camera button A, B, C or D to remove the camera from the slot.

### Turning On Cameras
It is also possible to turn on a camera once the camera is added. By default, the camera will be turned off once added. Using the switches under the lights, it is possible to toggle the camera on and off remotely as long as the camera is not jammed.

### Viewing The Camera
To view an added camera, ensure that the add and remove modes are not outlined; if one is outlined, press the button to disable the mode. Once done, to view the camera, click the camera button you wish to view. If the camera is jammed or off, the player will view the monitor's location. When the camera is in the on state, it's possible to view the camera that you saved. To exit the camera view mode you can press Q by default when viewing a camera to return to the monitor and camera app screen.

# Recipes
## Crafting
![Simple Monitor](https://raw.githubusercontent.com/northwesttrees-gaming/cctvcraft5/refs/heads/main/wiki/recipes/crafting/simple_monitor.png)
### Required Resource
``Simple Monitor``:
- ``x3`` Iron Nuggets
- ``x2`` Iron Ingot
- ``x1`` Redstone Dust
- ``x1`` [Display](https://github.com/northwesttrees-gaming/cctvcraft5/wiki/Display)

``Full Breakdown``:
- ``x5`` Iron Nuggets
- ``x3`` Nether Quartz
- ``x2`` Glowstone Dust
- ``x2`` Redstone Dust
- ``x3`` Iron Ingot

### Recipe Tags
| Item | Namespace | Tag |
| --- | --- | --- |
| Nether Quartz | c | gems/quartz |
| Glowstone Dust | c | dusts/glowstone |
| Redstone Dust | c | dusts/redstone |
| Iron Ingot | c | ingots/iron |
| Iron Nugget | c | nuggets/iron |

# Videos
| [![Tutorial Video](https://raw.githubusercontent.com/northwesttrees-gaming/cctvcraft5/refs/heads/main/wiki/pages/videos/thumbnial_cctvcraft_5_0_0_video_1.png)](https://youtu.be/jcb6ZIBcdEY) |
| --- |
| CCTVCraft 5.0.0 - Update Video - Part 1 |

# Changes
- ``5.0.0``
  - Added Simple Monitor
  - Simple Monitor has its UI.
  - Simple Monitor has a Camera and a drive app.
  - The Simple Monitor can be dyed.
  - The Simple Monitor can be toggled on and off.
  - The Simple Monitor requires a keyboard to be added.