# Aircraft
Models imported as aircraft can be bound to a particular **JSBSim FDM** and given a script to handle the animation of their parts according to the corresponding **JSBSim properties**. The assignment is done in the model's **objdef** file by adding the following lines:
```js
"physics" : "jsbsim/c172r",
"script" : "c172.aircraft.js",
```
* **"physics"** - refers to the JSBSim configuration file, found in the program directory under the **jsbsim folder**. 
* **"script"** - refers to a custom javascript file in the model directory that will be handling model animations, sounds and binding of the inputs to the underlying **JSBSim model**.

**Note:** to **"script"** can also be assigned **c++ class**, instead of javascript file. In case of **c++ class**, you have to add class name with **@ as prefix** (for example **@vehicleclass**).

## Aircraft script
Aircraft script, referenced from **.objdef** file of a model, is used to define the link between the JSBSim model, 3D model and the input system.

The script should define two functions that are invoked internally: **initialize(reload)** and **update_frame(dt)**. **Initialize()** with **reload=false** is called before any other call to the script. It's expected that the script global variables are set up here. The **update_frame()** event is called each frame to handle the internal state of the model instance.

When these events are invoked, their this parameter is actually a reference to **Outerra's internal aircraft interface**, that provides several methods that can be invoked via **this.method()** call.

# Aircraft Interface
The aircraft interface defines the following methods and events:

Signature	| Description
---     | ---
**initialize()** | Invoked when the aircraft instance first loads
**update_frame(dt)** | Invoked each frame to handle the internal state of the object
**switch_seat**(int ***seat***) | Handle seat and camera switching. Returns false if given seat/camera id is not present
**get_geomob**(int ***id***) | Returns a geometry object that can be used to animate the model joints according to the current FDM state
**jsb()** | Returns the corresponding JSBSim object that can be used to get/set properties of JSBSim FDM
**sound()** | Returns the corresponding sound interface object
**set_fps_camera_pos**(float3 ***pos***) | Set the position of the first person camera in model space
**get_camera_mode()** | Returns current camera mode: -1 not bound, 0 FPS, 1 TPS, 2 TPS follow
**log**(string ***text***) | Print text message to outerra console. Recognizes "error:" and "warning:" prefixes
**add_spot_light**(float3 ***offset***, float3 ***dir***, LightParams ***light_params***, string ***joint***) | Define circular spotlight source. Should be called in initialize()
**add_point_light**(float3 ***offset***, LightParams ***light_params***, string ***joint***) | Define circular pointlight source. Should be called in initialize()
**light**(uint ***id***, bool ***on***) | Turn light on/off
**light_mask**(uint ***mask***, bool ***on***, uint ***base***) |	Toggle multiple lights identified by the bit mask on or off (base=0 - base light id to offset the mask from)
**light_color**(uint ***id***, float3 ***color***) | Set light color/intensity
**lights_off()** | All lights off
**solar_time()** | Returns {time, sun_coef} object time - solar time at vehicle location, in miliseconds sun_coef - sun position relative to horizon: 0 sun at horizon, 1 sun at zenith, -1 sun at anti-zenith

## Example Aircraft script
```js
let     Rotor_main_id,
        Rotor_tail_id;
 
// cockpit stuff
const PI        = 3.14159265358979323846;
const TWO_PI    = 6.28318530717958647692;
const DEG2RAD   = 180.0 / PI;
 
function initialize(reload)
{
    this.Geom = this.get_geomob(0); // get first geometry instance
    this.JSB  = this.jsb();         // get JSBSim interface
 
    Rotor_main_id = this.Geom.get_joint('rotor_main');
    Rotor_tail_id = this.Geom.get_joint('rotor_tail');
 
    this.set_fps_camera_pos(this.Geom.get_joint_local_pos(this.Geom.get_joint('camera_pilot')));
    this.activate_event_group("heli");
}
 
function deg2rad(angle_deg) { return (PI / 180.0) * angle_deg; }
 
function update_frame(dt) 
{
    let val;// = 300 * (1.0 / 60.0) * dt * TWO_PI;
 
    // main / tail rotor 
    val = this.JSB['propulsion/engine[0]/rotor-rpm'] * (1.0 / 60.0) * dt * TWO_PI;
    this.Geom.rotate_joint(Rotor_main_id, val, {x:0,y:0,z:1});
    this.Geom.rotate_joint(Rotor_tail_id, val * 4.525, {x:1,y:0,z:0});
}
```
