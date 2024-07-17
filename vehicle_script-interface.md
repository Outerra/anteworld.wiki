# vehicle_script

vehicle_script interface is used to define physics parameters and behavior for ground vehicles.

When the vehicle is created for the first time, the engine invokes the **init_chassis** event in the script. This is expected to define the vehicle construction, adding wheels and returning vehicle parameters. The **init_vehicle** event is invoked for each new instance of the vehicle (including the first one), and it can be used to define per-instance parameters. Fps camera position should be defined here.

For each frame, **update_frame** event is called. Inputs and model animation is supposed to be handled here. In current version engine provides three input values - gas pedal state, brake pedal state, and steering value. These values are provided in normalized ranges, and the script is expected to produce the physical values for engine force, braking force and steering angle for each wheel.


The vehicle interface defines the following methods and events:

| Type   | Name  | Parameters  | Parameter Description | Returns | Description  |
|--------|-------|-------------|-----------------------|---------|--------------|
| method | **get_objdef_params**            | None                                           | -                                                     | **return:** objdef parameters | Get the objdef parameters associated with the vehicle. |
| method | **resolve_path**                 | ot::path_rel_to **ref**<br/>const coid::token& **path**<br/>ifc_out coid::charstr& **dst** | **ref**: The reference path<br>**path**: The relative path<br>**dst**: The resolved path | **return:** false on argument error | Resolve relative path.                              |
| method | **get_geomob**                   | int **id** (default: 0)                       | **id**: Object ID                       | **return:** geomob object | Retrieve geomob.                                    |
| method | **get_objdef_info**              | ifc_out ot::pkginfo::obj& **info**            | **info**: Object definition information              | **return:** objdef information | Retrieve objdef information.                         |
| method | **get_objdef_param**             | const coid::token& **key**<br/>const coid::token& **group** (default: coid::token()) | **key**: Key of the parameter<br>**group**: Group of the parameter | **return:** parameter value | Retrieve parameter from objdef.                     |
| method | **get_collision_group**          | ifc_out uint* **mask**                         | **mask**: Optional mask value                        | **return:** collision group | Get the collision group.                            |
| method | **set_collision_group**          | uint **group**<br/>uint **mask**              | **group**: Collision group ID<br>**mask**: Collision mask | -                      | Set the collision group.                            |
| method | **fade**                         | const coid::token& **text**                   | **text**: Message to post to the fading log          | -                      | Posts a message to the fading log.                  |
| method | **get_camera_mode**              | None                                           | -                                                     | **return:** camera mode | Get the camera mode.                                 |
| method | **get_custom_data_value**        | None                                           | -                                                     | **return:** custom data value | Get the custom data value.                        |
| method | **heading_pitch_roll**           | None                                           | -                                                     | **return:** heading/pitch/roll angles | Get heading/pitch/roll angles of the object in radians.|
| method | **extra_force**                  | const float3& **mpos**<br/>const float3& **force**<br/>bool **worldspace** | **mpos**: Position<br>**force**: Force vector<br>**worldspace**: Indicates if the force is in world space or local space | - | Add extra force to be applied to the object.       |
| method | **extra_impulse**                | const float3& **mpos**<br/>const float3& **impulse**<br/>bool **worldspace** | **mpos**: Position<br>**impulse**: Impulse vector<br>**worldspace**: Indicates if the impulse is in world space or local space | - | Apply extra force impulse (force * dt), one-time impulse, non-persistent. |
| method | **get_joint_id**                 | const coid::token& **name**                   | **name**: Name of the joint                          | **return:** joint/bone ID | Get the joint/bone id for given bone name.         |
| method | **get_mesh_id**                  | const coid::token& **name**<br/>uint8 **lod_group** (default: 0xff)<br/>uint8 **mat_group** (default: 0xff) | **name**: Name of the mesh<br>**lod_group**: LOD group index <br>**mat_group**: Material group index | **return:** mesh ID | Gets the mesh id.                                   |
| method | **fire**                         | const float3& **pos**<br/>const float3& **dir**<br/>float **speed**<br/>float **caliber**<br/>const float3& **color**<br/>uint **joint** (default: pkg::InvalidBoneId)| **pos**: Position<br>**dir**: Direction<br>**speed**: Speed<br>**caliber**: Caliber<br>**color**: Color<br>**joint**: Joint ID |  - | Fire a colored plasma projectile.                  |
| method | **explode_ground**               | const ot::ground_explosion& **ge**           | **ge**: Ground explosion parameters                  | -                      | Explode ground at model position.                  |
| method | **elevation_test**               | const float3& **pos**<br/>float **maxdist**<br/>float **negdist** (default: -FLT_MIN)<br/>uint **joint** (default: pkg::InvalidBoneId)| **pos**: Position<br>**maxdist**: Maximum distance<br>**negdist**: Negative distance <br>**joint**: Joint ID | **return:** height above terrrain or >= maxdist if no hit, <= negdist if under terrain | Elevation test.                                     |
| method | **elevation_test_ext**           | const float3& **pos**<br/>float **maxdist**<br/>float **negdist** (default: -FLT_MIN)<br/>uint **joint** (default: pkg::InvalidBoneId)<br/>ot::elevation_test_result& **info** | **pos**: Position<br>**maxdist**: Maximum distance<br>**negdist**: Negative distance<br>**joint**: Joint ID<br>**info**: Result information | **return:** height above terrrain or >= maxdist if no hit, <= negdist if under terrain | Elevation test with extended info.                  |
| method | **ray_test**                     | const float3& **pos**<br/>const float3& **dir**<br/>float **maxdist**<br/>float **negdist** (default: -FLT_MIN)<br/>ot::hitpoint* **hp** (default: 0<br/>ot::hit_flags **hpflags** (default: {.hit = true, .normal = true})<br/>uint **joint** (default: pkg::InvalidBoneId)     | **pos**: Position<br>**dir**: Direction<br>**maxdist**: Maximum distance<br>**negdist**: Negative distance<br>**hp**: Hit point<br>**hpflags**: Hit flags <br>**joint**: Joint ID  | **retuirn:** intersection distance or >= maxdist if no hit, <= negdist if under terrain  | Test if ray from model intersects with terrain.    |
| method | **object_test**                  | const float3& **pos**<br/>const float3& **dir**<br/>float **maxdist**<br/>ot::hitpoint* **hp** (default: 0)<br/>ot::hit_flags **hpflags** (default: {.hit = true, .normal = true, .objects = true, .dynamic = true, .selftest = false})<br/>uint **joint** | **pos**: Starting position<br>**dir**: Ray direction<br>**maxdist**: Maximum distance of the ray<br>**hp**: Pointer to hitpoint structure <br>**hpflags**: Hit flags <br>**joint**: Joint ID  | object hit | Test if ray from model hits an object.            |
| method | **attach_object**                | const iref<ot::object>& **obj**<br/>uint **joint_id**<br/>const float3& **pos**<br/>const quat& **rot**<br/>uint **custom_id**| **obj**: Object to attach<br>**joint_id**: Joint ID to attach to<br>**pos**: Position of attachment<br>**rot**: Rotation of attachment<br>**custom_id**: Custom ID for the attachment | - | Attach object.                                      |
| method | **detach_object**                | uint **custom_id**<br/>bool **activate**      | **custom_id**: Custom ID of the object to detach<br>**activate**: Flag to activate the detached object | **return:** detached object, if found   | Detach specified object.                            |
| method | **detach_ot_object**             | const iref<ot::object>& **object**<br/>bool **activate**| **object**: Object to detach<br>**activate**: Flag to activate the detached object | **return:** true if successful  | Detach specified object.                            |
| method | **set_fps_camera_pos**           | const float3& **pos**<br/>uint **joint_id** (default: UMAX32)<br/>ot::EJointRotationMode **joint_rotation** (default: ot::JointRotModeEnable)| **pos**: Position to set<br>**joint_id**: Joint ID for position adjustment <br>**joint_rotation**: Joint rotation mode  | - | Set model space position for FPS camera.           |
| method | **set_fps_camera_rot**           | const quat& **rot**<br/>ot::ERotationMode **mouse_rotation** | **rot**: Rotation quaternion<br>**mouse_rotation**: Mouse rotation mode | - | Set model space rotation frame.                    |
| method | **set_fps_camera_fov**           | float **hfov**<br/>float **vfov** (default: 0)| **hfov**: Horizontal field of view<br>**vfov**: Vertical field of view | - | Set FOV to chassis FPS preset and also to the current camera if vehicle is entered and FPC camera is active. |
| method | **get_fps_camera_pos**           | None                                           | -                                                     | **return:** camera position | Get current FPS camera position.                    |
| method | **get_fps_camera_rot**           | bool **base** (default: false)                 | **base**: Indicates if the rotation is base or relative  | **return:** camera rotation | Get current FPS camera rotation in model space.     |
| method | **get_fps_camera_fov**           | None                                           | -                                                     | **return:** camera FOV | Get FPS camera preset FOV for this chassis.        |
| method | **set_fps_camera_ypr**           | float **yaw**<br/>float **pitch**<br/>float **roll**<br/>ot::ERotationMode **mouse_rotation**| **yaw**: Yaw angle<br>**pitch**: Pitch angle<br>**roll**: Roll angle<br>**mouse_rotation**: Mouse rotation mode | - | Set model space orientation for FPS camera.        |
| method | **get_fps_camera_ypr**           | bool **base** (default: false)                 | **base**: Indicates if the angles are base or relative  | **return:** yaw/pitch/roll angles | Get current yaw/pitch/roll angles of the camera in model space. |
| method | **set_fps_camera_tracking_point**| const double3& **target**<br/>bool **level_horizon**| **target**: Target position<br>**level_horizon**: Flag to level the horizon  | - | Enable tracking of world point.                     |
| method | **set_fps_camera_tracking**      | bool **level_horizon**                        | **level_horizon**: Flag to level the horizon         | -                      | Enable tracking of the current world point (in screen center). |
| method | **set_fps_camera_tracking_off**  | None                                           | -                                                     | -                      | Disable tracking.                                   |
| method | **sound**                        | None                                           | -                                                     | **return:** ot::snd_group interface | Get sound interface.                        |
| method | **register_handler_ext**         | const coid::token& **name**<br/>uint **group** (default: 0)| **name**: Action name<br>**group**: Action group  | **return:** slot id or -1 on fail | Register action handler for an existing knob. |
| method | **register_event_ext**           | const coid::token& **name**<br/>bool **release_event**<br/>uint **group**                                      | **name**: Action name<br>**release_event**: Flag for release event<br>**group**: Action group                            | **return:** slot id or -1 on fail | Register event action handler.                      |
| method | **register_axis_ext**            | const coid::token& **name**<br/>const ot::ramp_params& **ramp**<br/>uint **group** (default: 0)                  | **name**: Action name<br>**ramp**: Ramp parameters<br>**group**: Action group                             | **return:** slot id or -1 on fail | Register axis action handler.                       |
| method | **register_handler**             | const coid::token& **name**<br/>ot::fn_event_action&& **handler**<br/>int **handler_id**<br/>uint **group**       | **name**: Action name<br>**handler**: Event handler<br>**handler_id**: Handler ID<br>**group**: Action group               | **return:** slot id or -1 on fail | Register input action for an existing knob.        |
| method | **register_handler_default**     | const coid::token& **name**<br/>ot::fn_event_action&& **handler**<br/>const ot::ramp_params& **def_ramp**<br/>int **handler_id**<br/>const float* **def_val**<br/>uint **group** | **name**: Action name<br>**handler**: Event handler<br>**def_ramp**: Default ramp parameters<br>**handler_id**: Handler ID<br>**def_val**: Default value<br>**group**: Action group | **return:** slot id or -1 on fail | Register input action for an existing knob.        |
| method | **register_axis_handler**       | const coid::token& **name**<br/>ot::fn_axis_action&& **handler**<br/>const ot::ramp_params& **ramp**<br/>int **handler_id**<br/>const float* **def_val**<br/>uint **group** | **name**: Action name<br>**handler**: Axis handler<br>**ramp**: Ramp parameters<br>**handler_id**: Handler ID<br>**def_val**: Default value<br>**group**: Action group | **return:** slot id or -1 on fail | Register input action sending events on value change.|
| method | **register_event_handler**      | const coid::token& **name**<br/>ot::fn_event_action&& **handler**<br/>int **handler_id**<br/>uint **group**<br/>uint **extra_channels** | **name**: Action name<br>**handler**: Event handler<br>**handler_id**: Handler ID<br>**group**: Action group<br>**extra_channels**: Extra channels | **return:** slot id or -1 on fail | Register input action sending events on button press. |
| method | **action_group**                | uint **group**<br/>bool **activate**                                                                            | **group**: Action group<br>**activate**: Activation flag                                                              | - | Activate or deactivate given action group.         |
| method | **set_center_value**            | int **action**<br/>float **center**                                                                              | **action**: Action ID<br>**center**: Center value                                                                    | - | Set the value to center to.                        |
| method | **set_action_value**            | int **action**<br/>float **value**<br/>bool **hold**                                                             | **action**: Action ID<br>**value**: Action value<br>**hold**: Hold flag                                                | - | Set action value.                                  |
| method | **set_instant_action_value**    | int **action**<br/>float **value**<br/>bool **notify**                                                           | **action**: Action ID<br>**value**: Action value<br>**notify**: Notification flag                                     | - | Set action value, without triggering the functionality. |
| method | **add_spot_light**              | const float3& **offset**<br/>const float3& **dir**<br/>const ot::light_params& **lp**<br/>const coid::token& **joint** | **offset**: Offset position<br>**dir**: Direction vector<br>**lp**: Light parameters<br>**joint**: Joint token  | **return:** light emitter id | Define circular spotlight source.                  |
| method | **add_point_light**             | const float3& **offset**<br/>const ot::light_params& **lp**<br/>const coid::token& **joint**                       | **offset**: Offset position<br>**lp**: Light parameters<br>**joint**: Joint token               | **return:** light emitter id | Define point light source.                         |
| method | **light**                       | uint **id**<br/>bool **on**                                                                                       | **id**: Light ID<br>**on**: Flag for light state                                                                       | - | Turn light on/off.                                 |
| method | **light_mask**                  | uint **mask**<br/>bool **on**<br/>uint **offset**                                                                 | **mask**: Light mask<br>**on**: Flag for light state<br>**offset**: Offset value                        | - | Turn light on/off.                                 |
| method | **light_toggle**                | uint **id**                                                                                                       | **id**: Light ID                                                                                                        | - | Toggle light.                                      |
| method | **light_toggle_mask**           | uint **mask**<br/>uint **offset**                                                                                 | **mask**: Light mask<br>**offset**: Offset value                                                        | - | Toggle lights by bit mask.                         |
| method | **light_color**                 | uint **id**<br/>const float4& **color**<br/>float **range** (default: 0)                                        | **id**: Light ID<br>**color**: Light color<br>**range**: Light range                                       | - | Set light color/intensity.                        |
| method | **lights_off**                  | bool **instant** (default: false)                                                                               | **instant**: Flag for instant lights off                                                                | - | All lights off.                                   |
| method | **solar_time**                  | double& **time**<br/>float& **sun_coef**                                                                        | **time**: Reference to current solar time<br>**sun_coef**: Reference to cosine of sun-zenith angle                       | - | Return current solar time and cosine of sun-zenith angle.|
| method | **add_display**                 | float **width**<br/>float **height**<br/>const coid::token& **mesh_name**                                      | **width**: Width of the display<br>**height**: Height of the display<br>**mesh_name**: Name of the mesh                  | **return:** id of the display | Add new display.                                  |
| method | **get_display_canvas**          | uint **display_id**                                                                                            | **display_id**: ID of the display                                                                                        | **return:** display canvas | Get display canvas.                               |
| method | **get_display_names**           | None                                                                          | - | **return:** display name | Get display names.                                |
| method | **add_smoke_emitter**           | const coid::token& **joint**<br/>const coid::token& **texture**<br/>const ot::particle_emitter_params& **params** | **joint**: Joint token<br>**texture**: Texture token<br>**params**: Particle emitter parameters                         | **return:** smoke emitter id | Add smoke emitter.                               |
| method | **add_dust_emitter**            | const coid::token& **joint**<br/>const coid::token& **texture**                                                | **joint**: Joint token<br>**texture**: Texture token                                                                     | **return:** dust emitter id | Add dust emitter.                                |
| method | **set_emitter_color**           | uint **emitter**<br/>ot::color **color**                                                                       | **emitter**: Emitter ID<br>**color**: Emitter color                                                                      | - | Set emitter color.                               |
| method | **pause_emitter**               | uint **emitter**<br/>bool **pause**                                                                            | **emitter**: Emitter ID<br>**pause**: Pause flag                                                                        | - | Pause emitter.                                   |
| method | **load_sound**                  | const coid::token& **filename**                                                                                | **filename**: Name of the sound file                                                                                    | **return:** sound id | Load sound.                                      |
| method | **add_sound_emitter**           | const coid::token& **joint**<br/>int **type** (default: 0)<br/>float **ref_distance** (default: 0)            | **joint**: Joint token<br>**type**: Type of the sound emitter <br>**ref_distance**: Reference distance for sound attenuation | **return:** sound emitter id | Attach sound emitter to a model joint, by name.   |
| method | **add_sound_emitter_id**        | uint **joint_id**<br/>int **type** (default: 0)<br/>float **ref_distance** (default: 0)                       | **joint_id**: Joint ID<br>**type**: Type of the sound emitter <br>**ref_distance**: Reference distance for sound attenuation  | - | Attach sound emitter to a model joint, by ID.     |
| method | **set_interior_sound_attenuation** | float **att**                                                                                                  | **att**: Attenuation value for sounds coming from outside                                                                | - | Set attenuation for sounds coming from outside.  |
| method | **fetch_controls**              | coid::dynarray32<int32>& **buf**<br/>bool **append**                                                            | **buf**: Buffer for storing fetched controls<br>**append**: Flag to append to existing buffer                            | - | Fetch controls.                                  |
| method | **apply_controls**              | const int32* **cmd**<br/>uint **ncmds**                                                                        | **cmd**: Array of control commands<br>**ncmds**: Number of commands                                                     | - | Apply controls.                                  |
| method | **open**                        | int **openid**<br/>ot::kbd_modifier **modifiers**                                                              | **openid**: ID of the open door command<br>**modifiers**: Keyboard modifiers                                              | - | Insert an open door command.                      |
| method | **get_animator**                | None                                                                    | -    | **returns:** animator component | Get animator component.                          |
| method | **add_wheel**                   | const coid::token& **wheel_pivot**<br/>const ot::wheel& **tp**                                                 | **wheel_pivot**: Pivot token for the wheel<br>**tp**: Wheel parameters                                                  | **return:** wheel id | Add wheel with vertical suspension.              |
| method | **add_wheel_swing**             | const coid::token& **axle_pivot**<br/>const coid::token& **wheel_pivot**<br/>const ot::wheel& **tp**          | **axle_pivot**: Pivot token for the axle<br>**wheel_pivot**: Pivot token for the wheel<br>**tp**: Wheel parameters      | **return:** wheel id | Add wheel on half-axle swing suspension.         |
| method | **add_track**                   | const coid::token& **linkurl**<br/>uint **nlinks**<br/>float **x_pos**<br/>const coid::dynarray<uint>& **wheels**<br/>const coid::token& **joint** (default: coid::token()) | **linkurl**: URL for the track<br>**nlinks**: Number of links<br>**x_pos**: Position along x-axis<br>**wheels**: Array of wheel IDs<br>**joint**: Joint token | **return:** track id | Define tracks.                                    |
| method | **steer**                       | int **wheel**<br/>float **angle**                                                                              | **wheel**: Wheel ID<br>**angle**: Steering angle in radians                                                             | - | Steer wheel by setting angle.                     |
| method | **wheel_force**                 | int **wheel**<br/>float **engine**                                                                             | **wheel**: Wheel ID<br>**engine**: Propelling force                                                                    | - | Apply propelling force on wheel(s).               |
| method | **wheel_brake**                 | int **wheel**<br/>float **brake**                                                                              | **wheel**: Wheel ID<br>**brake**: Brake force                                                                          | - | Apply brake force on wheel(s).                    |
| method | **wheel**                     | int **wheel**<br/>ifc_out ot::wheel_data& **wd** | **wheel**: Wheel index<br>**wd**: Output variable for wheel data                                        | - | Get run-time wheel data.                                                                                      |
| method | **on_ground**                 | None | - | **return:** true if at least one wheel has ground contact | Return true if at least one wheel has ground contact.                                                      |
| method | **speed**                     | None | - | **return:** current ground speed [m/s] | Get current ground speed [m/s].                                                                             |
| method | **velocity**                  | bool **model_space**<br/>ifc_out float3& **linear**<br/>ifc_out float3& **angular** | **model_space**: Flag indicating whether the velocity should be in model space or world space<br>**linear**: Output variable for linear velocity<br>**angular**: Output variable for angular velocity | - | Current vector speeds in model or world coordinate system [m/s].                                      |
| method | **max_tire_speed**            | None | - | **return:** contact speed of the fastest turning tire | Contact speed of the fastest turning tire.  |
| method | **max_rpm**                   | None | - | **return:** max RPM of any wheel | Max RPM of any wheel.                                                                                      |
| method | **animate_wheels**            | None | - | - | Articulate wheel joints according to the current state.                                                    |
| method | **show_tracks**               | bool **show**<br/>int **track_id** (default: -1) | **show**: Flag indicating whether to show or hide the tracks<br>**track_id**: ID of the track to show/hide                                                                | - | Show or hide the tracks.                                                                 |
| method | **differential_lock**         | uint **flags**<br/>bool **toggle** | **flags**: Flags indicating the state of the differential lock<br>**toggle**: Flag to toggle the differential lock state   | **return:** new state | Set differential lock state.                                                                              |
| method | **set_mass**                  | float **m**<br/> const float3* **inertia** | **m**: Current vehicle mass<br>**inertia**: Optional inertia tensor                                                                                  | - | Set current vehicle mass.                                                                                  |
| method | **get_mass**                  | None | - | **return:** current mass value|  Get  current vehicle mass.                                                                                 |
| method | **get_inv_mass**              | ifc_out float3x3* **inv_inertia** | **inv_inertia**: optional, out: inverse local inertia tensor of the body                                                                                           | **return:** reciprocal mass (1.0/mass) | Get the reciprocal mass (1.0/mass).                                                                        |
| method | **com_offset**                | None | - | **return:** current offset from model pivot to center of mass  | Get current offset from model pivot to center of mass.                                                     |
| method | **set_com_offset**            | const float3& **offset** | **offset**: Offset to set as the center of mass                                                                                     | - | Set center of mass offset.                                                                                 |
| method | **articulated_angle**         | int **part** | **part**: Part index                                                                                     | **return:** articulated_angle | Get articulated angle.                                                                                     |
| method | **in_water**                  | None | - | **return:** true if vehicle is at least partially alleviated by water | Get information, if vehicle is at least partially alleviated by water.                                          |
| method | **water_density**             | None | - | **return:** local water density kg/m^3 | Get local water density kg/m^3.                                                                         |
| method | **water_line**                | None | - | **return:** water line height above bottom bound for current mass | Get water line height above bottom bound for current mass.                                               |
| method | **set_hover**                 | float **hover** | **hover**: Hover height to set                                                                                      | - | Set hover height.                                                                                          |
| method | **get_wheel_param**           | int **wheel**<br/>const coid::token& **name** | **wheel**: Wheel index<br>**name**: Name of the parameter to get value for                                                                              | **return:** wheel parameter value | Get wheel parameter value.                                                                                 |
| method | **set_wheel_param**           | int **wheel**<br/>const coid::token& **name**<br/>float **value** | **wheel**: Wheel index<br>**name**: Name of the parameter to set value for<br>**value**: Value to set for the parameter                                                                      | - | Set wheel parameter value.                                                                               |
| method | **get_wheel_radius**          | int **wheel**<br/>bool **original** | **wheel**: Wheel index<br>**original**: Flag indicating whether to get the original radius or the current (scaled) radius                                                       | **return:** tire radius | Get tire radius.                                                                                          |
| method | **set_wheel_radius**          | int **wheel**<br/>float **rad** | **wheel**: Wheel index<br>**rad**: Radius to set for the wheel                                                                                     | - | Set wheel radius.                                                                                          |
| method | **set_axle_params**           | int **wheel**<br/>const float2& **zcs**<br/>float **minz**<br/>float **len** | **wheel**: Wheel index<br>**zcs**: Coordinates of the center of the wheel (zcs.x: static, zcs.y: dynamic)<br>**minz**: Minimum compression length<br>**len**: Axle length                                             | - | Set axle parameters.                                                                                |
| method | **get_axle_params**           | int **wheel**<br/>ifc_out float2& **zcs**<br/>ifc_out float& **minz**<br/>ifc_out float& **len** | **wheel**: Wheel index<br>**zcs**: Output variable for the coordinates of the center of the wheel (zcs.x: static, zcs.y: dynamic)<br>**minz**: Output variable for the minimum compression length<br>**len**: Output variable for the axle length | - | Get axle parameters.                                                                      |
| event  | **init_chassis**             | const coid::charstr& **params** | **params**: Parameters for initializing the chassis                                                                                                    | **return:** chassis parameters | Initialize chassis (shared across all vehicle instances of the same type).                                 |
| event  | **init_chassis_script**      | const coid::charstr& **params** | **params**: Parameters for initializing the chassis                                                                                                    | **return:** chassis parameters | Initialize chassis (shared across all vehicle instances of the same type).                                 |
| event  | **update_actions_script**    | float **dt**<br/>const coid::range<int32>& **actbuf** | **dt**: Time step for the update<br>**actbuf**: Range of action buffers                                                                                            | - | Interface event for handling vehicle state before rendering(inputs, animating joints etc).               |
| event  | **engine**                   | bool **start** | **start**: Flag indicating whether to start or stop the engine                                                                                               | - | Start/stop engine.                                                                                        |
| event  | **ext_param**                | const coid::token& **name**<br/>const float* **value** | **name**: Name of the external parameter to set/get<br>**value**: Value to set for the external parameter                                                                    | new/existing param value | Set/get externally provided parameter.                                                                    |
| event  | **init_vehicle**             | bool **reload** | **reload**: Flag indicating whether to reload the vehicle                                                                                                      | - | Initialize vehicle.                                                                                       |
| event  | **destroy_vehicle**          | bool **reload** | **reload**: Flag indicating whether to reload the vehicle                                                                                                      | - | Vehicle is going to be destroyed or reloaded.                                                            |
| event  | **update_frame**             | float **dt**<br/>float **engine**<br/>float **brake**<br/>float **steering**<br/>float **parking** | **dt**: Time step for the update<br>**engine**: Engine status<br>**brake**: Brake status<br>**steering**: Steering angle<br>**parking**: Parking brake status                                                        | - | Update model instance for rendering each frame.                                                        |
| event  | **render_displays**          | float **dt** | **dt**: Time step for rendering                                                                                               | - | Render displays.                                                                                          |
| event  | **simulation_step**          | float **dt** | **dt**: Time step for the simulation                                                                                               | - | Update model instance 60 times per second (used for physics).                                             |
| event  | **force_bind_script_events** | None | -  | - | Force bind script events.                                                                                  |


See also the [[geomob|geometry object]] interface, for things to do with the underlying geometry object.

## Example

{{{
#!js
var axle2coef=1.0;

//invoked only the first time the model is loaded, or upon reload
function init_chassis(param)
{
  //optional: get extra parameters from the objdef file
  var par = eval(param);

  var wheelparam = {
    radius: 0.7,
    width: 0.45,
    suspension_max: 0.2,
    suspension_min: -0.35,
    suspension_stiffness: 5.0,
    damping_compression: 0.2,
    damping_relaxation: 0.12,
    slip: 0.8,
    roll_influence: 0.1
  };
  this.add_wheel_swing('halfaxle_l0', 'tire_l0', wheelparam);
  this.add_wheel_swing('halfaxle_r0', 'tire_r0', wheelparam);
  this.add_wheel_swing('halfaxle_l1', 'tire_l1', wheelparam);
  this.add_wheel_swing('halfaxle_r1', 'tire_r1', wheelparam);
  this.add_wheel_swing('halfaxle_l2', 'tire_l2', wheelparam);
  this.add_wheel_swing('halfaxle_r2', 'tire_r2', wheelparam);
  this.add_wheel_swing('halfaxle_l3', 'tire_l3', wheelparam);
  this.add_wheel_swing('halfaxle_r3', 'tire_r3', wheelparam);
  
  //compute steering coefficient for the second axle
  var body = this.get_geomob(0);
  var a0 = body.get_joint_local_pos(body.get_joint('tire_l0')).y;
  var a1 = body.get_joint_local_pos(body.get_joint('tire_l1')).y;
  var a2 = body.get_joint_local_pos(body.get_joint('tire_l2')).y;
  var a3 = body.get_joint_local_pos(body.get_joint('tire_l3')).y;
  var m = 0.5*(a2+a3);
  axle2coef = (a1-m)/(a0-m);
  
  //sounds
  this.load_sound("diesel-engine-start.ogg");
  this.load_sound("diesel-engine-idle.ogg");
  this.add_sound_emitter("halfaxle_l0");
  
  return {mass:14000};
}

//invoked for each new instance of the vehicle
function init_vehicle()
{
  this.snd = this.sound();
  this.snd.set_ref_distance(0, 9.0);

  this.started = 0;
}

function engine(start)
{
  if(start) {
    this.started=1;
    this.snd.play(0, 0, false, false);
  }
}


const EF = 27000.0;
const BF = 28000.0;
const maxkmh = 100;
const forceloss = EF / (0.2*maxkmh + 1);


//invoked each frame to handle inputs and animate the model
function update_frame(dt, engine, brake, steering)
{
  var kmh = this.speed()*3.6;
  
  //reduce engine force with speed (hack)
  var redux = engine>=0 ? 0.2 : 0.6;
  var esign = engine<0 ? -1 : 1;
  engine = EF*Math.abs(engine);
  var force = (esign>0) == (kmh>=0)
        ? engine/(redux*Math.abs(kmh) + 1)
        : engine;
  force -= forceloss;
  force = Math.max(0.0, Math.min(force, engine));
  engine = esign*force;


  steering *= 0.6;
  this.steer(0, steering);
  this.steer(1, steering);
  this.steer(2, steering*axle2coef);
  this.steer(3, steering*axle2coef);
  
  if(this.started>1)
    this.wheel_force(-1, engine);
  
  brake *= BF;
  this.wheel_brake(-1, brake);
  
  this.animate_wheels();
  
  if(this.started==1 && !this.snd.is_playing(0)) {
    this.started=2;
    this.snd.play(0, 1, true, false);
  }
  else if(this.started==2) {
    var pitch = Math.abs(kmh)/20.0;
    var g = kmh>0 ? Math.floor(pitch) : 0;
    var f = pitch - g;
    f += 0.5*g;
    this.snd.set_pitch(0, 0.5*f + 1.0);
  }
}
}}}

See [[Vehicle chassis parameters]] for getting further information about vehicle parameters.

