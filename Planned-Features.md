# Devices
### Event Controller (Block)
- Devices can be linked to be triggered when an event happens.
- Cameras can trigger an event.
- Other devices can trigger an event.
- **Event Recorder** blocks can log events.
- **Remote Lever** can be triggered using events to hook into redstone devices.
- **Remote Button** can be triggered using events to hook into redstone devices.
- **Energy can be clamped using **Energy Switch** blocks which can disable energy flow.
- **Fluid can be clamped using **Fluid Valve** blocks which can disable the flow of fluid.
### Alarm Block (Block)
- A block that can play custom sounds
- Can be triggered through event controllers
- Use energy through plugs
- Can be configured
### Event Recorder (Block)
- Stores events to CDs
- CDs can be removed and read using computers
- CDs use a data-driven system similar to JSON using brackets.
### Drone Controller (Block)
- Allows the player to control drones.
- Can group up to 5 drones to follow main done.
- Requires energy cables to provide the block with a source of power.
- Uses GUI for easy configuration and control.
### Drone Charger (Block)
- Required block for drones.
- Requires energy cable hookups.
- Charge the drone when not in use.
- The drone will return to the location of this block to charge when out of energy.
- If the block is broken and the drone returns back the drone will drop as an item.
### Signal Disrupter
- Disrupts the signal for cameras an drones.
- Can whitelist a frequency.
- Can be triggered through monitors.
- Can be triggered through redstone.
- Can be triggered through event controllers.
# Energy
### Basic Energy Switch (Block)
- Limits the flow of energy
- Can be triggered through event controllers
- Can be triggered through redstone
- Can be triggered through computer apps.
### Plugs (Block)
- Provides devices with a way to use energy remotely.
- Good for small devices such as monitors, electronics etc.
- Limited reach supports up to 5 blocks away or an 11x11x11 area from the block.
- Can be hooked up using a wiring tool
# Fluid
### Fluid Valve
- Limits the flow of fluid.
- Can be triggered through event controllers
- Can be triggered through redstone
- Can be triggered through computer apps.
# Redstone
### Remote Lever
- Can trigger redstone remotely using event controller block.
- Can be triggered through the monitor block app.
- Provides a redstone signal
- When triggered the state will switch to the opposite state and hold the position.
### Remote Button
- Can trigger redstone remotely using event controller block.
- Can be triggered through the monitor block app.
- Provides a redstone signal
- When triggered the state will turn on and then turn off again.
- The time at which the block stays on can be configured.
# Tools
### Wiring Tool (Item)
- Can hook up blocks that require energy to plug blocks through right-click events.
# Entities
### Drones
- Drones can be controlled through a drone controller block.
- Drones require energy.
- Drones return back to an assigned Drone Charger block when they run out of energy.
- Drones can be upgraded to have abilities such as combat, mining, building, and more.
- Drones can be dyed to change their base color.
- Drones can be disrupted which will cut the signal to the player viewing the drone.
- Can be given a frequency