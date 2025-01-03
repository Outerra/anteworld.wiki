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
    <td><strong> ref: </strong> reference path<br>
    <strong> path: </strong> relative path<br>
    <strong> dst: </strong> resolved path </td>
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
    <td><strong> id: </strong> Object ID</td>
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
    <td><strong> info: </strong> object information</td>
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
    <td><strong> key: </strong> parameter key <br>
    <strong> group: </strong> group</td>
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
    <td><strong> mask: </strong> optional mask value</td>
    <td><strong> return: </strong> collision group id </td> 
    <td> Get the collision group and mask </td>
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
    <td>
      <strong> group: </strong> collision group id <br>
      <strong> mask: </strong> collision mask</td>
    <td></td> 
    <td> Set the collision group and mask </td>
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
    <td><strong> text: </strong> message to post to the fading log</td>
    <td></td> 
    <td> Post message to the fading log </td>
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
      <pre lang="cpp"><code>void extra_force(const float3& mpos, const float3& force, bool worldspace = false) const</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td>
      <strong> mpos: </strong> model-space postion to act on <br> 
      <strong> force: </strong> model or world-space force vector <br>   
      <strong> worldspace: </strong> true for world-space, false for model-space force vector</td>
    <td></td> 
    <td> Add extra force to be applied to the object. <br>
         Multiple accumulated forces will remain active in simulation frames up until the next time extra forces are added. <br>
         To reset forces, an extra_force call with zero force vector needs to be called in sim or update frame
    </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void extra_impulse(const float3& mpos, const float3& impulse, bool worldspace = false) const</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td>
      <strong> mpos: </strong> model-space postion to act on<br>
      <strong> impulse: </strong> model or world-space force impulse vector<br>
      <strong> worldspace: </strong> true for world-space, false for model-space force vector</td>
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
    <td><strong> name: </strong> Name of the joint</td>
    <td><strong> return: </strong> joint/bone id or -1 if doesn't exist</td> 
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
    <td>
      <strong> name: </strong> Name of the mesh<br>
      <strong> lod_group: </strong> lod group for given base name (0xff if all lod groups) <br>
      <strong> mat_group: </strong> material group for given base name (0xff if all material groups)</td>
    <td><strong> return: </strong> mesh id for given params or -1 if doesn't exist</td> 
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
    <td>
      <strong> pos: </strong> model-space launch position<br>
      <strong> dir: </strong> model-space launch direction<br>
      <strong> speed: </strong> firing velocity in m/s<br>
      <strong> caliber: </strong> diameter of the ray [m]<br>
      <strong> color: </strong> plasma color<br>
      <strong> joint: </strong> bone id to attach to</td>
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
    <td><strong> ge: </strong> explosion parameters</td>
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
    <td> 
      <strong> pos: </strong> model-space position<br>
      <strong> maxdist: </strong> max distance/height to check<br>
      <strong> negdist: </strong> max negative distance to test <br>
      <strong> joint: </strong> [optional] bone id to be relative to</td>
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
      <strong>pos:</strong> model-space position<br>
      <strong>maxdist:</strong> max distance/height to check<br>
      <strong>negdist:</strong> max negative distance to test<br>
      <strong>hp:</strong> [out, optional] hitpoint result<br>
      <strong>hpflags:</strong> [optional] query flags (ot::hit_flags)<br>
      <strong>joint:</strong> [optional] bone id to be relative to<br>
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
      <strong>pos:</strong> model-space (or bone-space) position<br>
      <strong>dir:</strong> model-space (or bone-space) ray direction<br>
      <strong>maxdist:</strong> max distance/height to check<br>
      <strong>negdist:</strong> max negative distance to test<br>
      <strong>hp:</strong> [out, optional] hitpoint result<br>
      <strong>hpflags:</strong> [optional] query flags (ot::hit_flags)<br>
      <strong>joint:</strong> [optional] bone id to be relative to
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
      <pre lang="cpp"><code>iref&lt;ot::object&gt; object_test(const float3& pos, const float3& dir, float maxdist, ot::hitpoint* hp = 0, ot::hit_flags hpflags = {.hit = true, .normal = true, .objects = true, .dynamic = true, .selftest = false}, uint joint)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>pos:</strong> model-space (or bone-space) position<br>
      <strong>dir:</strong> model-space (or bone-space) ray direction<br>
      <strong>maxdist:</strong> max ray distance to check (keep short if possible)<br>
      <strong>hp:</strong> [out, optional] hitpoint result<br>
      <strong>hpflags:</strong> [optional] query flags (ot::hit_flags)<br>
      <strong>joint:</strong> bone id to be relative to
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
      <pre lang="cpp"><code>void attach_object(const iref&lt;ot::object&gt;& obj, uint joint_id, const float3& pos, const quat& rot, uint custom_id)</code></pre>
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
      <strong>joint_id:</strong> bone id<br>
      <strong>pos:</strong> attachment position<br>
      <strong>rot:</strong> attachment rotation<br>
      <strong>custom_id:</strong> id that can be used to identify the attached object when detaching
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
      <pre lang="cpp"><code>iref&lt;ot::object&gt; detach_object(uint custom_id, bool activate)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>custom_id:</strong> id set previously by attach_geom<br>
      <strong>activate:</strong> activate object (if it's not a static one)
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
      <pre lang="cpp"><code>bool detach_ot_object(const iref&lt;ot::object&gt;& object, bool activate)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>object:</strong> attached object<br>
      <strong>activate:</strong> activate object (if it's not a static one)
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
      <strong>pos:</strong> position to set<br>
      <strong>joint_id:</strong> to set position to bone position<br>
      <strong>joint_rotation:</strong> to set rotation based on bone rotation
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
      <strong>rot:</strong> model space rotation<br>
      <strong>mouse_rotation:</strong> rotation mode: <br> 
             0 freeze,<br> 
             1 reset&disable,<br> 
             2 enable,<br> 
             3 reset & enable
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
      <strong>hfov:</strong> horizontal fov in degrees, 0 to reset to the default one<br>
      <strong>vfov:</strong> optional vertical fov in degrees, otherwise computed from aspect ratio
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
    <td><strong>return:</strong> current FPS camera position</td>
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
    <td><strong>base:</strong> true for the base orientation frame, false for current camera orientation as altered by mouse</td>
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
    <td>Get FPS camera FOV</td>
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
      <strong>yaw:</strong> yaw angle in radians, positive values to the right<br>
      <strong>pitch:</strong> pitch pitch angle in radians, positive up<br>
      <strong>roll:</strong> roll angle in radians, positive clockwise<br>
      <strong>mouse_rotation:</strong> rotation mode: <br> 
             0 freeze,<br> 
             1 reset&disable,<br> 
             2 enable,<br> 
             3 reset & enable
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
    <td><strong>base:</strong> true for the base orientation frame, false for current camera orientation as altered by mouse</td>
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
      <strong>target:</strong> ECEF coordinates of the point<br>
      <strong>level_horizon:</strong> keep horizon level (roll the camera)
    </td>
    <td>
      <td><strong>return:</strong> true if tracking was enabled, false if center wasn't on terrain or the current camera mode is not FPS
    </td>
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
    <td><strong>level_horizon:</strong> keep horizon level (roll the camera)</td>
    <td><strong>return:</strong> true if tracking was enabled, false if center wasn't on terrain or the current camera mode is not FPS</td>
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
      <pre lang="cpp"><code>iref&lt;ot::sndgrp&gt; sound()</code></pre>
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
      <strong>name:</strong> hierarchic action name, file/group/action<br>
      <strong>group:</strong> activation group where the action is assigned (can be enabled/disabled together)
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
      <strong>name:</strong> hierarchic action name, file/group/action<br>
      <strong>release_event:</strong> true if handler should also receive release events (if bound to key)<br>
      <strong>group:</strong> activation group where the action is assigned (can be enabled/disabled together)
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
      <strong>name:</strong> hierarchic action name, file/group/action<br>
      <strong>ramp:</strong> value limiter parameters (ignored for buttons)<br>
      <strong>group:</strong> activation group where the action is assigned (can be enabled/disabled together)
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
      <strong>name:</strong> hierarchic action name, file/group/action<br>
      <strong>handler:</strong> handler for changed value, void fn(int flags, uint code, uint channel, int handler_id)<br>
      <strong>handler_id:</strong> optional extra data for the handler<br>
      <strong>group:</strong> activation group where the action is assigned (can be enabled/disabled together)
    </td>
    <td><strong>return:</strong> slot id or -1 on fail</td>
    <td>Register input action for an existing knob, create new using def_ramp if doesn't exist</td>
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
      <strong>name</strong> hierarchic action name, file/group/action<br>
      <strong>handler</strong> handler for changed value, void fn(int flags, uint code, uint channel, int handler_id)<br>
      <strong>def_ramp:</strong> action options to use if knob wasn't found, if nullptr do not create<br>
      <strong>handler_id:</strong> optional extra data for the handler<br>
      <strong>def_val:</strong> optional default action value<br>
      <strong>group:</strong> activation group where the action is assigned (can be enabled/disabled together)
    </td>
    <td><strong>return:</strong> slot id or -1 on fail</td>
    <td>Register input action for an existing knob, if doesn't exist create new if def_ramp</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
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
      <strong>name:</strong> hierarchic action name, file/group/action<br>
      <strong>handler:</strong> optional handler for changed value, void fn(float val, uint code, uint channel, int handler_id)<br>
      <strong>ramp:</strong> ramp parameters<br>
      <strong>handler_id:</strong> optinal extra data for the handler<br>
      <strong>def_val:</strong> optional default action value<br>
      <strong>ramp:</strong> value limiter parameters<br>
      <strong>group:</strong> activation group where the action is assigned (can be enabled/disabled together)
    </td>
    <td><strong>return:</strong> slot ID or -1 on fail</td>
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
      <strong>name:</strong> hierarchic action name, file/group/action<br>
      <strong>handler:</strong> optional handler for changed value, void fn(int flags, uint code, uint channel, int handler_id)<br>
      <strong>handler_id:</strong> optional extra data for the handler<br>
      <strong>group:</strong> activation group where the action is assigned (can be enabled/disabled together)<br>
      <strong>extra_channels:</strong> number of extra channels that are handled (multiple engines etc)
    </td>
    <td><strong>return:</strong> slot ID or -1 on fail</td>
    <td>Register input action sending events on button press (value > 0)</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>
  
<table>
 <tr>
    <td colspan="3">
      <pre lang="cpp"><code>int get_action_id(const coid::token& name) const;</code></pre>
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
    <td><strong>return:</strong> action id, -1 if not found</td>
    <td>Get action id for given action name, -1 if not found</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>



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
      <strong>group:</strong> group id<br>
      <strong>activate:</strong> activate/deactivate the group
    </td>
    <td></td>
    <td>Activate or deactivate the given action group</td>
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
      <strong>action:</strong> action id<br>
      <strong>center:</strong> center value, will be clamped to minval..maxval range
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
      <strong>action:</strong> action id<br>
      <strong>value:</strong> target action value, will be clamped to minval..maxval range<br>
      <strong>hold:</strong> true if the value should be held (disabled centering)
    </td>
    <td></td>
    <td>Set target action value</td>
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
      <strong>action:</strong> action id<br>
      <strong>value:</strong> instant action value, will be clamped to minval..maxval range<br>
      <strong>notify:</strong> invoke/don't invoke the handler
    </td>
    <td></td>
    <td>Set instant action value</td>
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
      <strong>offset:</strong> model-space offset relative to the bone or model pivot<br>
      <strong>dir:</strong> light direction<br>
      <strong>lp:</strong> light parameters<br>
      <strong>joint:</strong> joint name to attach the light to
    </td>
    <td><strong>return:</strong> light emitter id</td>
    <td>Define a circular spotlight source. Can only be called from within init_chassis</td>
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
      <strong>offset:</strong> model-space offset relative to the bone or model pivot<br>
      <strong>lp:</strong> light parameters<br>
      <strong>joint:</strong> joint name to attach the light to
    </td>
    <td><strong>return:</strong> light emitter ID</td>
    <td>Define a point light source. Can only be called from within init_chassis</td>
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
      <strong>id:</strong> light id<br>
      <strong>on:</strong> boolean flag to turn the light on/off
    </td>
    <td></td>
    <td>Turn light on or off</td>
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
      <strong>mask:</strong> bitmask for selecting lights<br>
      <strong>on:</strong> boolean flag to turn lights on/off<br>
      <strong>offset:</strong> optional offset for light bitmask
    </td>
    <td></td>
    <td>Turn lights on or off using a bitmask</td>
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
      <strong>id:</strong> light id
    </td>
    <td></td>
    <td>Toggle the state of a light (on/off)</td>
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
      <strong>mask:</strong> bitmask for selecting lights<br>
      <strong>offset:</strong> optional offset for light bitmask
    </td>
    <td></td>
    <td>Toggle lights using a bitmask</td>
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
      <strong>id:</strong> light id<br>
      <strong>color:</strong> color and intensity of the light<br>
      <strong>range:</strong> optional range
    </td>
    <td></td>
    <td>Set the color and intensity of a light</td>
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
      <strong>instant:</strong> boolean flag to instantly turn off lights
    </td>
    <td></td>
    <td>Turn off all lights with an option to turn them off instantly</td>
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
      <strong>time:</strong> [out] solar time at vehicle location [s]<br>
      <strong>sun_coef:</strong> sun position relative to horizon: 0 sun at horizon, 1 sun at zenith, -1 sun at anti-zenith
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
      <strong>width:</strong> display width<br>
      <strong>height:</strong> display height<br>
      <strong>mesh_name:</strong> name of the display mesh in geomob
    </td>
    <td><strong>return:</strong> ID of the display</td>
    <td>Add a new display</td>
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
      <strong>display_id:</strong> id of the display
    </td>
    <td><strong>return:</strong> canvas reference</td>
    <td>Get the canvas of a display</td>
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
    <td><strong>return:</strong> dynamic array of display names</td>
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
      <strong>joint:</strong> name of the joint emitter will be attached to<br>
      <strong>texture:</strong> relative path of the texture to use as particle billboard (must be in RGBA8 dds format)<br>
      <strong>params:</strong> emitter parameters
    </td>
    <td><strong>return:</strong> emitter ID</td>
    <td>Add a smoke emitter</td>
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
    <td>
      <strong>joint:</strong> name of the joint emitter will be attached to<br>
      <strong>texture:</strong> relative path to the particle texture
    </td>
    <td><strong>return:</strong> emitter ID</td>
    <td>Add a dust emitter. Call in init_chassis</td>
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
    <td>
      <strong>emitter:</strong> emitter id<br>
      <strong>color:</strong> particle color
    </td>
    <td></td>
    <td>Set overall emitter color</td>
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
    <td>
      <strong>emitter:</strong> emitter id<br>
      <strong>pause:</strong> boolean flag to pause/unpause the emitter
    </td>
    <td></td>
    <td>Pause or unpause the emitter</td>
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
    <td>
      <strong>filename:</strong> path to the sound file
    </td>
    <td><strong>return:</strong> sound id</td>
    <td>Load sound </td>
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
    <td>
      <strong>joint:</strong> bone name to attach to<br>
      <strong>type:</strong> sound type (-1 = interior, 0 = universal, 1 = exterior)<br>
      <strong>ref_distance:</strong> reference distance (saturated volume distance)
    </td>
    <td><strong>return:</strong> sound emitter ID</td>
    <td>Attach a sound emitter to a model joint by name</td>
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
    <td>
      <strong>joint_id:</strong> bone id to attach to<br>
      <strong>type:</strong> sound type (-1 = interior, 0 = universal, 1 = exterior)<br>
      <strong>ref_distance:</strong> reference distance (saturated volume distance)
    </td>
    <td><strong>return:</strong> sound emitter id</td>
    <td>Attach a sound emitter to a model joint by id</td>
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
    <td>
      <strong>att:</strong> attenuation value
    </td>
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
    <td>
      <strong>buf:</strong> Array to store retrieved control commands or states<br>
      <strong>append:</strong> true ifcontrols should be appended
    </td>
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
    <td>
      <strong>cmd:</strong> controls to apply <br>
      <strong>ncmds:</strong> number of commands to process.
    </td>
    <td></td>
    <td>Apply commands</td>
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
    <td>
      <strong>openid:</strong> ID of the openable part (script specific)<br>
      <strong>modifiers:</strong> keyboard modifiers (LSHIFT=1, RSHIFT=2, LCTRL=4, RCTRL=8)
    </td>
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
    <td><strong>return:</strong> animator component</td>
    <td>Get the animator component</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>iref&lt;ot::object&gt; spawn_object(const coid::token& model, const float3& pos, const glm::quat& rot, bool persistent);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>model:</strong> full model path under packages directory<br>
      <strong>pos:</strong> relative position of the pivot point<br>
      <strong>rot:</strong> relative orientation of the model<br>
      <strong>persistent:</strong> true if the object should persist in the world
    </td>
    <td><strong>return:</strong> reference to the spawned object</td>
    <td>Spawn object</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>iref&lt;ot::object&gt; object_test_from_camera(float maxdist, ifc_out ot::hitpoint* hp = 0, ot::hit_flags hpflags = {.hit = true, .normal = true, .objects = true, .dynamic = true, .selftest = false}) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>maxdist:</strong> max ray distance to check (keep short if possible)<br>
      <strong>hp: </strong> [out, optional] hitpoint result<br> 
      <strong>hpflags: </strong> [optional] query flags (ot::hit_flags)
    </td>
    <td><strong>return:</strong> object hit </td>
    <td>Test if ray from camera hits an object</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>iref&lt;ot::object&gt; get_object_in_focus() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> object that is in focus</td>
    <td>Get object that is currently in focus </td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void move(const float3& pos, float yawd = 0.0f, float pitch = 0.0f, float roll = 0.0f);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>pos:</strong> relative position in tangent space, x side, y forward, z up<br>
      <strong>yawd:</strong> yaw angle delta [rad]<br>
      <strong>pitch:</strong> pitch angle [rad]<br>
      <strong>roll:</strong> roll angle [rad]
    </td>
    <td></td>
    <td>Move character relatively in tangent space. Only dynamic game objects can move</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void rotate(const float3& fwd);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>fwd:</strong> forward vector to align to (in ecef space)</td>
    <td></td>
    <td>Set the rotation. Use this method mainly for initial setup of object's rotation, during runtime is better to rotate by move method</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>iref&lt;ot::interactor&gt; enter_vehicle(const iref&lt;ot::object&gt;& obj, uint bone_id = pkg::InvalidBoneId, bool preserve_position = true, const float3& pos = float3(), const quat& rot = quat(), ot::ECameraMode camode = ot::CamPrevious, ot::EControlsBinding bindio = ot::BindControls);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>obj:</strong> object that should be entered. If this is a static scenery object, returned object may be different due to activation. Can be null if re-entering a different bone<br>
      <strong>bone_id:</strong> bone to attach this to. When invalid, model pivot is used<br>
      <strong>preserve_position:</strong> true to try and preserve current world position relative to the bone, false to reset to the bone<br>
      <strong>pos:</strong> relative position after entering<br>
      <strong>rot:</strong> relative rotation after entering<br>
      <strong>camode:</strong> camode camera mode to use
      <strong>bindio:</strong> bindio bind user controls
    </td>
    <td><strong>return:</strong> entered object (can be different than the one passed in, in case static object was awakened)</td>
    <td>Enter vehicle/interactor object</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void exit_vehicle(bool preserve_position, const float3& pos = float3(), const quat& rot = quat(), ot::ECameraMode camode = ot::CamPrevious);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>preserve_position:</strong> true to try and preserve current world position relative to the bone, false to reset to the bone<br>
      <strong>pos:</strong> relative position of this object to obj after exit<br>
      <strong>rot:</strong> relative rotation of this object to obj after exit <br>
      <strong>camode:</strong> camera mode to use 
    </td>
    <td></td>
    <td>Exit entered object. Right now it is usable only for vehicles</td>
  </tr>

</table>

## Events

<table>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual ot::chassis_params init_chassis(const coid::charstr& params);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>params:</strong> custom parameters from objdef</td>
    <td><strong>return:</strong> ot::chassis_params</td>
    <td>Initialize chassis shared across all instances of the same type</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual ot::chassis_params init_chassis_script(const coid::charstr& params);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>params:</strong> custom parameters from objdef</td>
    <td><strong>return:</strong> ot::chassis_params</td>
    <td>Initialize chassis from a script. This is typically used for scripted chassis initialization</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual void update_actions_script(float dt, const coid::range&lt;int32&gt;& actbuf);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>dt:</strong> delta time since the last update<br>
      <strong>actbuf:</strong> range of actions to process from the script
    </td>
    <td></td>
    <td>Invoke registered actions on the script side</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual void engine(bool start);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>start:</strong> boolean flag to start or stop the engine</td>
    <td></td>
    <td>Called when engine is started/stopped</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual float ext_param(const coid::token& name, const float* value);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>name:</strong> name of the external parameter<br>
      <strong>value:</strong> value to set (or null to request the current value)
    </td>
    <td><strong>return:</strong> the new or existing parameter value</td>
    <td>Set/get an externally provided parameter</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual void initialize(bool reload);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>reload:</strong> boolean flag to indicate if the object is being reloaded</td>
    <td></td>
    <td>Initialize the object instance</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual void visual_update(float dt, float dtinterp);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>dt:</strong> delta time since the last update<br>
      <strong>dtinterp:</strong> interpolation time ahead from the last simulation state
    </td>
    <td></td>
    <td>Update the object's visual model for rendering. Called each frame</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual void simulation_step(float dt);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>dt:</strong> delta time for the simulation step</td>
    <td></td>
    <td>Called 60 times per second</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual bool wants_tps_focus();</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> </td>
    <td></td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual bool on_use();</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> true if the use action was handled</td>
    <td>Invoked to handle the player's "use" action. Use get_object_in_focus() to get the object to interact with</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual bool on_open();</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> true if the open action was handled</td>
    <td>Invoked to handle the player's "open" action. Use get_object_in_focus() to get the object to interact with</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual bool on_enter(uint joint);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>joint:</strong> bone ID of the part being entered, or -1</td>
    <td><strong>return:</strong> true if the enter action was handled</td>
    <td>Invoked when character can enter an object. Use get_object_in_focus() to get the object to interact with</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual void on_camera(ot::ECameraMode mode);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>mode:</strong> camera mode or ot::CamFree on exit</td>
    <td></td>
    <td>Invoked on camera change</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual void on_activated();</code></pre>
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
    <td>Invoked when this object is used as interactor "entered by camera"</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual void on_deactivated();</code></pre>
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
    <td></td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual void on_knob_action(uint16 action_id);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>action_id:</strong> index of action as given in enter_object call</td>
    <td></td>
    <td>Called when entered in object and that object is handling action registered from knobs</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual void on_seat_action(uint16 seat_id);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>seat_id:</strong> id of the seat</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual void force_bind_script_events();</code></pre>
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
    <td></td>
  </tr>

</table>