# Aircraft
Models imported as aircraft can be bound to a particular **JSBSim FDM** and given a script to handle the animation of their parts according to the corresponding **JSBSim properties**. The assignment is done in the model's **objdef** file by adding the following lines:
```js
"physics" : "jsbsim/c172r",
"script" : "c172.aircraft.js",
```
* **"physics"** - refers to the JSBSim configuration file, found in the program directory under the **jsbsim folder**. 
* **"script"** - refers to a custom javascript file in the model directory that will be handling model animations, sounds and binding of the inputs to the underlying **JSBSim model**.

## Aircraft script
Aircraft script, referenced from **.objdef** file of a model, is used to define the link between the JSBSim model, 3D model and the input system.

The script should define two functions that are invoked internally: **initialize(reload)** and **update_frame(dt)**. **Initialize()** with **reload=false** is called before any other call to the script. It's expected that the script global variables are set up here. The **update_frame()** event is called each frame to handle the internal state of the model instance.

When these events are invoked, their this parameter is actually a reference to **Outerra's internal aircraft interface**, that provides several methods that can be invoked via **this.method()** call.

# Aircraft Interface
The aircraft interface defines the following methods and events:

| Type   | Name                       | Parameters                                                                                         | Parameter Description                                                                                                                      | Returns                              | Description                                               |
|--------|----------------------------|-----------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------|-----------------------------------------------------------|
| method | **get_objdef_params**      | - | - | **return:** objdef parameters       | Get the objdef parameters associated with the vehicle.    |
| method | **resolve_path**           | ot::path_rel_to **ref**<br>const coid::token& **path**<br>ifc_out coid::charstr& **dst**            | **ref**: The reference path<br>**path**: The relative path<br>**dst**: The resolved path | **return:** false on argument error | Resolve relative path. |
| method | **get_geomob**             | int **id** (default: 0) | **id**: Object ID | **return:** geomob object | Get geomob. |
| method | **get_objdef_info**        | ifc_out ot::pkginfo::obj& **info** | **info**: Object definition information | **return:** objdef information       | Get objdef information. |
| method | **get_objdef_param**       | const coid::token& **key**<br>const coid::token& **group** (default: coid::token()) | **key**: Key of the parameter<br>**group**: Group of the parameter | **return:** parameter value          | Get parameter from objdef. |
| method | **get_collision_group**    | ifc_out uint* **mask** | **mask**: Optional mask value | **return:** collision group          | Get the collision group. |
| method | **set_collision_group**    | uint **group**<br>uint **mask** | **group**: Collision group ID<br>**mask**: Collision mask | - | Set the collision group. |
| method | **fade**                   | const coid::token& **text** | **text**: Message to post to the fading log | - | Posts a message to the fading log. |
| method | **get_camera_mode**        | - | - | **return:** camera mode              | Get the camera mode. |
| method | **get_custom_data_value**  | - | - | **return:** custom data value        | Get the custom data value. |
| method | **heading_pitch_roll**     | - | - | **return:** float3                   | Get heading/pitch/roll angles of the object in radians. |
| method | **extra_force**            | const float3& **mpos**<br>const float3& **force**<br>bool **worldspace** (default: false) | **mpos**: Model-space position to act on<br>**force**: Model or world-space force vector<br>**worldspace**: True for world-space force vector | - | Add extra force to be applied to the object. 
| method | **extra_impulse**          | const float3& **mpos**<br>const float3& **impulse**<br>bool **worldspace** (default: false)          | **mpos**: Model-space position to act on<br>**impulse**: Model or world-space force impulse vector<br>**worldspace**: True for world-space force vector | -                                    | Apply extra force impulse (force * dt), one-time impulse, non-persistent. |
| method | **get_joint_id**           | const coid::token& **name** | **name**: Bone name | **return:**  joint/bone id or -1 if doesn't exist | Get joint/bone id for given bone name. |
| method | **get_mesh_id**            | const coid::token& **name**<br>uint8 **lod_group** (default: 0xff)<br>uint8 **mat_group** (default: 0xff) | **name**: Mesh name<br>**lod_group**: LOD group for given base name<br>**mat_group**: Material group for given base name | **return:** mesh id for given params or -1 if doesn't exist | Get mesh id for given params or -1 if doesn't exist. |
| method | **fire**                   | const float3& **pos**<br>const float3& **dir**<br>float **speed**<br>float **caliber**<br>const float3& **color**<br>uint **joint** (default: pkg::InvalidBoneId) | **pos**: Model-space launch position<br>**dir**: Model-space launch direction<br>**speed**: Firing velocity in m/s<br>**caliber**: Diameter of the ray [m]<br>**color**: Plasma color<br>**joint**: Bone id to attach to | - | Fire a colored plasma thing. |
| method | **explode_ground**         | const ot::ground_explosion& **ge** | **ge**: Explosion parameters | - | Explode ground at model position. |
| method | **elevation_test**         | const float3& **pos**<br>float **maxdist**<br>float **negdist** (default: -FLT_MIN)<br>uint **joint** (default: pkg::InvalidBoneId) | **pos**: Model-space position<br>**maxdist**: Max distance/height to check<br>**negdist**: Max negative distance to test<br>**joint**: Bone id to be relative to | **return:**  height above terrrain or >= maxdist if no hit, <= negdist if under terrain | Elevation test. |
| method | **elevation_test_ext**     | const float3& **pos**<br>float **maxdist**<br>float **negdist** (default: -FLT_MIN)<br>ifc_out ot::hitpoint* **hp** (default: 0)<br>ot::hit_flags **hpflags** (default: {.hit = true, .normal = true})<br>uint **joint** (default: pkg::InvalidBoneId) | **pos**: Model-space position<br>**maxdist**: Max distance/height to check<br>**negdist**: Max negative distance to test<br>**hp**: Hitpoint result<br>**hpflags**: Query flags<br>**joint**: Bone id to be relative to | **return:** height above terrrain or >= maxdist if no hit, <= negdist if under terrain | Elevation test with extended info.                           |
| method | **ray_test**               | const float3& **pos**<br>const float3& **dir**<br>float **maxdist**<br>float **negdist** (default: -FLT_MIN)<br>ifc_out ot::hitpoint* **hp** (default: 0)<br>ot::hit_flags **hpflags** (default: {.hit = true, .normal = true})<br>uint **joint** (default: pkg::InvalidBoneId) | **pos**: Model-space (or bone-space) position<br>**dir**: Model-space (or bone-space) ray direction<br>**maxdist**: Max distance/height to check<br>**negdist**: Max negative distance to test<br>**hp**: Hitpoint result<br>**hpflags**: Query flags<br>**joint**: Bone id to be relative to | **return:** intersection distance or >= maxdist if no hit, <= negdist if under terrain | Test if ray from model intersects with terrain. |
| method | **object_test**            | const float3& **pos**<br>const float3& **dir**<br>float **maxdist**<br>ifc_out ot::hitpoint* **hp** (default: 0)<br>ot::hit_flags **hpflags** (default: {.hit = true, .normal = true, .objects = true, .dynamic = true, .selftest = false})<br>uint **joint** (default: pkg::InvalidBoneId) | **pos**: Model-space (or bone-space) position<br>**dir**: Model-space (or bone-space) ray direction<br>**maxdist**: Max ray distance to check<br>**hp**: Hitpoint result<br>**hpflags**: Query flags<br>**joint**: Bone id to be relative to | **return:** object hit        | Test if ray from model hits an object.                       |
| method | **attach_object**          | const iref<ot::object>& **obj**<br>uint **joint_id**<br>const float3& **pos**<br>const quat& **rot**<br>uint **custom_id**            | **obj**: Object to attach<br>**joint_id**: Bone id<br>**pos**: Relative attachment offset<br>**rot**: Relative attachment rotation<br>**custom_id**: ID to identify the attached object when detaching | - | Attach object. |
| method | **detach_object**          | uint **custom_id**<br>bool **activate** | **custom_id**: ID set previously by attach_geom<br>**activate**: Activate object (if it's not a static one) | **return:** detached object, if found        | Detach specified object. |
| method | **detach_ot_object**       | const iref<ot::object>& **object**<br>bool **activate** | **object**: Attached object<br>**activate**: Activate object (if it's not a static one) | **return:** true if successful | Detach specified object. |
| method | **set_fps_camera_pos** | const float3& **pos**<br>uint **joint_id** (default: UMAX32)<br>ot::EJointRotationMode **joint_rotation** (default: ot::JointRotModeEnable) | **pos**: Model space position<br>**joint_id**: Joint ID<br>**joint_rotation**: Joint rotation mode | -                              | Set model space position for FPS camera. |
| method | **set_fps_camera_rot**         | const quat& **rot**<br>ot::ERotationMode **mouse_rotation** | **rot**: Model space rotation<br>**mouse_rotation**: Mouse rotation mode: 0 freeze, 1 reset & disable, 2 enable, 3 reset & enable | - | Set model space rotation frame. |
| method | **set_fps_camera_fov**         | float **hfov**<br>float **vfov** (default: 0) | **hfov**: Horizontal FOV in degrees, 0 to reset to the default one<br>**vfov**: Optional vertical FOV in degrees, otherwise computed from aspect ratio | - | Set FOV to chassis FPS preset and current camera if vehicle is entered and FPS camera is active. |
| method | **get_fps_camera_pos** | - | - | **return:** current FPS camera position     | Get current FPS camera position. |
| method | **get_fps_camera_rot**         | bool **base** (default: false) | **base**: True for the base orientation frame, false for current camera orientation as altered by mouse | **return:** current FPS camera rotation in model space | Get current FPS camera rotation in model space. |
| method | **get_fps_camera_fov**         | - | - | **return:** FPS camera preset FOV for this chassis | Get FPS camera preset FOV for this chassis. |
| method | **set_fps_camera_ypr**         | float **yaw**<br>float **pitch**<br>float **roll**<br>ot::ERotationMode **mouse_rotation** | **yaw**: Yaw angle in radians, positive values to the right<br>**pitch**: Pitch angle in radians, positive up<br>**roll**: Roll angle in radians, positive clockwise<br>**mouse_rotation**: Mouse rotation mode: 0 freeze, 1 reset & disable, 2 enable, 3 reset & enable | - | Set model space orientation for FPS camera. |
| method | **get_fps_camera_ypr**         | bool **base** (default: false) | **base**: True for the base orientation frame, false for current camera orientation as altered by mouse | **return:** current yaw/pitch/roll angles of the camera in model space in radians | Get current yaw/pitch/roll angles of the camera in model space. |
| method | **set_fps_camera_tracking_point** | const double3& **target**<br>bool **level_horizon** | **target**: ECEF coordinates of the point<br>**level_horizon**: Keep horizon level (roll the camera) | true if tracking was enabled, false if center wasn't on terrain or the current camera mode is not FPS | Enable tracking of world point. |
| method | **set_fps_camera_tracking**    | bool **level_horizon** | **level_horizon**: Keep horizon level (roll the camera) | true if tracking was enabled, false if center wasn't on terrain or the current camera mode is not FPS | Enable tracking of the current world point (in screen center). |
| method | **set_fps_camera_tracking_off** | -  | - | - | Disable tracking. |
| method | **sound** | - | - | **return:** of::snd_group interface         | Get sound interface. |
| method | **register_handler_ext**       | const coid::token& **name**<br>uint **group** (default: 0) | **name**: Hierarchic action name, file/group/action<br>**group**: Activation group where the action is assigned (can be enabled/disabled together) | **return:** slot id or -1 on fail | Register action handler for an existing knob. |
| method | **register_event_ext**         | const coid::token& **name**<br>bool **release_event**<br>uint **group** (default: 0) | **name**: Hierarchic action name, file/group/action<br>**release_event**: True if handler should also receive release events (if bound to key)<br>**group**: Activation group where the action is assigned (can be enabled/disabled together) | **return:** slot id or -1 on fail | Register event action handler. |
| method | **register_axis_ext**          | const coid::token& **name**<br>const ot::ramp_params& **ramp**<br>uint **group** (default: 0) | **name**: Hierarchic action name, file/group/action<br>**ramp**: Value limiter parameters (ignored for buttons)<br>**group**: Activation group where the action is assigned (can be enabled/disabled together) | **return:** slot id or -1 on fail | Register axis action handler.                             |
| method | **register_handler**           | const coid::token& **name**<br>ot::fn_event_action&& **handler**<br>int **handler_id** (default: 0)<br>uint **group** (default: 0)                                           | **name**: Hierarchic action name<br>**handler**: Handler for changed value<br>**handler_id**: Optional extra data for the handler<br>**group**: Activation group where the action is assigned (can be enabled/disabled together) | **return:** slot id or -1 on fail | Register input action for an existing knob, create new using def_ramp if doesn't exist. |
| method | **register_handler_default**   | const coid::token& **name**<br>ot::fn_event_action&& **handler**<br>const ot::ramp_params& **def_ramp**<br>int **handler_id** (default: 0)<br>const float* **def_val** (default: nullptr)<br>uint **group** (default: 0) | **name**: Hierarchic action name<br>**handler**: Handler for changed value<br>**def_ramp**: Action options to use if knob wasn't found, if nullptr do not create<br>**handler_id**: Optional extra data for the handler<br>**def_val**: Optional default action value<br>**group**: Activation group where the action is assigned (can be enabled/disabled together) | **return:** slot id or -1 on fail | Register input action for an existing knob, if doesn't exist create new if def_ramp. |
| method | **register_axis_handler**      | const coid::token& **name**<br>ot::fn_axis_action&& **handler**<br>const ot::ramp_params& **ramp**<br>int **handler_id** (default: 0)<br>const float* **def_val** (default: nullptr)<br>uint **group** (default: 0) | **name**: Hierarchic action name<br>**handler**: Optional handler for changed value<br>**handler_id**: Optional extra data for the handler<br>**def_val**: Optional default action value<br>**ramp**: Value limiter parameters<br>**group**: Activation group where the action is assigned (can be enabled/disabled together) | **return:** slot id or -1 on fail | Register input action sending events on value change (full state button and axis). |
| method | **register_event_handler**     | const coid::token& **name**<br>ot::fn_event_action&& **handler**<br>int **handler_id** (default: 0)<br>uint **group** (default: 0)<br>uint **extra_channels** (default: 0)    | **name**: Hierarchic action name<br>**handler**: Optional handler for changed value<br>**handler_id**: Optional extra data for the handler<br>**extra_channels**: Number of extra channels that are handled (multiple engines etc)<br>**group**: Activation group where the action is assigned (can be enabled/disabled together) | **return:** slot id or -1 on fail | Register input action sending events on button press (value > 0). |
| method | **action_group**               | uint **group**<br>bool **activate** | **group**: Group ID<br>**activate**: Activate/deactivate the group                                                                            | -                              | Activate or deactivate given action group. |
| method | **set_center_value**           | int **action**<br>float **center** | **action**: Action ID<br>**center**: Center value, will be clamped to minval..maxval range | - | Set the value to center to, default 0. |
| method | **set_action_value**           | int **action**<br>float **value**<br>bool **hold** | **action**: Action ID<br>**value**: Action value, will be clamped to minval..maxval range<br>**hold**: True if the value should be held (disabled centering) | - | Set action value. |
| method | **set_instant_action_value**   | int **action**<br>float **value**<br>bool **notify** | **action**: Action ID<br>**value**: Action value, will be clamped to minval..maxval range<br>**notify**: Invoke/don't invoke the handler     | - | Set action value. |
| method | **add_spot_light**             | const float3& **offset**<br>const float3& **dir**<br>const ot::light_params& **lp**<br>const coid::token& **joint** (default: coid::token())                                  | **offset**: Model-space offset relative to the bone or model pivot<br>**dir**: Light direction<br>**lp**: Light parameters<br>**joint**: Joint name to attach the light to | **return:** light emitter id   | Define circular spotlight source. Can be called only from within init_chassis. |
| method | **add_point_light**            | const float3& **offset**<br>const ot::light_params& **lp**<br>const coid::token& **joint** (default: coid::token())                                                          | **offset**: Model-space offset relative to the bone or model pivot<br>**lp**: Light parameters<br>**joint**: Joint name to attach the light to | **return:** light emitter id   | Define point light source. Can be called only from within init_chassis. |
| method | **light**                      | uint **id**<br>bool **on** | **id**: Light ID<br>**on**: Turn light on/off                                                                                               | - | Turn light on/off. |
| method | **light_mask**                 | uint **mask**<br>bool **on**<br>uint **offset** (default: 0) | **mask**: Light mask<br>**on**: Turn light on/off<br>**offset**: Offset | - | Turn light on/off using mask. |
| method | **light_toggle**               | uint **id** | **id**: Light ID | - | Toggle light. |
| method | **light_toggle_mask**          | uint **mask**<br>uint **offset** (default: 0) | **mask**: Light mask<br>**offset**: Offset | -                              | Toggle lights by bit mask. |
| method | **light_color**                | uint **id**<br>const float4& **color**<br>float **range** (default: 0) | **id**: Light ID<br>**color**: Light color<br>**range**: Light range | - | Set light color/intensity. |
| method | **lights_off**                 | bool **instant** (default: false) | **instant**: Turn off lights instantly or not | -                              | All lights off. |
| method | **solar_time**                 | ifc_out double& **time**<br>ifc_out float& **sun_coef** | **time**: Solar time at vehicle location, in milliseconds<br>**sun_coef**: Sun position relative to horizon: 0 sun at horizon, 1 sun at zenith, -1 sun at anti-zenith | - | Return current solar time and cosine of sun-zenith angle. |
| method | **add_display**                | float **width**<br>float **height**<br>const coid::token& **mesh_name** | **width**: Width of the display<br>**height**: Height of the display<br>**mesh_name**: Name of the display's mesh in geomob | **return:** id of the display  | Add new display. |
| method | **get_display_canvas**         | uint **display_id** | **display_id**: Display ID | **return:** display canvas   | Get display canvas. |
| method | **get_display_names**          | - | - | **return:** display names | Get display names. |
| method | **add_smoke_emitter**          | const coid::token& **joint**<br>const coid::token& **texture**<br>const ot::particle_emitter_params& **params**                                                              | **joint**: Name of the joint emitter will be attached to<br>**texture**: Relative path of the texture to use as particle billboard (must be in RGBA8 dds format)<br>**params**: Emitter parameters | **return:** smoke emitter id | Add smoke emitter. |
| method | **add_dust_emitter**           | const coid::token& **joint**<br>const coid::token& **texture** | **joint**: Name of the joint emitter will be attached to<br>**texture**: Relative path of the texture to use                                | **return:** dust emitter id    | Add dust emitter. |
| method | **set_emitter_color**          | uint **emitter**<br>ot::color **color** | **emitter**: Emitter ID<br>**color**: Particle color | - | Set overall emitter alpha. |
| method | **pause_emitter**              | uint **emitter**<br>bool **pause** | **emitter**: Handle of emitter<br>**pause**: Pause/resume | - | Pause emitter. |
| method | **load_sound**                 | const coid::token& **filename** | **filename**: Sound file name | **return:** sound buffer id    | Load sound buffer. |
| method | **add_sound_emitter**          | const coid::token& **joint**<br>int **type** (default: 0)<br>float **ref_distance** (default: 0) | **joint**: Bone name to attach to<br>**type**: Sound type: -1 interior only, 0 universal, 1 exterior only<br>**ref_distance**: Reference distance (saturated volume distance) | **return:** sound emitter id   | Attach sound emitter to a model joint. |
| method | **add_sound_emitter_id**       | uint **joint_id**<br>int **type** (default: 0)<br>float **ref_distance** (default: 0) | **joint_id**: Bone ID to attach to<br>**type**: Sound type: -1 interior only, 0 universal, 1 exterior only<br>**ref_distance**: Reference distance (saturated volume distance) | **return:** sound emitter id   | Attach sound emitter to a model joint by ID. |
| method | **set_interior_sound_attenuation** | float **att** | **att**: Attenuation value | - | Set attenuation for sounds coming from outside. |
| method | **fetch_controls**             | coid::dynarray32<int32>& **buf**<br>bool **append** | **buf**: Buffer to fetch controls into<br>**append**: Append to existing buffer or not | - | Fetch controls. |
| method | **apply_controls**             | const int32* **cmd**<br>uint **ncmds** | **cmd**: Commands array<br>**ncmds**: Number of commands | - | Apply controls. |
| method | **open** | int **openid**<br>ot::kbd_modifier **modifiers** | **openid**: ID of the openable part (script specific)<br>**modifiers**: Keyboard modifiers (LSHIFT=1, RSHIFT=2, LCTRL=4, RCTRL=8) | - | Insert an open door command. |
| method | **get_animator** | - | - | **return:** animator component | Get animator component. |
| method | **jsb** | - | -                                                                                                                                          | **return:** ot::jsb interface  | Get ot::jsb interface to JSBSim instance. |
| method | **get_aircraft_data** | - | -                                                                                                                                          | **return:** aircraft data      | Get aircraft data. |
| method | **reset_ic** | - | - | - | Reset simulation. |
| method | **initialize_ic** | - | - | -| Initialize simulation from initial conditions. |
| method | **engine_running** | - | - | **return:** true if running    | Check if engine is running. |
| method | **activate_event_group**       | const coid::token& **name** | **name**: Event group name | - | Activate event group. |
| method | **has_animator**               | - | - | **return:** true if exists     | Check if animator component exists. |
| method | **get_animator_input_index**   | const coid::token& **input_name** | **input_name**: Name of the input defined in animation graph | **return:** input index        | Get index of input by name. |
| method | **get_animator_input_float**   | uint **input_index** | **input_index**: Input index | **return:** float value | Get current input index value as float. |
| method | **get_animator_input_bool**    | uint **input_index** | **input_index**: Input index | **return:** boolean value      | Get current input index value as boolean. |
| method | **get_animator_input_int**     | uint **input_index** | **input_index**: Input index | **return:** integer value      | Get current input index value as integer. |
| method | **set_animator_input_float**   | uint **input_index**<br>float **value** | **input_index**: Input index<br>**value**: Value to set | -                              | Set current input index value as float. |
| method | **set_animator_input_bool**    | uint **input_index**<br>bool **value** | **input_index**: Input index<br>**value**: Value to set | - | Set current input index value as boolean. |
| method | **set_animator_input_int**     | uint **input_index**<br>int **value** | **input_index**: Input index<br>**value**: Value to set | - | Set current input index value as integer. |
| event  | **init_chassis** | const coid::charstr& **params** | **params**: Custom parameters from objdef | **return:** chassis parameters | Initialize chassis (shared across all aircraft instances of the same type). |
| event  | **init_chassis_script**        | const coid::charstr& **params** | **params**: Custom parameters from objdef | **return:** chassis parameters | Initialize chassis using script (shared across all aircraft instances of the same type). |
| event  | **update_actions_script**      | float **dt**<br>const coid::range<int32>& **actbuf** | **dt**: Time step for the update<br>**actbuf**: Range of action buffers | - | Interface event for handling aircraft state before rendering (inputs, animating joints etc). |
| event  | **engine** | bool **start** | **start**: Flag indicating whether to start or stop the engine | - | Start/stop engine. |
| event  | **ext_param**                  | const coid::token& **name**<br>const float* **value** | **name**: Parameter name<br>**value**: Value to set, null means requesting value | **return:** new/existing param value       | Set/get externally provided parameter. |
| event  | **initialize** | bool **reload** | **reload**: True if object is being reloaded | - | Interface event for initialization and script reload. |
| event  | **update_frame** | float **dt** | **dt**: Time step for the update | - | Interface event for handling aircraft state before rendering (inputs, animating joints etc). |
| event  | **force_bind_script_events**   | - | - | - | Force bind script events. |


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
