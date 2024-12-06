> [!WARNING]
> This page is still being worked on and is subject to change.

# Camera Chips Overview
Camera Chips are special technological items used to upgrade camera perks in CCTVCraft 5. To utilize them:

1. Craft a Camera Chip: The base item needed for all upgrades.
2. Program the Chip: Use a Chip Station to assign a specific ability to the chip.

Only one type of chip can be used at a time, making these upgrades a strategic choice in gameplay.

# Formatting and Durability
Camera Chips, like all tech chips, experience wear during formatting at the Chip Station.

- Durability: The chip has a "wear" NBT variable that starts at 5. After 6 cycles of formatting or writing, the chip breaks.

# Chip Types
Camera Chips come in six unique types, each with advanced mechanics. The type is controlled by a "type" NBT variable, ranging from 1 to 6, which also determines the chip's texture.

### 1. Rotation Chip
- Function: Enables camera rotation along Yaw and Pitch, allowing cameras to look left, right, up, and down.
- Default Behavior: Cameras initially face their block direction (North, East, South, or West).
- Effect: When the player rotates the view, the camera entity replicates the player's perspective, visible to other players.

### 2. Vision Chip
- Function: Grants Night Vision to the spectator viewing the camera.
- Use Case: Ideal for low-light conditions, such as underwater or nighttime viewing.

### 3. Proximity Chip
- Function: Detects entities near the camera and sends data to a Camera Recorder block.
- Recorder Features: The recorder logs proximity events and can back up data to CD disks for review.

### 4. Wireless Chip
- Function: Allows remote viewing of cameras via a Wireless Remote.
- Setup:
  1. Right-click the remote on a camera to link it.
  2. The camera can then be viewed from the same dimension by right-clicking the remote.

### 5. Efficiency Chip
- Function: Reduces camera energy consumption.
- Improvement: Lowers energy use from 5 energy points per tick (100/sec) to 1 energy point per tick (20/sec).
- Use Case: Essential for large bases with multiple cameras or high energy demands.

### 6. Dimension Chip
- Function: Enables cross-dimensional camera viewing.
- Compatibility: Works across both vanilla and modded dimensions.

### 7. No Chip
- Default State: Newly crafted or formatted chips have no assigned ability. They remain a blank slate until programmed.

# NBT Data
| NBT type | NBT name | NBT values | Modding |
| --- | --- | --- | --- |
| Number | cctvcraftWear | 0~5 | 1 or higher | 
| Number | cctvcraftType | 0, 1, 2, 3, 4, 5, 6 | Optional |
| String | cctvcraftUpgrades | A, B, C, D, E, F | One or more |

### Wear
cctvcraftWear is a built-in damage system that applies damage to the item when a write button is pressed in the Chip Station. The value by default is 5 though modding can make the value last longer by increasing the number for custom items. This value is also required.

### Type
cctvcraftType is used to control the item state texture for the icon of the type of upgrade, the value for this ranges from 0 to 6. Modded items do not require this NBT value.

### Upgrades
cctvcraftUpgrades is a built-in system that controls the type of upgrades the chip has applied. The string requires at least one capital letter of A, B, C, D, E, or F. Though cctvcraft only applies 1 letter at a time it's possible to apply more than one through modding.

| Upgrade letter | Upgrade type |
| --- | --- |
| A | Rotation |
| B | Vision |
| C | Proximity |
| D | Wireless |
| E | Efficiency |
| F | Dimension |
| empty | None |