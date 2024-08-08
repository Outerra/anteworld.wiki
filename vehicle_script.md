# vehicle_script

This interface is used to define physics parameters and behavior for ground vehicles.

When the vehicle is created for the first time, the engine invokes the **init_chassis** event in the script. This is expected to define the vehicle construction, adding wheels and returning vehicle parameters. The **init_vehicle** event is invoked for each new instance of the vehicle (including the first one), and it can be used to define per-instance parameters. Fps camera position should be defined here.

For each frame, **update_frame** event is called. Inputs and model animation is supposed to be handled here. In current version engine provides three input values - gas pedal state, brake pedal state, and steering value. These values are provided in normalized ranges, and the script is expected to produce the physical values for engine force, braking force and steering angle for each wheel.


The vehicle interface defines the following methods and events:

## Methods

<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>const ot::objdef_params& get_objdef_params() const</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td> </td>
    <td><strong> return: </strong> objdef parameters </td> 
    <td> Get the objdef parameters associated with the vehicle </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool resolve_path(ot::path_rel_to ref, const coid::token& path, ifc_out coid::charstr& dst) const</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td><strong> ref </strong> - The reference path<br><strong> path </strong> - The relative path<br><strong> dst </strong> - The resolved path </td>
    <td><strong> return: </strong> false on argument error </td> 
    <td> Resolve relative path </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>iref&lt;ot::geomob&gt; get_geomob(int id = 0) const</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td><strong> id </strong> - Object ID</td>
    <td><strong> return: </strong> geomob object</td> 
    <td> Retrieve geomob </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool get_objdef_info(ifc_out ot::pkginfo::obj& info) const</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td><strong> info </strong> - Object definition information</td>
    <td><strong> return: </strong> objdef information</td> 
    <td> Retrieve objdef information </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>coid::token get_objdef_param(const coid::token& key, const coid::token& group = coid::token()) const</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td><strong> key </strong> - Key of the parameter<br><strong> group </strong> - Group of the parameter</td>
    <td><strong> return: </strong> parameter value</td> 
    <td> Retrieve parameter from objdef </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint get_collision_group(ifc_out uint* mask) const</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td><strong> mask </strong> - Optional mask value</td>
    <td><strong> return: </strong> collision group</td> 
    <td> Get the collision group </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_collision_group(uint group, uint mask) const</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td><strong> group </strong> - Collision group ID<br><strong> mask </strong> - Collision mask</td>
    <td></td> 
    <td> Set the collision group </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void fade(const coid::token& text) const</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td><strong> text </strong> - Message to post to the fading log</td>
    <td></td> 
    <td> Posts a message to the fading log </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>ot::ECameraMode get_camera_mode() const</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td></td>
    <td><strong> return: </strong> camera mode</td> 
    <td> Get the camera mode </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint64 get_custom_data_value() const</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td></td>
    <td><strong> return: </strong> custom data value</td> 
    <td> Get the custom data value </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float3 heading_pitch_roll() const</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td></td>
    <td><strong> return: </strong> heading/pitch/roll angles</td> 
    <td> Get heading/pitch/roll angles of the object in radians</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void extra_force(const float3& mpos, const float3& force, bool worldspace) const</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td><strong> mpos </strong> - Position <br> <strong> force </strong> - Force vector <br> <strong> worldspace </strong> - Indicates if the force is in world space or local space</td>
    <td></td> 
    <td> Add extra force to be applied to the object </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void extra_impulse(const float3& mpos, const float3& impulse, bool worldspace) const</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td><strong> mpos </strong> - Position<br><strong> impulse </strong> - Impulse vector<br><strong> worldspace </strong> - Indicates if the impulse is in world space or local space</td>
    <td></td> 
    <td> Apply extra force impulse (force * dt), one-time impulse, non-persistent </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint get_joint_id(const coid::token& name) const</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td><strong> name </strong> - Name of the joint</td>
    <td><strong> return: </strong> joint/bone ID</td> 
    <td> Get the joint/bone id for given bone name </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint get_mesh_id(const coid::token& name, uint8 lod_group = 0xff, uint8 mat_group = 0xff) const</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td><strong> name </strong> - Name of the mesh<br><strong> lod_group </strong> - LOD group index <br><strong> mat_group </strong> - Material group index</td>
    <td><strong> return: </strong> mesh ID</td> 
    <td> Gets the mesh id </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void fire(const float3& pos, const float3& dir, float speed, float caliber, const float3& color, uint joint = pkg::InvalidBoneId) const</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td><strong> pos </strong> - Position<br><strong> dir </strong> - Direction<br><strong> speed </strong> - Speed<br><strong> caliber </strong> - Caliber<br><strong> color </strong> - Color<br><strong> joint </strong> - Joint ID</td>
    <td></td> 
    <td> Fire a colored plasma projectile </td>
  <tr>
    <td colspan="3">
    </td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void explode_ground(const ot::ground_explosion& ge) const</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td><strong> ge </strong> - Ground explosion parameters</td>
    <td></td> 
    <td> Explode ground at model position </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float elevation_test(const float3& pos, float maxdist, float negdist = -FLT_MIN, uint joint = pkg::InvalidBoneId) const</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td><strong> pos </strong> - Position<br><strong> maxdist </strong> - Maximum distance<br><strong> negdist </strong> - Negative distance <br><strong> joint </strong> - Joint ID</td>
    <td><strong> return: </strong> height above terrrain or >= maxdist if no hit, <= negdist if under terrain</td> 
    <td> Elevation test </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float elevation_test_ext(const float3& pos, float maxdist, float negdist = -FLT_MIN, uint joint = pkg::InvalidBoneId, ot::elevation_test_result& info)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>pos</strong> - Position<br>
      <strong>maxdist</strong> - Maximum distance<br>
      <strong>negdist</strong> - Negative distance<br>
      <strong>joint</strong> - Joint ID<br>
      <strong>info</strong> - Result information
    </td>
    <td><strong>return:</strong> height above terrain or >= maxdist if no hit, <= negdist if under terrain</td>
    <td>Elevation test with extended info</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float ray_test(const float3& pos, const float3& dir, float maxdist, float negdist = -FLT_MIN, ot::hitpoint* hp = 0, ot::hit_flags hpflags = {.hit = true, .normal = true}, uint joint = pkg::InvalidBoneId)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>pos</strong> - Position<br>
      <strong>dir</strong> - Direction<br>
      <strong>maxdist</strong> - Maximum distance<br>
      <strong>negdist</strong> - Negative distance<br>
      <strong>hp</strong> - Hit point<br>
      <strong>hpflags</strong> - Hit flags<br>
      <strong>joint</strong> - Joint ID
    </td>
    <td><strong>return:</strong> intersection distance or >= maxdist if no hit, <= negdist if under terrain</td>
    <td>Test if ray from model intersects with terrain</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>iref<ot::object> object_test(const float3& pos, const float3& dir, float maxdist, ot::hitpoint* hp = 0, ot::hit_flags hpflags = {.hit = true, .normal = true, .objects = true, .dynamic = true, .selftest = false}, uint joint)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>pos</strong> - Starting position<br>
      <strong>dir</strong> - Ray direction<br>
      <strong>maxdist</strong> - Maximum distance of the ray<br>
      <strong>hp</strong> - Pointer to hitpoint structure<br>
      <strong>hpflags</strong> - Hit flags<br>
      <strong>joint</strong> - Joint ID
    </td>
    <td><strong>return:</strong> object hit</td>
    <td>Test if ray from model hits an object</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void attach_object(const iref<ot::object>& obj, uint joint_id, const float3& pos, const quat& rot, uint custom_id)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>obj</strong> - Object to attach<br>
      <strong>joint_id</strong> - Joint ID to attach to<br>
      <strong>pos</strong> - Position of attachment<br>
      <strong>rot</strong> - Rotation of attachment<br>
      <strong>custom_id</strong> - Custom ID for the attachment
    </td>
    <td></td>
    <td>Attach object</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>iref<ot::object> detach_object(uint custom_id, bool activate)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>custom_id</strong> - Custom ID of the object to detach<br>
      <strong>activate</strong> - Flag to activate the detached object
    </td>
    <td><strong>return:</strong> detached object, if found</td>
    <td>Detach specified object</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool detach_ot_object(const iref<ot::object>& object, bool activate)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>object</strong> - Object to detach<br>
      <strong>activate</strong> - Flag to activate the detached object
    </td>
    <td><strong>return:</strong> true if successful</td>
    <td>Detach specified object</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_fps_camera_pos(const float3& pos, uint joint_id = UMAX32, ot::EJointRotationMode joint_rotation = ot::JointRotModeEnable)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>pos</strong> - Position to set<br>
      <strong>joint_id</strong> - Joint ID for position adjustment<br>
      <strong>joint_rotation</strong> - Joint rotation mode
    </td>
    <td></td>
    <td>Set model space position for FPS camera</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_fps_camera_rot(const quat& rot, ot::ERotationMode mouse_rotation)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>rot</strong> - Rotation quaternion<br>
      <strong>mouse_rotation</strong> - Mouse rotation mode
    </td>
    <td></td>
    <td>Set model space rotation frame</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_fps_camera_fov(float hfov, float vfov = 0)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>hfov</strong> - Horizontal field of view<br>
      <strong>vfov</strong> - Vertical field of view
    </td>
    <td></td>
    <td>Set FOV to chassis FPS preset and also to the current camera if vehicle is entered and FPC camera is active</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float3 get_fps_camera_pos()</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> camera position</td>
    <td>Get current FPS camera position</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>quat get_fps_camera_rot(bool base = false)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>base</strong> - Indicates if the rotation is base or relative</td>
    <td><strong>return:</strong> camera rotation</td>
    <td>Get current FPS camera rotation in model space</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float2 get_fps_camera_fov()</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> camera FOV</td>
    <td>Get FPS camera preset FOV for this chassis</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_fps_camera_ypr(float yaw, float pitch, float roll, ot::ERotationMode mouse_rotation)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>yaw</strong> - Yaw angle<br>
      <strong>pitch</strong> - Pitch angle<br>
      <strong>roll</strong> - Roll angle<br>
      <strong>mouse_rotation</strong> - Mouse rotation mode
    </td>
    <td></td>
    <td>Set model space orientation for FPS camera</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float3 get_fps_camera_ypr(bool base = false)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>base</strong> - Indicates if the angles are base or relative</td>
    <td><strong>return:</strong> yaw/pitch/roll angles</td>
    <td>Get current yaw/pitch/roll angles of the camera in model space</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool set_fps_camera_tracking_point(const double3& target, bool level_horizon)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>target</strong> - Target position<br>
      <strong>level_horizon</strong> - Flag to level the horizon
    </td>
    <td></td>
    <td>Enable tracking of world point</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool set_fps_camera_tracking(bool level_horizon)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>level_horizon</strong> - Flag to level the horizon</td>
    <td></td>
    <td>Enable tracking of the current world point (in screen center)</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool set_fps_camera_tracking_off()</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>Disable tracking</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>iref<ot::sndgrp> sound()</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> ot::snd_group interface</td>
    <td>Get sound interface</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>int register_handler_ext(const coid::token& name, uint group = 0)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>name</strong> - Action name<br>
      <strong>group</strong> - Action group
    </td>
    <td><strong>return:</strong> slot id or -1 on fail</td>
    <td>Register action handler for an existing knob</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>int register_event_ext(const coid::token& name, bool release_event, uint group)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>name</strong> - Action name<br>
      <strong>release_event</strong> - Flag for release event<br>
      <strong>group</strong> - Action group
    </td>
    <td><strong>return:</strong> slot id or -1 on fail</td>
    <td>Register event action handler</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>int register_axis_ext(const coid::token& name, const ot::ramp_params& ramp, uint group = 0)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>name</strong> - Action name<br>
      <strong>ramp</strong> - Ramp parameters<br>
      <strong>group</strong> - Action group
    </td>
    <td><strong>return:</strong> slot id or -1 on fail</td>
    <td>Register axis action handler</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>int register_handler(const coid::token& name, ot::fn_event_action&& handler, int handler_id, uint group)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>name</strong> - Action name<br>
      <strong>handler</strong> - Event handler<br>
      <strong>handler_id</strong> - Handler ID<br>
      <strong>group</strong> - Action group
    </td>
    <td><strong>return:</strong> slot id or -1 on fail</td>
    <td>Register input action for an existing knob</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>int register_handler_default(const coid::token& name, ot::fn_event_action&& handler, const ot::ramp_params& def_ramp, int handler_id, const float* def_val, uint group)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>name</strong> - Action name<br>
      <strong>handler</strong> - Event handler<br>
      <strong>def_ramp</strong> - Default ramp parameters<br>
      <strong>handler_id</strong> - Handler ID<br>
      <strong>def_val</strong> - Default value<br>
      <strong>group</strong> - Action group
    </td>
    <td><strong>return:</strong> slot id or -1 on fail</td>
    <td>Register input action for an existing knob with default ramp and value</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>int register_event(const coid::token& name, ot::fn_event_action&& handler, bool release_event, int handler_id, uint group)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>name</strong> - Action name<br>
      <strong>handler</strong> - Event handler<br>
      <strong>release_event</strong> - Flag for release event<br>
      <strong>handler_id</strong> - Handler ID<br>
      <strong>group</strong> - Action group
    </td>
    <td><strong>return:</strong> slot id or -1 on fail</td>
    <td>Register input event action</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>int register_axis(const coid::token& name, ot::fn_axis_action&& handler, const ot::ramp_params& ramp, int handler_id, uint group)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>name</strong> - Action name<br>
      <strong>handler</strong> - Axis handler<br>
      <strong>ramp</strong> - Ramp parameters<br>
      <strong>handler_id</strong> - Handler ID<br>
      <strong>group</strong> - Action group
    </td>
    <td><strong>return:</strong> slot id or -1 on fail</td>
    <td>Register input axis action</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void pause_emitter(uint emitter, bool pause)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>emitter</strong> - Emitter ID<br>
      <strong>pause</strong> - Pause flag
    </td>
    <td></td>
    <td>Pause emitter</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint load_sound(const coid::token& filename)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>filename</strong> - Name of the sound file</td>
    <td><strong>return:</strong> sound id</td>
    <td>Load sound</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint add_sound_emitter(const coid::token& joint, int type = 0, float ref_distance = 0)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>joint</strong> - Joint token<br>
      <strong>type</strong> - Type of the sound emitter<br>
      <strong>ref_distance</strong> - Reference distance for sound attenuation
    </td>
    <td><strong>return:</strong> sound emitter id</td>
    <td>Attach sound emitter to a model joint, by name</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint add_sound_emitter_id(uint joint_id, int type = 0, float ref_distance = 0)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>joint_id</strong> - Joint ID<br>
      <strong>type</strong> - Type of the sound emitter<br>
      <strong>ref_distance</strong> - Reference distance for sound attenuation
    </td>
    <td></td>
    <td>Attach sound emitter to a model joint, by ID</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_interior_sound_attenuation(float att)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>att</strong> - Attenuation value for sounds coming from outside</td>
    <td></td>
    <td>Set attenuation for sounds coming from outside</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void fetch_controls(coid::dynarray32<int32>& buf, bool append)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>buf</strong> - Buffer for storing fetched controls<br>
      <strong>append</strong> - Flag to append to existing buffer
    </td>
    <td></td>
    <td>Fetch controls</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void apply_controls(const int32* cmd, uint ncmds)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>cmd</strong> - Array of control commands<br>
      <strong>ncmds</strong> - Number of commands
    </td>
    <td></td>
    <td>Apply controls</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void open(int openid, ot::kbd_modifier modifiers)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>openid</strong> - ID of the open door command<br>
      <strong>modifiers</strong> - Keyboard modifiers
    </td>
    <td></td>
    <td>Insert an open door command</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>coref<ot::component::animator> get_animator()</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>returns:</strong> animator component</td>
    <td>Get animator component</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>int add_wheel(const coid::token& wheel_pivot, const ot::wheel& tp)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>wheel_pivot</strong> - Pivot token for the wheel<br>
      <strong>tp</strong> - Wheel parameters
    </td>
    <td><strong>return:</strong> wheel id</td>
    <td>Add wheel with vertical suspension</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>int add_wheel_swing(const coid::token& axle_pivot, const coid::token& wheel_pivot, const ot::wheel& tp)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>axle_pivot</strong> - Pivot token for the axle<br>
      <strong>wheel_pivot</strong> - Pivot token for the wheel<br>
      <strong>tp</strong> - Wheel parameters
    </td>
    <td><strong>return:</strong> wheel id</td>
    <td>Add wheel on half-axle swing suspension</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>int add_track(const coid::token& linkurl, uint nlinks, float x_pos, const coid::dynarray<uint>& wheels, const coid::token& joint = coid::token())</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>linkurl</strong> - URL for the track<br>
      <strong>nlinks</strong> - Number of links<br>
      <strong>x_pos</strong> - Position along x-axis<br>
      <strong>wheels</strong> - Array of wheel IDs<br>
      <strong>joint</strong> - Joint token
    </td>
    <td><strong>return:</strong> track id</td>
    <td>Define tracks</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void steer(int wheel, float angle)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>wheel</strong> - Wheel ID<br>
      <strong>angle</strong> - Steering angle in radians
    </td>
    <td></td>
    <td>Steer wheel by setting angle</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void wheel_force(int wheel, float engine)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>wheel</strong> - Wheel ID<br>
      <strong>engine</strong> - Propelling force
    </td>
    <td></td>
    <td>Apply propelling force on wheel(s)</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void wheel_brake(int wheel, float brake)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>wheel</strong> - Wheel ID<br>
      <strong>brake</strong> - Brake force
    </td>
    <td></td>
    <td>Apply brake force on wheel(s)</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void wheel(int wheel, ifc_out ot::wheel_data& wd)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>wheel</strong> - Wheel index<br>
      <strong>wd</strong> - Output variable for wheel data
    </td>
    <td></td>
    <td>Get run-time wheel data</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool on_ground()</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> true if at least one wheel has ground contact</td>
    <td>Return true if at least one wheel has ground contact</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float speed()</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> current ground speed [m/s]</td>
    <td>Get current ground speed [m/s]</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void velocity(bool model_space, ifc_out float3& linear, ifc_out float3& angular)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>model_space</strong> - Flag indicating whether the velocity should be in model space or world space<br>
      <strong>linear</strong> - Output variable for linear velocity<br>
      <strong>angular</strong> - Output variable for angular velocity
    </td>
    <td></td>
    <td>Current vector speeds in model or world coordinate system [m/s]</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float max_tire_speed()</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> contact speed of the fastest turning tire</td>
    <td>Contact speed of the fastest turning tire</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float max_rpm()</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> max RPM of any wheel</td>
    <td>Max RPM of any wheel</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void animate_wheels()</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>Articulate wheel joints according to the current state</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void show_tracks(bool show, int track_id = -1)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>show</strong> - Flag indicating whether to show or hide the tracks<br>
      <strong>track_id</strong> - ID of the track to show/hide
    </td>
    <td></td>
    <td>Show or hide the tracks</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint differential_lock(uint flags, bool toggle)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>flags</strong> - Flags indicating the state of the differential lock<br>
      <strong>toggle</strong> - Flag to toggle the differential lock state
    </td>
    <td><strong>return:</strong> new state</td>
    <td>Set differential lock state</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_mass(float m, const float3* inertia)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>m</strong> - Current vehicle mass<br>
      <strong>inertia</strong> - Optional inertia tensor
    </td>
    <td></td>
    <td>Set current vehicle mass</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float get_mass()</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> current mass value</td>
    <td>Get current vehicle mass</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float get_inv_mass(ifc_out float3x3* inv_inertia)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td> <strong>inv_inertia</strong> - optional, out - inverse local inertia tensor of the body</td>
    <td><strong>return:</strong> reciprocal mass (1.0/mass)</td>
    <td>Get the reciprocal mass (1.0/mass)</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float3 com_offset()</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> current offset from model pivot to center of mass</td>
    <td>Get current offset from model pivot to center of mass</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_com_offset(const float3& offset)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>offset</strong> - Offset to set as the center of mass</td>
    <td></td>
    <td>Set center of mass offset</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float articulated_angle(int part)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td> <strong>part</strong> - Part index </td>
    <td><strong>return:</strong> articulated_angle</td>
    <td>Get articulated angle</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool in_water()</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> true if vehicle is at least partially alleviated by water</td>
    <td>Get information, if vehicle is at least partially alleviated by water</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float water_density()</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> local water density kg/m^3</td>
    <td>Get local water density kg/m^3</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float water_line()</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> water line height above bottom bound for current mass</td>
    <td>Get water line height above bottom bound for current mass</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_hover(float hover)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>hover</strong> - Hover height to set </td>
    <td></td>
    <td>Set hover height</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float get_wheel_param(int wheel, const coid::token& name)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>wheel</strong> - Wheel index<br>
      <strong>name</strong> - Name of the parameter to get value for
    </td>
    <td><strong>return:</strong> wheel parameter value</td>
    <td>Get wheel parameter value</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_wheel_param(int wheel, const coid::token& name, float value)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>wheel</strong> - Wheel index<br>
      <strong>name</strong> - Name of the parameter to set value for<br>
      <strong>value</strong> - Value to set for the parameter
    </td>
    <td></td>
    <td>Set wheel parameter value</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float get_wheel_radius(int wheel, bool original)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>wheel</strong> - Wheel index<br>
      <strong>original</strong> - Flag indicating whether to get the original radius or the current (scaled) radius
    </td>
    <td><strong>return:</strong> tire radius</td>
    <td>Get tire radius</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_wheel_radius(int wheel, float rad)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>wheel</strong> - Wheel index<br>
      <strong>rad</strong> - Radius to set for the wheel
    </td>
    <td></td>
    <td>Set wheel radius</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_axle_params(int wheel, const float2& zcs, float minz, float len)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>wheel</strong> - Wheel index<br>
      <strong>zcs</strong> - Coordinates of the center of the wheel (zcs.x: static, zcs.y: dynamic)<br>
      <strong>minz</strong> - Minimum compression length<br>
      <strong>len</strong> - Axle length
    </td>
    <td></td>
    <td>Set axle parameters</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void get_axle_params(int wheel, ifc_out float2& zcs, ifc_out float& minz, ifc_out float& len)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>wheel</strong> - Wheel index<br>
      <strong>zcs</strong> - Output variable for the coordinates of the center of the wheel (zcs.x: static, zcs.y: dynamic)<br>
      <strong>minz</strong> - Output variable for the minimum compression length<br>
      <strong>len</strong> - Output variable for the axle length
    </td>
    <td></td>
    <td>Get axle parameters</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>
</table>

## Events

<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual ot::chassis_params init_chassis(const coid::charstr& params)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>params</strong> - Parameters for initializing the chassis</td>
    <td><strong>return:</strong> chassis parameters</td>
    <td>Initialize chassis (shared across all vehicle instances of the same type)</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual ot::chassis_params init_chassis_script(const coid::charstr& params)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>params</strong> - Parameters for initializing the chassis </td>
    <td><strong>return:</strong> chassis parameters</td>
    <td>Initialize chassis (shared across all vehicle instances of the same type)</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual void update_actions_script(float dt, const coid::range<int32>& actbuf)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>dt</strong> - Time step for the update<br>
      <strong>actbuf</strong> - Range of action buffers
    </td>
    <td></td>
    <td>Interface event for handling vehicle state before rendering (inputs, animating joints etc)</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual void engine(bool start)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>start</strong> - Flag indicating whether to start or stop the engine </td>
    <td></td>
    <td>Start/stop engine</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual float ext_param(const coid::token& name, const float* value)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>name</strong> - Name of the external parameter to set/get<br>
      <strong>value</strong> - Value to set for the external parameter
    </td>
    <td><strong>return:</strong> new/existing param value</td>
    <td>Set/get externally provided parameter</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual void init_vehicle(bool reload)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>reload</strong> - Flag indicating whether to reload the vehicle </td>
    <td></td>
    <td>Initialize vehicle</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual void destroy_vehicle(bool reload)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>reload</strong> - Flag indicating whether to reload the vehicle</td>
    <td></td>
    <td>Vehicle is going to be destroyed or reloaded</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual void update_frame(float dt, float engine, float brake, float steering, float parking)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>dt</strong> - Time step for the update<br>
      <strong>engine</strong> - Engine status<br>
      <strong>brake</strong> - Brake status<br>
      <strong>steering</strong> - Steering angle<br>
      <strong>parking</strong> - Parking brake status
    </td>
    <td></td>
    <td>Update model instance for rendering each frame</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual void render_displays(float dt)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>dt</strong> - Time step for rendering </td>
    <td></td>
    <td>Render displays</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual void simulation_step(float dt)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>dt</strong> - Time step for the simulation</td>
    <td></td>
    <td>Update model instance 60 times per second (used for physics)</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual void force_bind_script_events()</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>Force bind script events</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>
</table> 


See also [[geomob interface]] and [[Vehicle chassis parameters]] for further information.

You can see the usage of this interface in the following tutorials, based on your programming language preference
* [[Tutorial 1 ‐ car (Cpp)]]
* [[Tutorial 1 ‐ car (JavaScript)]]
* [[Tutorial 1 ‐ car (Lua)]]