Extended controls allow vehicles and aircraft to bind to any input actions they want to handle, while the user can configure multiple custom keyboard and joystick bindings to the actions.

As an example, a vehicle script can contain the following piece of code in it's **init_chassis()** section to indicate it handles a certain action:
```c
this.register_event("vehicle/lights/cabin", function() { this.light_toggle_mask(0x1f); });
```    
Whereas the user has the **"vehicle/lights/cabin"** action bound to **shift+L** on the keyboard and also to a button on a joystick or even to an event coming from an external plugin handling a custom cockpit.

Input actions are defined in **iomap/*.cfg** files. There are separate files for different categories (**air.cfg**, **vehicle.cfg**, **train.cfg** etc.). Each configuration file contains several functional groups, for example **air/controls** or **air/engines**. Groups then contain related actions with input bindings.

Action names used from the script are in the form **"file/group/action"**, where file refers to the config file name (without .cfg), and group and action to the group and action names within it.


Action handlers
===============

**Action handlers** can be of two types: **events** and **values**. Events are invoked on key or button press, for example a fire action would typically be an event.

**Value handlers** are receiving a tracked value which is by **default in -1..1 range**. If user has the action bound to a joystick axis, the handler will receive the axis position. If it's bound to keyboard or joystick buttons, the value is tracked internally depending on the binding modes and the handler configuration, as described later.

Script decides if it wants to bind an event or a value handler to an action.


Key/button action handling
==========================

If a joystick axis is bound to an action, its value (in range **-1..1** or in given **minval...maxval** range) can be taken directly as the action value. For keyboard control it's possible to bind one or several keys that will control the value, and the mode (a part of the binding) determines what type of operation is performed by the button.

For example, a single button assigned to an action binding can toggle the target value between **min/max** (normally **-1/1**, but script can specify custom bounds, like the often used **0/1**), or pressing the button, may set the target value to **1**, and after releasing, it will fall back to **0**.

To register an **event handler**, vehicle script can call the following methods:
```c
this.register_event("air/controls/eject", function() {...});
this.register_button("air/controls/eject", function() {...});
```    
To register a **value handler**, the following method can be used:
```c
this.register_axis("air/heli/collective", options, function(v,dt) {...}, ...);
```
**Note: register_button** is just a helper function that internally calls **register_event** with the right options that make the action behaving like a button (registers event on button press and also on release).

The function provided as the last argument is the **action handler**, which is invoked whenever given event occurs or the tracked value changes as the result of the button state. This function has **3 parameters**: 
* **v** - action value itself, a floating point for values or an integer in case of events
* **dt** - elapsed time in seconds since the last frame (delta time) 
* **ch** - channel ID, which is useful for actions that can address multiple channels, for example, the **air/engines/on** action could specify the engine number, provided the aircraft supports multiple engines and the user has key bindings for it. Channel **ID 0** should be interpreted as **"all channels"**, so that it remains compatible with single channel bindings.
```c
register_event(action, handler, group=0, channels=0);
register_button(action, handler, group=0, channels=0);
register_axis(action, options, handler, defval=0, group=0);
```
* **action**   - action name, e.g. **"vehicle/lights/main"**, meaning action from **vehicle.cfg**, group **"lights"**, action **"main"**
* **handler**  - a **function(v,dt,ch)**, that will be invoked on value change or event
* **group**    - event group ID, in case you want to enable/disable groups of actions on seat change
* **defval**   - default value for axis/switch
* **channels** - number of extra channels supported by the handler
    
**Options** object has the following optional properties:
* **vel**       - max rate of value change (saturated) per second during key press
* **acc**       - max rate of initial velocity change per second during key press
* **center**    - centering speed per second (speed after releasing the button), 0 for no centering
* **minval**    - minimum value to clamp to, should be >= -1 for compatibility with joystick
* **maxval**    - maximum value to clamp to, should be <= +1 for compatibility with joystick
* **positions** - number of positions between minval and maxval
* **channels**  - number of extra channels supported by the handler, max 7

The **vel** and **center** values define how fast the axis value changes on key press and release. The **acc** value controls the key press response swiftness. The **minval/maxval** define the desired value range, it's often desired to have a **0..1** range instead of the default **-1..1** range.
The number of positions determines, how many positions there are for key binding modes that increment/decrement the value (for example flaps control).

**Options** largely determine how the script wants the action value to behave when controlled by keyboard or buttons: how fast the value changes, if it holds once the button is released or falls back to zero etc.

The **vel** and **center** values can be negative, in which case the actual speed is multiplied by **-e^(-kmh/steering_threshold)**. This can be used for steering, with centering going slower at slower vehicle speeds, and to slow down steering speed at higher vehicle speeds.

However, what types of buttons are used for controlling the value is user choice.


Key/button binding modes
========================

Each keyboard controlled value can have assigned several key bindings, which control, what happens with the tracked action value. For example, one button can increase the value when pressed, while another decreases it. Yet another button may be setting the value to zero/center, or there could be a button that toggles between **-1/1** (or between **0/1** or **0/-1** usable for example for turn signals).
Buttons may also be set up to increment or decrement the value in positions specified in action handler option.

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


