### Methods

<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>const ot::objdef_params& get_objdef_params() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> objdef parameters</td>
    <td>Get the objdef parameters associated with the vehicle</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool resolve_path(ot::path_rel_to ref, const coid::token& path, ifc_out coid::charstr& dst) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>ref:</strong> The reference path<br><strong>path:</strong> The relative path<br><strong>dst:</strong> The resolved path</td>
    <td><strong>return:</strong> false on argument error</td>
    <td>Resolve relative path</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>iref&lt;ot::geomob&gt; get_geomob(int id = 0) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>id:</strong> Object ID</td>
    <td><strong>return:</strong> geomob object</td>
    <td>Get geomob</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool get_objdef_info(ifc_out ot::pkginfo::obj& info) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>info:</strong> Object definition information</td>
    <td><strong>return:</strong> objdef information</td>
    <td>Get objdef information</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>(coid::token get_objdef_param(const coid::token& key, const coid::token& group = coid::token()) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>key:</strong> Key of the parameter<br><strong>group:</strong> Group of the parameter</td>
    <td><strong>return:</strong> parameter value</td>
    <td>Get parameter from objdef</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint get_collision_group(ifc_out uint* mask) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>mask:</strong> Optional mask value</td>
    <td><strong>return:</strong> collision group</td>
    <td>Get the collision group</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_collision_group(uint group, uint mask);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>group:</strong> Collision group ID<br>
      <strong>mask:</strong> Collision mask
    </td>
    <td></td>
    <td>Set the collision group</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void fade(const coid::token& text) const;</pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>text:</strong> Message to post to the fading log
    </td>
    <td></td>
    <td>Posts a message to the fading log</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>ot::ECameraMode get_camera_mode() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> camera mode</td>
    <td>Get the camera mode</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint64 get_custom_data_value() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> custom data value</td>
    <td>Get the custom data value</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float3 heading_pitch_roll() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> float3</td>
    <td>Get heading/pitch/roll angles of the object in radians</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void extra_force(const float3& mpos, const float3& force, bool worldspace = false);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>mpos:</strong> Model-space position to act on<br>
      <strong>force:</strong> Model or world-space force vector<br>
      <strong>worldspace:</strong> True for world-space force vector
    </td>
    <td></td>
    <td>Add extra force to be applied to the object</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void extra_impulse(const float3& mpos, const float3& impulse, bool worldspace = false);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>mpos:</strong> Model-space position to act on<br>
      <strong>impulse:</strong> Model or world-space force impulse vector<br>
      <strong>worldspace:</strong> True for world-space force vector
    </td>
    <td></td>
    <td>Apply extra force impulse (force * dt), one-time impulse, non-persistent</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint get_joint_id(const coid::token& name) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>name:</strong> Bone name
    </td>
    <td><strong>return:</strong> joint/bone id or -1 if doesn't exist</td>
    <td>Get joint/bone id for given bone name</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint get_mesh_id(const coid::token& name, uint8 lod_group = 0xff, uint8 mat_group = 0xff) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>name:</strong> Mesh name<br>
      <strong>lod_group:</strong> LOD group for given base name<br>
      <strong>mat_group:</strong> Material group for given base name
    </td>
    <td><strong>return:</strong> mesh id for given params or -1 if doesn't exist</td>
    <td>Get mesh id for given params or -1 if doesn't exist</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void fire(const float3& pos, const float3& dir, float speed, float caliber, const float3& color, uint joint = pkg::InvalidBoneId);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>pos:</strong> Model-space launch position<br>
      <strong>dir:</strong> Model-space launch direction<br>
      <strong>speed:</strong> Firing velocity in m/s<br>
      <strong>caliber:</strong> Diameter of the ray [m]<br>
      <strong>color:</strong> Plasma color<br>
      <strong>joint:</strong> Bone id to attach to
    </td>
    <td></td>
    <td>Fire a colored plasma thing</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void explode_ground(const ot::ground_explosion& ge);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>ge:</strong> Explosion parameters
    </td>
    <td></td>
    <td>Explode ground at model position</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float elevation_test(const float3& pos, float maxdist, float negdist = -FLT_MIN, uint joint = pkg::InvalidBoneId) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>pos:</strong> Model-space position<br>
      <strong>maxdist:</strong> Max distance/height to check<br>
      <strong>negdist:</strong> Max negative distance to test<br>
      <strong>joint:</strong> Bone id to be relative to
    </td>
    <td><strong>return:</strong> height above terrain or >= maxdist if no hit, <= negdist if under terrain</td>
    <td>Elevation test</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float elevation_test_ext(const float3& pos, float maxdist, float negdist = -FLT_MIN, ifc_out ot::hitpoint* hp = 0, ot::hit_flags hpflags = {.hit = true, .normal = true}, uint joint = pkg::InvalidBoneId) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>pos:</strong> Model-space position<br>
      <strong>maxdist:</strong> Max distance/height to check<br>
      <strong>negdist:</strong> Max negative distance to test<br>
      <strong>hp:</strong> Hitpoint result<br>
      <strong>hpflags:</strong> Query flags<br>
      <strong>joint:</strong> Bone id to be relative to
    </td>
    <td><strong>return:</strong> height above terrain or >= maxdist if no hit, <= negdist if under terrain</td>
    <td>Elevation test with extended info</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float ray_test(const float3& pos, const float3& dir, float maxdist, float negdist = -FLT_MIN, ifc_out ot::hitpoint* hp = 0, ot::hit_flags hpflags = {.hit = true, .normal = true}, uint joint = pkg::InvalidBoneId) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>pos:</strong> Model-space (or bone-space) position<br>
      <strong>dir:</strong> Model-space (or bone-space) ray direction<br>
      <strong>maxdist:</strong> Max distance/height to check<br>
      <strong>negdist:</strong> Max negative distance to test<br>
      <strong>hp:</strong> Hitpoint result<br>
      <strong>hpflags:</strong> Query flags<br>
      <strong>joint:</strong> Bone id to be relative to
    </td>
    <td><strong>return:</strong> intersection distance or >= maxdist if no hit, <= negdist if under terrain</td>
    <td>Test if ray from model intersects with terrain</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>iref&lt;ot::object&gt; object_test(const float3& pos, const float3& dir, float maxdist, ifc_out ot::hitpoint* hp = 0, ot::hit_flags hpflags = {.hit = true, .normal = true, .objects = true, .dynamic = true, .selftest = false}, uint joint = pkg::InvalidBoneId) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>pos:</strong> Model-space (or bone-space) position<br>
      <strong>dir:</strong> Model-space (or bone-space) ray direction<br>
      <strong>maxdist:</strong> Max ray distance to check<br>
      <strong>hp:</strong> Hitpoint result<br>
      <strong>hpflags:</strong> Query flags<br>
      <strong>joint:</strong> Bone id to be relative to
    </td>
    <td><strong>return:</strong> object hit</td>
    <td>Test if ray from model hits an object</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void attach_object(const iref&lt;ot::object&gt;& obj, uint joint_id, const float3& pos, const quat& rot, uint custom_id);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>obj:</strong> Object to attach<br>
      <strong>joint_id:</strong> Bone id<br>
      <strong>pos:</strong> Relative attachment offset<br>
      <strong>rot:</strong> Relative attachment rotation<br>
      <strong>custom_id:</strong> ID to identify the attached object when detaching
    </td>
    <td></td>
    <td>Attach object</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>iref&lt;ot::object&gt; detach_object(uint custom_id, bool activate);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>custom_id:</strong> ID set previously by attach_geom<br>
      <strong>activate:</strong> Activate object (if it's not a static one)
    </td>
    <td><strong>return:</strong> detached object, if found</td>
    <td>Detach specified object</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>iref&lt;ot::object&gt; get_attached_to() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
    </td>
    <td><strong>return:</strong> the object this object is attached to or nullptr if this object is free</td>
    <td>Get object we are attached to</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool detach_ot_object(const iref&lt;ot::object&lg;& object, bool activate);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>object:</strong> Attached object<br>
      <strong>activate:</strong> Activate object (if it's not a static one)
    </td>
    <td><strong>return:</strong> true if successful</td>
    <td>Detach specified object</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_fps_camera_pos(const float3& pos, uint joint_id = UMAX32, ot::EJointRotationMode joint_rotation = ot::JointRotModeEnable);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>pos:</strong> Model space position<br>
      <strong>joint_id:</strong> Joint ID<br>
      <strong>joint_rotation:</strong> Joint rotation mode
    </td>
    <td></td>
    <td>Set model space position for FPS camera</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_fps_camera_rot(const quat& rot, ot::ERotationMode mouse_rotation);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>rot:</strong> Model space rotation<br>
      <strong>mouse_rotation:</strong> Mouse rotation mode: 0 freeze, 1 reset & disable, 2 enable, 3 reset & enable
    </td>
    <td></td>
    <td>Set model space rotation frame</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_fps_camera_fov(float hfov, float vfov = 0);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>hfov:</strong> Horizontal FOV in degrees, 0 to reset to the default one<br>
      <strong>vfov:</strong> Optional vertical FOV in degrees, otherwise computed from aspect ratio
    </td>
    <td></td>
    <td>Set FOV to chassis FPS preset and current camera if vehicle is entered and FPS camera is active</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float3 get_fps_camera_pos() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> current FPS camera position</td>
    <td>Get current FPS camera position</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>quat get_fps_camera_rot(bool base = false) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>base:</strong> True for the base orientation frame, false for current camera orientation as altered by mouse
    </td>
    <td><strong>return:</strong> current FPS camera rotation in model space</td>
    <td>Get current FPS camera rotation in model space</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float2 get_fps_camera_fov() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> FPS camera preset FOV for this chassis</td>
    <td>Get FPS camera preset FOV for this chassis</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_fps_camera_ypr(float yaw, float pitch, float roll, ot::ERotationMode mouse_rotation);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>yaw:</strong> Yaw angle in radians, positive values to the right<br>
      <strong>pitch:</strong> Pitch angle in radians, positive up<br>
      <strong>roll:</strong> Roll angle in radians, positive clockwise<br>
      <strong>mouse_rotation:</strong> Mouse rotation mode: 0 freeze, 1 reset & disable, 2 enable, 3 reset & enable
    </td>
    <td></td>
    <td>Set model space orientation for FPS camera</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float3 get_fps_camera_ypr(bool base = false) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>base:</strong> True for the base orientation frame, false for current camera orientation as altered by mouse
    </td>
    <td><strong>return:</strong> current yaw/pitch/roll angles of the camera in model space in radians</td>
    <td>Get current yaw/pitch/roll angles of the camera in model space</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool set_fps_camera_tracking_point(const double3& target, bool level_horizon);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>target:</strong> ECEF coordinates of the point<br>
      <strong>level_horizon:</strong> Align horizon level with gravity
    </td>
    <td></td>
    <td>Sets a tracking point as FPS camera orientation</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool set_fps_camera_tracking(bool level_horizon);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>level_horizon:</strong> Keep horizon level (roll the camera)
    </td>
    <td><strong>return:</strong> true if tracking was enabled, false if center wasn't on terrain or the current camera mode is not FPS</td>
    <td>Enable tracking of the current world point (in screen center)</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool set_fps_camera_tracking_off();</code></pre>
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
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>iref&lt;ot::sndgrp&gt; sound();</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> of::snd_group interface</td>
    <td>Get sound interface</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>int register_handler_ext(const coid::token& name, uint group = 0);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>name:</strong> Hierarchic action name, file/group/action<br>
      <strong>group:</strong> Activation group where the action is assigned (can be enabled/disabled together)
    </td>
    <td><strong>return:</strong> slot id or -1 on fail</td>
    <td>Register action handler for an existing knob</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>int register_event_ext(const coid::token& name, bool release_event, uint group = 0);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>name:</strong> Hierarchic action name, file/group/action<br>
      <strong>release_event:</strong> True if handler should also receive release events (if bound to key)<br>
      <strong>group:</strong> Activation group where the action is assigned (can be enabled/disabled together)
    </td>
    <td><strong>return:</strong> slot id or -1 on fail</td>
    <td>Register event action handler</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>int register_axis_ext(const coid::token& name, const ot::ramp_params& ramp, uint group = 0);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>name:</strong> Hierarchic action name, file/group/action<br>
      <strong>ramp:</strong> Value limiter parameters (ignored for buttons)<br>
      <strong>group:</strong> Activation group where the action is assigned (can be enabled/disabled together)
    </td>
    <td><strong>return:</strong> slot id or -1 on fail</td>
    <td>Register axis action handler</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>int register_handler(const coid::token& name, ot::fn_event_action&& handler, int handler_id = 0, uint group = 0);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>name:</strong> Hierarchic action name<br>
      <strong>handler:</strong> Handler for changed value<br>
      <strong>handler_id:</strong> Optional extra data for the handler<br>
      <strong>group:</strong> Activation group where the action is assigned (can be enabled/disabled together)
    </td>
    <td><strong>return:</strong> slot id or -1 on fail</td>
    <td>Register input action for an existing knob, create new using def_ramp if doesn't exist</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>int register_handler_default(const coid::token& name, ot::fn_event_action&& handler, const ot::ramp_params& def_ramp, int handler_id = 0, const float* def_val = nullptr, uint group = 0);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>name:</strong> Hierarchic action name<br>
      <strong>handler:</strong> Handler for changed value<br>
      <strong>def_ramp:</strong> Action options to use if knob wasn't found, if nullptr do not create<br>
      <strong>handler_id:</strong> Optional extra data for the handler<br>
      <strong>def_val:</strong> Optional default action value<br>
      <strong>group:</strong> Activation group where the action is assigned (can be enabled/disabled together)
    </td>
    <td><strong>return:</strong> slot id or -1 on fail</td>
    <td>Register input action for an existing knob, if doesn't exist create new if def_ramp</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>int register_axis_handler(const coid::token& name, ot::fn_axis_action&& handler, const ot::ramp_params& ramp, int handler_id = 0, const float* def_val = nullptr, uint group = 0);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>name:</strong> Hierarchic action name<br>
      <strong>handler:</strong> Optional handler for changed value<br>
      <strong>handler_id:</strong> Optional extra data for the handler<br>
      <strong>def_val:</strong> Optional default action value<br>
      <strong>ramp:</strong> Value limiter parameters<br>
      <strong>group:</strong> Activation group where the action is assigned (can be enabled/disabled together)
    </td>
    <td><strong>return:</strong> slot id or -1 on fail</td>
    <td>Register input action sending events on value change (full state button and axis)</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>int register_event_handler(const coid::token& name, ot::fn_event_action&& handler, int handler_id = 0, uint group = 0, uint extra_channels = 0);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>name:</strong> Hierarchic action name<br>
      <strong>handler:</strong> Optional handler for changed value<br>
      <strong>handler_id:</strong> Optional extra data for the handler<br>
      <strong>extra_channels:</strong> Number of extra channels that are handled (multiple engines etc)<br>
      <strong>group:</strong> Activation group where the action is assigned (can be enabled/disabled together)
    </td>
    <td><strong>return:</strong> slot id or -1 on fail</td>
    <td>Register input action sending events on button press (value > 0)</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void action_group(uint group, bool activate);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>group:</strong> Group ID<br>
      <strong>activate:</strong> Activate/deactivate the group
    </td>
    <td></td>
    <td>Activate or deactivate given action group</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_center_value(int action, float center);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>action:</strong> Action ID<br>
      <strong>center:</strong> Center value, will be clamped to minval..maxval range
    </td>
    <td></td>
    <td>Set the value to center to, default 0</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_action_value(int action, float value, bool hold);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>action:</strong> Action ID<br>
      <strong>value:</strong> Action value, will be clamped to minval..maxval range<br>
      <strong>hold:</strong> True if the value should be held (disabled centering)
    </td>
    <td></td>
    <td>Set action value</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_instant_action_value(int action, float value, bool notify);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>action:</strong> Action ID<br>
      <strong>value:</strong> Action value, will be clamped to minval..maxval range<br>
      <strong>notify:</strong> Invoke/don't invoke the handler
    </td>
    <td></td>
    <td>Set action value</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint add_spot_light(const float3& offset, const float3& dir, const ot::light_params& lp, const coid::token& joint = coid::token());</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>offset:</strong> Model-space offset relative to the bone or model pivot<br>
      <strong>dir:</strong> Light direction<br>
      <strong>lp:</strong> Light parameters<br>
      <strong>joint:</strong> Joint name to attach the light to
    </td>
    <td><strong>return:</strong> light emitter id</td>
    <td>Define circular spotlight source (can be called only from within init_chassis)</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint add_point_light(const float3& offset, const ot::light_params& lp, const coid::token& joint = coid::token());</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>offset:</strong> Model-space offset relative to the bone or model pivot<br>
      <strong>lp:</strong> Light parameters<br>
      <strong>joint:</strong> Joint name to attach the light to
    </td>
    <td><strong>return:</strong> light emitter id</td>
    <td>Define point light source (can be called only from within init_chassis)</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void light(uint id, bool on);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>id:</strong> Light ID<br>
      <strong>on:</strong> Turn light on/off
    </td>
    <td></td>
    <td>Turn light on/off</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void light_mask(uint mask, bool on, uint offset = 0);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>mask:</strong> Light mask<br>
      <strong>on:</strong> Turn light on/off<br>
      <strong>offset:</strong> Offset
    </td>
    <td></td>
    <td>Turn light on/off using mask</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void light_toggle(uint id);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>id:</strong> Light ID
    </td>
    <td></td>
    <td>Toggle light</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void light_toggle_mask(uint mask, uint offset = 0);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>mask:</strong> Light mask<br>
      <strong>offset:</strong> Offset
    </td>
    <td></td>
    <td>Toggle lights by bit mask</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void light_color(uint id, const float4& color, float range = 0);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>id:</strong> Light ID<br>
      <strong>color:</strong> Light color<br>
      <strong>range:</strong> Light range
    </td>
    <td></td>
    <td>Set light color/intensity</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void lights_off(bool instant = false);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>instant:</strong> Turn off lights instantly or not
    </td>
    <td></td>
    <td>All lights off</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void solar_time(ifc_out double& time, ifc_out float& sun_coef) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>time:</strong> Solar time at vehicle location, in milliseconds<br>
      <strong>sun_coef:</strong> Sun position relative to horizon: 0 sun at horizon, 1 sun at zenith, -1 sun at anti-zenith
    </td>
    <td></td>
    <td>Return current solar time and cosine of sun-zenith angle</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>int add_display(float width, float height, const coid::token& mesh_name);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>width:</strong> Width of the display<br>
      <strong>height:</strong> Height of the display<br>
      <strong>mesh_name:</strong> Name of the display's mesh in geomob
    </td>
    <td><strong>return:</strong> id of the display</td>
    <td>Add new display</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>iref&lt;ot::canvas&gt; get_display_canvas(uint display_id);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>display_id:</strong> Display ID
    </td>
    <td><strong>return:</strong> display canvas</td>
    <td>Get display canvas</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>coid::dynarray&lt;coid::charstr&gt; get_display_names();</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> display names</td>
    <td>Get display names</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint add_smoke_emitter(const coid::token& joint, const coid::token& texture, const ot::particle_emitter_params& params);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>joint:</strong> Name of the joint emitter will be attached to<br>
      <strong>texture:</strong> Relative path of the texture to use as particle billboard (must be in RGBA8 dds format)<br>
      <strong>params:</strong> Emitter parameters
    </td>
    <td><strong>return:</strong> smoke emitter id</td>
    <td>Add smoke emitter</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint add_dust_emitter(const coid::token& joint, const coid::token& texture);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>joint:</strong> Name of the joint emitter will be attached to<br>
        <strong>texture:</strong> Relative path of the texture to use</td>
    <td></td>
    <td>Add dust emitter</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_emitter_color(uint emitter, ot::color color);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>emitter:</strong> Emitter ID<br>
        <strong>color:</strong> Particle color</td>
    <td></td>
    <td>Set overall emitter alpha</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void pause_emitter(uint emitter, bool pause);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>emitter:</strong> Handle of emitter<br>
        <strong>pause:</strong> Pause/resume</td>
    <td></td>
    <td>Pause emitter</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint load_sound(const coid::token& filename);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>filename:</strong> Sound file name</td>
    <td></td>
    <td>Load sound buffer</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint add_sound_emitter(const coid::token& joint, int type = 0, float ref_distance = 0);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>joint:</strong> Bone name to attach to<br>
        <strong>type:</strong> Sound type: -1 interior only, 0 universal, 1 exterior only<br>
        <strong>ref_distance:</strong> Reference distance (saturated volume distance)</td>
    <td></td>
    <td>Attach sound emitter to a model joint</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint add_sound_emitter_id(uint joint_id, int type = 0, float ref_distance = 0);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>joint_id:</strong> Bone ID to attach to<br>
        <strong>type:</strong> Sound type: -1 interior only, 0 universal, 1 exterior only<br>
        <strong>ref_distance:</strong> Reference distance (saturated volume distance)</td>
    <td></td>
    <td>Attach sound emitter to a model joint by ID</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_interior_sound_attenuation(float att);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>att:</strong> Attenuation value</td>
    <td></td>
    <td>Set attenuation for sounds coming from outside</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void fetch_controls(coid::dynarray32&lt;int32&gt;& buf, bool append);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>buf:</strong> Buffer to fetch controls into<br>
        <strong>append:</strong> Append to existing buffer or not</td>
    <td></td>
    <td>Fetch controls</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void apply_controls(const int32* cmd, uint ncmds);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>cmd:</strong> Commands array<br>
        <strong>ncmds:</strong> Number of commands</td>
    <td></td>
    <td>Apply controls</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void open(int openid, ot::kbd_modifier modifiers);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>openid:</strong> ID of the openable part (script specific)<br>
        <strong>modifiers:</strong> Keyboard modifiers (LSHIFT=1, RSHIFT=2, LCTRL=4, RCTRL=8)</td>
    <td></td>
    <td>Insert an open door command</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>coref&lt;ot::component::animator&gt; get_animator();</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> Animator component</td>
    <td>Get animator component</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>iref&lt;ot::jsb&gt; jsb();</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> ot::jsb interface</td>
    <td>Get ot::jsb interface to JSBSim instance</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>const ot::aircraft_data& get_aircraft_data() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> Aircraft data</td>
    <td>Get aircraft data</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void reset_ic();</code></pre>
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
    <td>Reset simulation</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void initialize_ic();</code></pre>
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
    <td>Initialize simulation from initial conditions</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool engine_running() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> true if running</td>
    <td>Check if engine is running</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void activate_event_group(const coid::token& name);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>name:</strong> Event group name</td>
    <td></td>
    <td>Activate event group</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool has_animator() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> true if exists</td>
    <td>Check if animator component exists</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>int get_animator_input_index(const coid::token& input_name) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>input_name:</strong> Name of the input defined in animation graph</td>
    <td><strong>return:</strong> Input index</td>
    <td>Get index of input by name</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float get_animator_input_float(uint input_index) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>input_index:</strong> Input index</td>
    <td><strong>return:</strong> Float value</td>
    <td>Get current input index value as float</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool get_animator_input_bool(uint input_index) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>input_index:</strong> Input index</td>
    <td><strong>return:</strong> Boolean value</td>
    <td>Get current input index value as boolean</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>int get_animator_input_int(uint input_index) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>input_index:</strong> Input index</td>
    <td><strong>return:</strong> Integer value</td>
    <td>Get current input index value as integer</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_animator_input_float(uint input_index, float value);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>input_index:</strong> Input index<br>
        <strong>value:</strong> Value to set</td>
    <td></td>
    <td>Set current input index value as float</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_animator_input_bool(uint input_index, bool value);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>input_index:</strong> Input index<br>
        <strong>value:</strong> Value to set</td>
    <td></td>
    <td>Set current input index value as boolean</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_animator_input_int(uint input_index, int value);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>input_index:</strong> Input index<br>
        <strong>value:</strong> Value to set</td>
    <td></td>
    <td>Set current input index value as integer</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>

## Events

<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual ot::chassis_params init_chassis( const coid::charstr& params ){ throw coid::exception(HANDLER_NOT_IMPLEMENTED_MESSAGE); }</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>params:</strong> Custom parameters from objdef</td>
    <td><strong>return:</strong> Chassis parameters</td>
    <td>Initialize chassis (shared across all aircraft instances of the same type)</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual ot::chassis_params init_chassis_script( const coid::charstr& params ) { return ot::chassis_params(); }</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>params:</strong> Custom parameters from objdef</td>
    <td><strong>return:</strong> Chassis parameters</td>
    <td>Initialize chassis using script (shared across all aircraft instances of the same type)</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual void update_actions_script( float dt, const coid::range&lt;int32&gt;& actbuf ) {}</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>dt:</strong> Time step for the update<br>
        <strong>actbuf:</strong> Range of action buffers</td>
    <td></td>
    <td>Interface event for handling aircraft state before rendering (inputs, animating joints etc)</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual void engine( bool start ) {}</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>start:</strong> Flag indicating whether to start or stop the engine</td>
    <td></td>
    <td>Start/stop engine</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual float ext_param( const coid::token& name, const float* value ){ throw coid::exception(HANDLER_NOT_IMPLEMENTED_MESSAGE); }</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>name:</strong> Parameter name<br>
        <strong>value:</strong> Value to set, null means requesting value</td>
    <td><strong>return:</strong> New/existing param value</td>
    <td>Set/get externally provided parameter</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual void initialize( bool reload ) {}</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>reload:</strong> True if object is being reloaded</td>
    <td></td>
    <td>Interface event for initialization and script reload</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual void update_frame( float dt ) {}</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>dt:</strong> Time step for the update</td>
    <td></td>
    <td>Interface event for handling aircraft state before rendering (inputs, animating joints etc.)</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual void force_bind_script_events() {}</code></pre>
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
    <td colspan="3"></td>
  </tr>

</table>
