# vehicle_script

vehicle_script interface is used to define physics parameters and behavior for ground vehicles.

When the vehicle is created for the first time, the engine invokes the **init_chassis** event in the script. This is expected to define the vehicle construction, adding wheels and returning vehicle parameters. The **init_vehicle** event is invoked for each new instance of the vehicle (including the first one), and it can be used to define per-instance parameters. Fps camera position should be defined here.

For each frame, **update_frame** event is called. Inputs and model animation is supposed to be handled here. In current version engine provides three input values - gas pedal state, brake pedal state, and steering value. These values are provided in normalized ranges, and the script is expected to produce the physical values for engine force, braking force and steering angle for each wheel.


The vehicle interface defines the following methods and events:

## Methods

| Name  | Parameters  | Parameter Description | Returns | Description  |
|-------|-------------|-----------------------|---------|--------------|
| const ot::objdef_params& **get_objdef_params** | - | - | **return:** objdef parameters | Get the objdef parameters associated with the vehicle |
| bool **resolve_path** | ot::path_rel_to **ref**<br/>const coid::token& **path**<br/>ifc_out coid::charstr& **dst** | **ref** - The reference path<br>**path** - The relative path<br>**dst** - The resolved path | **return:** false on argument error | Resolve relative path                              |
| iref&lt;ot::geomob&gt; **get_geomob** | int **id** = 0 | **id** - Object ID | **return:** geomob object | Retrieve geomob |
| bool **get_objdef_info** | ifc_out ot::pkginfo::obj& **info** | **info** - Object definition information | **return:** objdef information | Retrieve objdef information |
| coid::token **get_objdef_param**  | const coid::token& **key**<br/>const coid::token& **group** = coid::token() | **key** - Key of the parameter<br>**group** - Group of the parameter | **return:** parameter value | Retrieve parameter from objdef                     |
| uint **get_collision_group** | ifc_out uint* **mask** | **mask** - Optional mask value  | **return:** collision group | Get the collision group |
| void **set_collision_group** | uint **group**<br/>uint **mask**  | **group** - Collision group ID<br>**mask** - Collision mask | - | Set the collision group |
| void **fade** | const coid::token& **text**  | **text** - Message to post to the fading log  | -  | Posts a message to the fading log |
| ot::ECameraMode **get_camera_mode** | - | - | **return:** camera mode | Get the camera mode |
| uint64 **get_custom_data_value**  | - | - | **return:** custom data value | Get the custom data value |
| float3 **heading_pitch_roll**  | - | - | **return:** heading/pitch/roll angles | Get heading/pitch/roll angles of the object in radians|
| void **extra_force** | const float3& **mpos**<br/>const float3& **force**<br/>bool **worldspace** | **mpos** - Position <br> **force** - Force vector <br> **worldspace** - Indicates if the force is in world space or local space | - | Add extra force to be applied to the object       |
| void **extra_impulse** | const float3& **mpos**<br/>const float3& **impulse**<br/>bool **worldspace** | **mpos** - Position<br>**impulse** - Impulse vector<br>**worldspace** - Indicates if the impulse is in world space or local space | - | Apply extra force impulse (force * dt), one-time impulse, non-persistent |
| uint **get_joint_id** | const coid::token& **name**  | **name** - Name of the joint  | **return:** joint/bone ID | Get the joint/bone id for given bone name         |
| uint **get_mesh_id**  | const coid::token& **name**<br/>uint8 **lod_group** = 0xff <br/>uint8 **mat_group** = 0xff | **name** - Name of the mesh<br>**lod_group** - LOD group index <br>**mat_group** - Material group index | **return:** mesh ID | Gets the mesh id                                   |
| void **fire**  | const float3& **pos**<br/>const float3& **dir**<br/>float **speed**<br/>float **caliber**<br/>const float3& **color**<br/>uint **joint** = pkg::InvalidBoneId | **pos** - Position<br>**dir** - Direction<br>**speed** - Speed<br>**caliber** - Caliber<br>**color** - Color<br>**joint** - Joint ID |  - | Fire a colored plasma projectile                  |
| void **explode_ground**  | const ot::ground_explosion& **ge**  | **ge** - Ground explosion parameters | - | Explode ground at model position   |
| float **elevation_test**  | const float3& **pos**<br/>float **maxdist**<br/>float **negdist** = -FLT_MIN <br/>uint **joint** = pkg::InvalidBoneId | **pos** - Position<br>**maxdist** - Maximum distance<br>**negdist** - Negative distance <br>**joint** - Joint ID | **return:** height above terrrain or >= maxdist if no hit, <= negdist if under terrain | Elevation test                                     |
| float **elevation_test_ext** | const float3& **pos**<br/>float **maxdist**<br/>float **negdist** = -FLT_MIN <br/>uint **joint** = pkg::InvalidBoneId<br/>ot::elevation_test_result& **info** | **pos** - Position<br>**maxdist** - Maximum distance<br>**negdist** - Negative distance<br>**joint** - Joint ID<br>**info** - Result information | **return:** height above terrrain or >= maxdist if no hit, <= negdist if under terrain | Elevation test with extended info |
| float **ray_test**  | const float3& **pos**<br/>const float3& **dir**<br/>float **maxdist**<br/>float **negdist** = -FLT_MIN <br/>ot::hitpoint* **hp** = 0 <br/> ot::hit_flags **hpflags** = {.hit = true, .normal = true} <br/>uint **joint** = pkg::InvalidBoneId     | **pos** - Position<br>**dir** - Direction<br>**maxdist** - Maximum distance<br>**negdist** - Negative distance<br>**hp** - Hit point<br>**hpflags** - Hit flags <br>**joint** - Joint ID  | **return:** intersection distance or >= maxdist if no hit, <= negdist if under terrain  | Test if ray from model intersects with terrain |
| iref&lt;ot::object&gt; **object_test**  | const float3& **pos**<br/>const float3& **dir**<br/>float **maxdist**<br/>ot::hitpoint* **hp** = 0 <br/>ot::hit_flags **hpflags** = {.hit = true, .normal = true, .objects = true, .dynamic = true, .selftest = false} <br/>uint **joint** | **pos** - Starting position<br>**dir** - Ray direction<br>**maxdist** - Maximum distance of the ray<br>**hp** - Pointer to hitpoint structure <br>**hpflags** - Hit flags <br>**joint** - Joint ID  | **return:** object hit | Test if ray from model hits an object |
| void **attach_object**  | const iref&lt;ot::object&gt;& **obj**<br/>uint **joint_id**<br/>const float3& **pos**<br/>const quat& **rot**<br/>uint **custom_id**| **obj** - Object to attach<br>**joint_id** - Joint ID to attach to<br>**pos** - Position of attachment<br>**rot** - Rotation of attachment<br>**custom_id** - Custom ID for the attachment | - | Attach object |
| iref&lt;ot::object&gt; **detach_object**  | uint **custom_id**<br/>bool **activate**      | **custom_id** - Custom ID of the object to detach<br>**activate** - Flag to activate the detached object | **return:** detached object, if found   | Detach specified object                            |
| bool **detach_ot_object**  | const iref&lt;ot::object&gt;& **object**<br/>bool **activate**| **object** - Object to detach<br>**activate** - Flag to activate the detached object | **return:** true if successful  | Detach specified object |
| void **set_fps_camera_pos** | const float3& **pos**<br/>uint **joint_id** = UMAX32 <br/>ot::EJointRotationMode **joint_rotation** = ot::JointRotModeEnable | **pos** - Position to set<br>**joint_id** - Joint ID for position adjustment <br>**joint_rotation** - Joint rotation mode  | - | Set model space position for FPS camera  |
| void **set_fps_camera_rot** | const quat& **rot**<br/>ot::ERotationMode **mouse_rotation** | **rot** - Rotation quaternion<br>**mouse_rotation** - Mouse rotation mode | - | Set model space rotation frame |
| void **set_fps_camera_fov** | float **hfov**<br/>float **vfov** = 0 | **hfov** - Horizontal field of view<br>**vfov** - Vertical field of view | - | Set FOV to chassis FPS preset and also to the current camera if vehicle is entered and FPC camera is active |
| float3 **get_fps_camera_pos**  | - | - | **return:** camera position | Get current FPS camera position  |
| quat **get_fps_camera_rot** | bool **base** = false  | **base** - Indicates if the rotation is base or relative  | **return:** camera rotation | Get current FPS camera rotation in model space  |
| float2 **get_fps_camera_fov**   | - | -   | **return:** camera FOV | Get FPS camera preset FOV for this chassis  |
| void **set_fps_camera_ypr** | float **yaw**<br/>float **pitch**<br/>float **roll**<br/>ot::ERotationMode **mouse_rotation**| **yaw** - Yaw angle<br>**pitch** - Pitch angle<br>**roll** - Roll angle<br>**mouse_rotation** - Mouse rotation mode | - | Set model space orientation for FPS camera        |
| float3 **get_fps_camera_ypr** | bool **base** = false  | **base** - Indicates if the angles are base or relative  | **return:** yaw/pitch/roll angles | Get current yaw/pitch/roll angles of the camera in model space |
| bool **set_fps_camera_tracking_point**| const double3& **target**<br/>bool **level_horizon**| **target** - Target position<br>**level_horizon** - Flag to level the horizon  | - | Enable tracking of world point  |
| bool **set_fps_camera_tracking**      | bool **level_horizon**  | **level_horizon** - Flag to level the horizon  | - | Enable tracking of the current world point (in screen center) |
| bool **set_fps_camera_tracking_off**  | - | -  | -  | Disable tracking  |
| iref&lt;ot::sndgrp&gt; **sound** | - | - | **return:** ot::snd_group interface | Get sound interface |
| int **register_handler_ext**         | const coid::token& **name**<br/>uint **group** = 0 | **name** - Action name<br>**group** - Action group  | **return:** slot id or -1 on fail | Register action handler for an existing knob |
| int **register_event_ext**           | const coid::token& **name**<br/>bool **release_event**<br/>uint **group** | **name** - Action name<br>**release_event** - Flag for release event<br>**group** - Action group | **return:** slot id or -1 on fail | Register event action handler                      |
| int **register_axis_ext** | const coid::token& **name**<br/>const ot::ramp_params& **ramp**<br/>uint **group** = 0 | **name** - Action name<br>**ramp** - Ramp parameters<br>**group** - Action group | **return:** slot id or -1 on fail | Register axis action handler |
| int **register_handler** | const coid::token& **name**<br/>ot::fn_event_action&& **handler**<br/>int **handler_id**<br/>uint **group** | **name** - Action name<br>**handler** - Event handler<br>**handler_id** - Handler ID<br>**group** - Action group | **return:** slot id or -1 on fail | Register input action for an existing knob |
| int **register_handler_default** | const coid::token& **name**<br/>ot::fn_event_action&& **handler**<br/>const ot::ramp_params& **def_ramp**<br/>int **handler_id**<br/>const float* **def_val**<br/>uint **group** | **name** - Action name<br>**handler** - Event handler<br>**def_ramp** - Default ramp parameters<br>**handler_id** - Handler ID<br>**def_val** - Default value<br>**group** - Action group | **return:** slot id or -1 on fail | Register input action for an existing knob |
| int **register_axis_handler** | const coid::token& **name**<br/>ot::fn_axis_action&& **handler**<br/>const ot::ramp_params& **ramp**<br/>int **handler_id**<br/>const float* **def_val**<br/>uint **group** | **name** - Action name<br>**handler** - Axis handler<br>**ramp** - Ramp parameters<br>**handler_id** - Handler ID<br>**def_val** - Default value<br>**group** - Action group | **return:** slot id or -1 on fail | Register input action sending events on value change |
| int **register_event_handler**      | const coid::token& **name**<br/>ot::fn_event_action&& **handler**<br/>int **handler_id**<br/>uint **group**<br/>uint **extra_channels** | **name** - Action name<br>**handler** - Event handler<br>**handler_id** - Handler ID<br>**group** - Action group<br>**extra_channels** - Extra channels | **return:** slot id or -1 on fail | Register input action sending events on button press |
| void **action_group** | uint **group**<br/>bool **activate** | **group** - Action group<br>**activate** - Activation flag | - | Activate or deactivate given action group |
| void **set_center_value** | int **action**<br/>float **center** | **action** - Action ID<br>**center** - Center value | - | Set the value to center to                        |
| void **set_action_value** | int **action**<br/>float **value**<br/>bool **hold** | **action** - Action ID<br>**value** - Action value<br>**hold** - Hold flag                                                | - | Set action value |
| void **set_instant_action_value** | int **action**<br/>float **value**<br/>bool **notify** | **action** - Action ID<br>**value** - Action value<br>**notify** - Notification flag | - | Set action value, without triggering the functionality |
| uint **add_spot_light** | const float3& **offset**<br/>const float3& **dir**<br/>const ot::light_params& **lp**<br/>const coid::token& **joint** | **offset** - Offset position<br>**dir** - Direction vector<br>**lp** - Light parameters<br>**joint** - Joint token  | **return:** light emitter id | Define circular spotlight source |
| uint **add_point_light** | const float3& **offset**<br/>const ot::light_params& **lp**<br/>const coid::token& **joint** | **offset** - Offset position<br>**lp** - Light parameters<br>**joint** - Joint token | **return:** light emitter id | Define point light source |
| void **light** | uint **id**<br/>bool **on** | **id** - Light ID<br>**on** - Flag for light state | - | Turn light on/off |
| void **light_mask** | uint **mask**<br/>bool **on**<br/>uint **offset** | **mask** - Light mask<br>**on** - Flag for light state<br>**offset** - Offset value | - | Turn light on/off |
| void **light_toggle** | uint **id** | **id**-  Light ID | - | Toggle light |
| void **light_toggle_mask** | uint **mask**<br/>uint **offset** | **mask** - Light mask<br>**offset** - Offset value | - | Toggle lights by bit mask |
| void **light_color** | uint **id**<br/>const float4& **color**<br/>float **range** = 0 | **id** - Light ID<br>**color** - Light color<br>**range** - Light range | - | Set light color/intensity |
| void **lights_off** | bool **instant** = false | **instant** - Flag for instant lights off | - | All lights off |
| void **solar_time** | double& **time**<br/>float& **sun_coef** | **time** - Reference to current solar time<br>**sun_coef** - Reference to cosine of sun-zenith angle | - | Return current solar time and cosine of sun-zenith angle |
| int **add_display** | float **width**<br/>float **height**<br/>const coid::token& **mesh_name** | **width** - Width of the display<br>**height** - Height of the display<br>**mesh_name** - Name of the mesh | **return:** id of the display | Add new display |
| iref&lt;ot::canvas&gt; **get_display_canvas** | uint **display_id** | **display_id** - ID of the display | **return:** display canvas | Get display canvas |
| coid::dynarray<coid::charstr> **get_display_names** | - | - | **return:** display name | Get display names |
| uint **add_smoke_emitter** | const coid::token& **joint**<br/>const coid::token& **texture**<br/>const ot::particle_emitter_params& **params** | **joint** - Joint token<br>**texture** - Texture token<br>**params** - Particle emitter parameters | **return:** smoke emitter id | Add smoke emitter |
| uint **add_dust_emitter** | const coid::token& **joint**<br/>const coid::token& **texture** | **joint** - Joint token<br>**texture** - Texture token | **return:** dust emitter id | Add dust emitter |
| void **set_emitter_color** | uint **emitter**<br/>ot::color **color** | **emitter** - Emitter ID<br>**color** - Emitter color | - | Set emitter color |
| void **pause_emitter** | uint **emitter**<br/>bool **pause** | **emitter** - Emitter ID<br>**pause** - Pause flag | - | Pause emitter |
| uint **load_sound** | const coid::token& **filename** | **filename** - Name of the sound file | **return:** sound id | Load sound |
| uint **add_sound_emitter** | const coid::token& **joint**<br/>int **type** = 0 <br/>float **ref_distance** = 0 | **joint** - Joint token<br>**type** - Type of the sound emitter <br>**ref_distance** - Reference distance for sound attenuation | **return:** sound emitter id | Attach sound emitter to a model joint, by name   |
| uint **add_sound_emitter_id** | uint **joint_id**<br/>int **type** = 0 <br/>float **ref_distance**  0 | **joint_id** - Joint ID<br>**type** - Type of the sound emitter <br>**ref_distance** - Reference distance for sound attenuation  | - | Attach sound emitter to a model joint, by ID |
| void **set_interior_sound_attenuation** | float **att** | **att** - Attenuation value for sounds coming from outside | - | Set attenuation for sounds coming from outside  |
| void **fetch_controls** | coid::dynarray32<int32>& **buf**<br/>bool **append** | **buf** - Buffer for storing fetched controls<br>**append** - Flag to append to existing buffer | - | Fetch controls |
| void **apply_controls** | const int32* **cmd**<br/>uint **ncmds** | **cmd** - Array of control commands<br>**ncmds** - Number of commands | - | Apply controls |
| void **open** | int **openid**<br/>ot::kbd_modifier **modifiers** | **openid** - ID of the open door command<br>**modifiers** - Keyboard modifiers | - | Insert an open door command |
| coref<ot::component::animator> **get_animator** | - | - | **returns:** animator component | Get animator component |
| int **add_wheel** | const coid::token& **wheel_pivot**<br/>const ot::wheel& **tp** | **wheel_pivot** - Pivot token for the wheel<br>**tp** - Wheel parameters | **return:** wheel id | Add wheel with vertical suspension |
| int **add_wheel_swing** | const coid::token& **axle_pivot**<br/>const coid::token& **wheel_pivot**<br/>const ot::wheel& **tp** | **axle_pivot** - Pivot token for the axle<br>**wheel_pivot** - Pivot token for the wheel<br>**tp** - Wheel parameters      | **return:** wheel id | Add wheel on half-axle swing suspension |
| int **add_track** | const coid::token& **linkurl**<br/>uint **nlinks**<br/>float **x_pos**<br/>const coid::dynarray<uint>& **wheels**<br/>const coid::token& **joint** = coid::token() | **linkurl** - URL for the track<br>**nlinks** - Number of links<br>**x_pos** - Position along x-axis<br>**wheels** - Array of wheel IDs<br>**joint** - Joint token | **return:** track id | Define tracks |
| void **steer** | int **wheel**<br/>float **angle** | **wheel** - Wheel ID<br>**angle** - Steering angle in radians | - | Steer wheel by setting angle |
| void **wheel_force** | int **wheel**<br/>float **engine** | **wheel** - Wheel ID<br>**engine** - Propelling force | - | Apply propelling force on wheel(s) |
| void **wheel_brake** | int **wheel**<br/>float **brake** | **wheel** - Wheel ID<br>**brake** - Brake force | - | Apply brake force on wheel(s) |
| void **wheel** | int **wheel**<br/>ifc_out ot::wheel_data& **wd** | **wheel** - Wheel index<br>**wd** - Output variable for wheel data                                        | - | Get run-time wheel data |
| bool **on_ground** | - | - | **return:** true if at least one wheel has ground contact | Return true if at least one wheel has ground contact |
| float **speed** | - | - | **return:** current ground speed [m/s] | Get current ground speed [m/s] |
| void **velocity** | bool **model_space**<br/>ifc_out float3& **linear**<br/>ifc_out float3& **angular** | **model_space** - Flag indicating whether the velocity should be in model space or world space<br>**linear** - Output variable for linear velocity<br>**angular** - Output variable for angular velocity | - | Current vector speeds in model or world coordinate system [m/s] |
| float **max_tire_speed** | - | - | **return:** contact speed of the fastest turning tire | Contact speed of the fastest turning tire  |
| float **max_rpm** | - | - | **return:** max RPM of any wheel | Max RPM of any wheel |
| void **animate_wheels** | - | - | - | Articulate wheel joints according to the current state |
| void **show_tracks** | bool **show**<br/>int **track_id** = -1 | **show** - Flag indicating whether to show or hide the tracks<br>**track_id** - ID of the track to show/hide | - | Show or hide the tracks |
| uint **differential_lock** | uint **flags**<br/>bool **toggle** | **flags** - Flags indicating the state of the differential lock<br>**toggle** - Flag to toggle the differential lock state   | **return:** new state | Set differential lock state |
| void **set_mass** | float **m**<br/> const float3* **inertia** | **m** - Current vehicle mass<br>**inertia** - Optional inertia tensor | - | Set current vehicle mass |
| float **get_mass** | - | - | **return:** current mass value|  Get  current vehicle mass |
| float **get_inv_mass** | ifc_out float3x3* **inv_inertia** | **inv_inertia** - optional, out - inverse local inertia tensor of the body | **return:** reciprocal mass (1.0/mass) | Get the reciprocal mass (1.0/mass) |
| float3 **com_offset** | - | - | **return:** current offset from model pivot to center of mass  | Get current offset from model pivot to center of mass                                                     |
| void **set_com_offset** | const float3& **offset** | **offset** - Offset to set as the center of mass | - | Set center of mass offset |
| float **articulated_angle** | int **part** | **part** - Part index | **return:** articulated_angle | Get articulated angle |
| bool **in_water** | - | - | **return:** true if vehicle is at least partially alleviated by water | Get information, if vehicle is at least partially alleviated by water |
| float **water_density** | - | - | **return:** local water density kg/m^3 | Get local water density kg/m^3 |
| float **water_line** | - | - | **return:** water line height above bottom bound for current mass | Get water line height above bottom bound for current mass |
| void **set_hover** | float **hover** | **hover** - Hover height to set | - | Set hover height |
| float **get_wheel_param** | int **wheel**<br/>const coid::token& **name** | **wheel** - Wheel index<br>**name** - Name of the parameter to get value for | **return:** wheel parameter value | Get wheel parameter value |
| void **set_wheel_param** | int **wheel**<br/>const coid::token& **name**<br/>float **value** | **wheel** - Wheel index<br>**name** - Name of the parameter to set value for<br>**value** - Value to set for the parameter | - | Set wheel parameter value |
| float **get_wheel_radius** | int **wheel**<br/>bool **original** | **wheel** - Wheel index<br>**original** - Flag indicating whether to get the original radius or the current (scaled) radius | **return:** tire radius | Get tire radius |
| void **set_wheel_radius** | int **wheel**<br/>float **rad** | **wheel** - Wheel index<br>**rad** - Radius to set for the wheel | - | Set wheel radius |
| void **set_axle_params** | int **wheel**<br/>const float2& **zcs**<br/>float **minz**<br/>float **len** | **wheel** - Wheel index<br>**zcs** - Coordinates of the center of the wheel (zcs.x: static, zcs.y: dynamic)<br>**minz** - Minimum compression length<br>**len** - Axle length | - | Set axle parameters |
| void **get_axle_params** | int **wheel**<br/>ifc_out float2& **zcs**<br/>ifc_out float& **minz**<br/>ifc_out float& **len** | **wheel** - Wheel index<br>**zcs** - Output variable for the coordinates of the center of the wheel (zcs.x: static, zcs.y: dynamic)<br>**minz** - Output variable for the minimum compression length<br>**len** - Output variable for the axle length | - | Get axle parameters |

## Events

| Name  | Parameters  | Parameter Description | Returns | Description  |
|-------|-------------|-----------------------|---------|--------------|
| virtual ot::chassis_params **init_chassis** | const coid::charstr& **params** | **params** - Parameters for initializing the chassis | **return:** chassis parameters | Initialize chassis (shared across all vehicle instances of the same type) |
| virtual ot::chassis_params **init_chassis_script** | const coid::charstr& **params** | **params** - Parameters for initializing the chassis | **return:** chassis parameters | Initialize chassis (shared across all vehicle instances of the same type) |
| virtual void **update_actions_script** | float **dt**<br/>const coid::range<int32>& **actbuf** | **dt** - Time step for the update<br>**actbuf** - Range of action buffers | - | Interface event for handling vehicle state before rendering(inputs, animating joints etc) |
| virtual void **engine** | bool **start** | **start** - Flag indicating whether to start or stop the engine | - | Start/stop engine |
| virtual float **ext_param** | const coid::token& **name**<br/>const float* **value** | **name** - Name of the external parameter to set/get<br>**value** - Value to set for the external parameter | **return:** new/existing param value | Set/get externally provided parameter |
| virtual void **init_vehicle** | bool **reload** | **reload** - Flag indicating whether to reload the vehicle | - | Initialize vehicle |
| virtual void **destroy_vehicle** | bool **reload** | **reload** - Flag indicating whether to reload the vehicle | - | Vehicle is going to be destroyed or reloaded                                                            |
| virtual void **update_frame** | float **dt**<br/>float **engine**<br/>float **brake**<br/>float **steering**<br/>float **parking** | **dt** - Time step for the update<br>**engine** - Engine status<br>**brake** - Brake status<br>**steering** - Steering angle<br>**parking** - Parking brake status | - | Update model instance for rendering each frame |
| virtual void **render_displays** | float **dt** | **dt** - Time step for rendering | - | Render displays |
| virtual void **simulation_step** | float **dt** | **dt** - Time step for the simulation | - | Update model instance 60 times per second (used for physics) |
| virtual void **force_bind_script_events** | - | -  | - | Force bind script events |


See also the [[geomob interface]] interface, for things to do with the underlying geometry object

See [[Vehicle chassis parameters]] for getting further information about vehicle parameters

