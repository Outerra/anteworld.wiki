You can find more about interactive elements in [Vehicle Interactive elements setup (Vehicle IK)](https://github.com/Outerra/anteworld/wiki/Vehicle-IK:-Interactive-elements) .

**Interactive elements** can have predefined values, which define their behaviour, so they can be used as **button, slider, knob, lever** or **stick**.

You can find these values in **"Entity properties"** in section **"Bone attributes"**.

### In script
For using the elements with predefined values in script, you can use following **action handlers**:

* **register_handler("action", function)** - this handler works with predefined parameters. 
* **register_axis("action", {}, function)** - when this handler has no **"options"** properties (just empty braces), it works the same as **register_handler()**, but you can also overwrite predefined properties by defining them here.

**Examples:**
```cpp
this.register_handler("train/controls/cabin", function(v) { }          // works with predefined values
this.register_axis("train/controls/cabin", {vel: 10}, function(v) { )  // also works with predefined values, except "vel", which is set to 10
```
**Note:** be careful, when defining positions parameters, as it may significantly change the element functionality. For more info see [Control elements](https://github.com/Outerra/anteworld/wiki/Input-system) . 

For **"Action"** is normally used format **"cfg_file_name/group_name/action_name "**, which works with interactive element only when the action is already predefined (e.g. when an button with defined action **"train/controls/cabin"** is pressed, action handlers in out examples would be called).

In case, that the interactive element does not have an action, then automatic generated name format **"knob_action_[name of bone]"** is used.
```cpp
this.register_handler("knob_action_CabinLight", function(v) { }
```
