Extended controls allow vehicles and aircraft to bind to any input actions they want to handle, while the user can configure multiple custom keyboard and joystick bindings to the actions.

As an example, a vehicle script can contain the following piece of code in it's **init_chassis** function to indicate it handles a certain action:
```c
this.register_event("vehicle/lights/cabin", function() { this.light_toggle_mask(0x1f); });
```    
Whereas the user has the **"vehicle/lights/cabin"** action bound to **shift+L** on the keyboard and also to a button on a joystick or even to an event coming from an external plugin handling a custom cockpit.

Input actions are defined in **iomap/*.cfg** files. There are separate files for different categories (**air.cfg**, **vehicle.cfg**, **train.cfg** etc.). Each configuration file contains several functional groups, for example **air/controls** or **air/engines**. Groups then contain related actions with input bindings.

Action names used are in the form **"file/group/action"** 
* **file** - refers to the config file name (without .cfg)
* **group** - name of the group, which contains the desired action
* **action** - action name.


Action handlers
===============

**Action handlers** can be of two types: **events** and **values**. 

* **event handlers** - invoked once, on key or button press, for example a fire action would typically be an event.

* **value handlers** - invoked continuously, while the tracked value changes (by **default in -1..1 range**). Additionally, it can define parameters that influence the changes in the value, such as velocity, minimum value, maximum value etc.

If a joystick axis is bound to an action, its value (in range **-1..1** or in given **minval...maxval** range) can be taken directly as the action value. For keyboard control it's possible to bind one or several keys that will control the value, and the mode (a part of the binding) determines what type of operation is performed by the button.

For example, a single button assigned to an action binding can toggle the target value between **min/max** (normally **-1/1**, but script can specify custom bounds, like the often used **0/1**), or pressing the button, may set the target value to **1**, and after releasing, it will fall back to **0**.

To register an **event handler**, script can call the following methods:
```cpp
this.register_event("air/controls/eject", function() {...});
this.register_button("air/controls/eject", function() {...});
```   
 
To register a **value handler**, the following method can be used:
```cpp
this.register_axis("air/heli/collective", ramp, function(v,dt) {...});
```

**Note: register_button** is just a helper function that internally calls **register_event** with the right options that make the action behaving like a button (registers event on button press and also on release).

## Action handler parameters

**Action handlers declarations:**
 
```cpp
register_event(name, handler, group, channels);
register_button(name, handler, group, channels);
register_axis(name, ramp, handler, defval, group);
```

### Parameters 
| parameter | description | default |  
|----------|-------------|---------|
| **name** | action name, e.g. **"vehicle/lights/main"**, meaning action from **vehicle.cfg**, group **"lights"**, action **"main"** |  |
| **handler** | function, that will be invoked on event or value change |  |
| **group** | event group ID, in case you want to enable/disable groups of actions, for example on seat change | 0 |
| **defval** | default value for axis/switch |  |
| **channels** | number of extra channels supported by the handler | 0 |
| **ramp** | optional parameters, that influence the changes in the value (only in value handlers, such as register_axis) |  |
    
### ramp parameters

**ramp** parameters largely determine, how the action value should behave when controlled by keyboard or buttons

| type | parameter | description |
|------|----------|-------------|
| float | **minval** | minimum value to clamp to, should be >= -1 for compatibility with joystick |
| float | **maxval** | maximum value to clamp to, should be <= +1 for compatibility with joystick |
| float | **center** (JS) <br> **cenvel** (C++) | centering speed per second (the speed of returning to default value after button release), 0 for no centering |
| float | **vel** | max rate of value change (saturated) per second during key press |
| float | **acc** | max rate of initial velocity change per second during key press (controls the key press response swiftness) |
| uint8 | **positions** | number of positions between minval and maxval |
| uint8 | **channels** (JS) <br> **extra_channels**( C++) | number of extra channels supported by the handler ( max 7 ) |

The **vel** and **center** values can be negative, in that case, the actual speed is multiplied by **-e^(-kmh/steering_threshold)**. This can be used for steering, with centering going slower at slower vehicle speeds, and to slow down steering speed at higher vehicle speeds.

## handler

The function provided to action handler, is invoked whenever given event occurs or the tracked value changes as the result of the button state. 

This function has **3 parameters**: 
* **v** - action value itself, a floating point for values or an integer in case of events
* **dt** - elapsed time in seconds since the last frame (delta time) 
* **ch** - channel ID, which is useful for actions that can address multiple channels, for example, the **air/engines/on** action could specify the engine number, provided the aircraft supports multiple engines and the user has key bindings for it. Channel **ID 0** should be interpreted as **"all channels"**, so that it remains compatible with single channel bindings.

Binding modes
========================

Each keyboard controlled value can have assigned several key bindings, which control, what happens with the tracked action value. For example, one button can increase the value when pressed, while another decreases it. Yet another button may be setting the value to zero/center, or there could be a button that toggles between **-1/1** (or between **0/1** or **0/-1** , which is useful for turn signals).
Buttons may also be set up to increment or decrement the value in positions, specified in **"ramp"** parameters.

All modes may be used at once, and it's also possible to have multiple keys/buttons assigned with the same mode.

Here's a list of existing modes for buttons:

    code    description                 aliases                                 LSB event code
    ==========================================================================================
    +           target to +1            (empty) plus positive 1 on up right         0x00
    -           target to -1            invert minus negative down left             0x02
    0           reset/center            reset center off                            0x01
    ++          increment               inc                                         0x10
    --          decrement               dec                                         0x12
    toggle      toggle min/max                                                      0x04
    toggle+     toggle 0/max                                                        0x05
    toggle-     toggle min/0                                                        0x07
    combo       combo mode (ctrl|shift)                                             0x08

**Note:** these binding modes always set the desired (target) value, not the current action value. How fast the value changes to reach the target depends on the options set in the script when the action handler was registered.


