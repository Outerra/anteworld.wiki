## Methods

<table>
<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual bool resolve_path(ot::path_rel_to ref, const coid::token& path, ifc_out coid::charstr& dst) const;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>
        <strong>ref:</strong> reference path<br>
        <strong>path:</strong> relative path<br>
        <strong>dst:</strong> resolved path
    </td>
    <td><strong>returns:</strong> false on argument error</td>
    <td>Resolve relative path</td>
</tr>
<tr></tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual iref&lt;ot::geomob&gt; get_geomob(int id = 0) const;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td><strong>id:</strong> 0 for the main body</td>
    <td>-</td>
    <td>Retrieve geom object</td>
</tr>
<tr></tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual bool get_objdef_info(ifc_out ot::pkginfo::obj& info) const;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td><strong>info:</strong> object definition information</td>
    <td><strong>returns:</strong> true if successful</td>
    <td>Retrieve objdef information</td>
</tr>
<tr></tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual coid::token get_objdef_param(const coid::token& key, const coid::token& group = coid::token()) const;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>
        <strong>key:</strong> parameter key<br>
        <strong>group:</strong> parameter group
    </td>
    <td><strong>returns:</strong> parameter from objdef</td>
    <td>Get parameter from objdef</td>
</tr>
<tr></tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual uint get_collision_group(ifc_out uint* mask) const;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td><strong>mask:</strong> optional mask value</td>
    <td><strong>returns:</strong> collision group id</td>
    <td>Get collision group and mask</td>
</tr>
<tr></tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual void set_collision_group(uint group, uint mask);</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>
        <strong>group:</strong> collision group<br>
        <strong>mask:</strong> collision mask
    </td>
    <td>-</td>
    <td>Set collision group and mask</td>
</tr>
<tr></tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual void fade(const coid::token& text) const;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td><strong>text:</strong> message to post to the fading log</td>
    <td>-</td>
    <td>Post message to the fading log</td>
</tr>
<tr></tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual ot::ECameraMode get_camera_mode() const;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>-</td>
    <td><strong>returns:</strong> current camera mode</td>
    <td>Get camera mode</td>
</tr>
<tr></tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual uint64 get_custom_data_value() const;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>-</td>
    <td><strong>returns:</strong> custom data value</td>
    <td>Titan hack</td>
</tr>
<tr></tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual float3 heading_pitch_roll() const;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>-</td>
    <td><strong>returns:</strong> heading/pitch/roll angles in radians</td>
    <td>Get heading/pitch/roll angles</td>
</tr>
<tr></tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual void extra_force(const float3& mpos, const float3& force, bool worldspace = false);</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>
        <strong>mpos:</strong> model-space position to act on<br>
        <strong>force:</strong> model or world-space force vector<br>
        <strong>worldspace:</strong> true for world-space, false for model-space force vector
    </td>
    <td>-</td>
    <td>Add extra force to be applied to the object</td>
</tr>
<tr></tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual void extra_impulse(const float3& mpos, const float3& impulse, bool worldspace = false);</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>
        <strong>mpos:</strong> model-space position to act on<br>
        <strong>impulse:</strong> model or world-space force impulse vector<br>
        <strong>worldspace:</strong> true for world-space, false for model-space force vector
    </td>
    <td>-</td>
    <td>Apply extra force impulse (force * dt), one-time impulse, non-persistent</td>
</tr>
<tr></tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual uint get_joint_id(const coid::token& name) const;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td><strong>name:</strong> joint/bone name</td>
    <td><strong>returns:</strong> joint/bone id or -1 if doesn't exist</td>
    <td>Get joint/bone id for given bone name</td>
</tr>
<tr></tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual uint get_mesh_id(const coid::token& name, uint8 lod_group = 0xff, uint8 mat_group = 0xff) const;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>
        <strong>name:</strong> mesh name<br>
        <strong>lod_group:</strong> log group for given base name (0xff if all lod groups)<br>
        <strong>mat_group:</strong> material group for given base name (0xff if all material groups)
    </td>
    <td><strong>returns:</strong> mesh id for given params or -1 if doesn't exist</td>
    <td>Get mesh id</td>
</tr>
</table>

<table>
<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual void fire(const float3& pos, const float3& dir, float speed, float caliber, const float3& color, uint joint = pkg::InvalidBoneId);</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>
        <strong>pos:</strong> model-space launch position<br>
        <strong>dir:</strong> model-space launch direction<br>
        <strong>speed:</strong> firing velocity in m/s<br>
        <strong>caliber:</strong> diameter of the ray [m]<br>
        <strong>color:</strong> plasma color<br>
        <strong>joint:</strong> bone id to attach to
    </td>
    <td>-</td>
    <td>Fire a colored plasma thing</td>
</tr>
</table>

<table>
<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual void explode_ground(const ot::ground_explosion& ge);</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td><strong>ge:</strong> explosion parameters</td>
    <td>-</td>
    <td>Explode ground at model position</td>
</tr>
</table>

<table>
<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual float elevation_test(const float3& pos, float maxdist, float negdist = -FLT_MIN, uint joint = pkg::InvalidBoneId) const;</code></pre>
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
        <strong>joint:</strong> [optional] bone id to be relative to
    </td>
    <td><strong>returns:</strong> height above terrain or >= maxdist if no hit, <= negdist if under terrain</td>
    <td>Elevation test</td>
</tr>
</table>

<table>
<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual float elevation_test_ext(const float3& pos, float maxdist, float negdist = -FLT_MIN, ifc_out ot::hitpoint* hp = 0, ot::hit_flags hpflags = {.hit = true, .normal = true}, uint joint = pkg::InvalidBoneId) const;</code></pre>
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
        <strong>hpflags:</strong> query flags (ot::hit_flags)<br>
        <strong>joint:</strong> [optional] bone id to be relative to
    </td>
    <td><strong>returns:</strong> height above terrain or >= maxdist if no hit, <= negdist if under terrain</td>
    <td>Elevation test with extended info</td>
</tr>
</table>


<table>
<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual float ray_test(const float3& pos, const float3& dir, float maxdist, float negdist = -FLT_MIN, ifc_out ot::hitpoint* hp = 0, ot::hit_flags hpflags = {.hit = true, .normal = true}, uint joint = pkg::InvalidBoneId) const;</code></pre>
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
        <strong>hpflags:</strong> query flags (ot::hit_flags)<br>
        <strong>joint:</strong> [optional] bone id to be relative to
    </td>
    <td><strong>returns:</strong> intersection distance or >= maxdist if no hit, <= negdist if under terrain</td>
    <td>Test if ray from model intersects with terrain</td>
</tr>
</table>

<table>
<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual iref&lt;ot::object&gt; object_test(const float3& pos, const float3& dir, float maxdist, ifc_out ot::hitpoint* hp = 0, ot::hit_flags hpflags = {.hit = true, .normal = true, .objects = true, .dynamic = true, .selftest = false}, uint joint = pkg::InvalidBoneId) const;</code></pre>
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
        <strong>hpflags:</strong> query flags (ot::hit_flags)<br>
        <strong>joint:</strong> bone id to be relative to
    </td>
    <td><strong>returns:</strong> object hit</td>
    <td>Test if ray from model hits an object</td>
</tr>
</table>

<table>
<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual void attach_object(const iref&lt;ot::object&gt;& obj, uint joint_id, const float3& pos, const quat& rot, uint custom_id);</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>
        <strong>obj:</strong> object to attach<br>
        <strong>joint_id:</strong> bone id<br>
        <strong>pos:</strong> relative attachment offset<br>
        <strong>rot:</strong> relative attachment rotation<br>
        <strong>custom_id:</strong> id that can be used to identify the attached object when detaching
    </td>
    <td>-</td>
    <td>Attach object</td>
</tr>
<tr></tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual iref&lt;ot::object&gt; detach_object(uint custom_id, bool activate);</code></pre>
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
    <td><strong>returns:</strong> detached object, if found</td>
    <td>Detach specified object</td>
</tr>
<tr></tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual iref&lt;ot::object&gt; get_attached_to() const;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>-</td>
    <td><strong>returns:</strong> the object this object is attached to or nullptr if this object is free</td>
    <td>Get object we are attached to</td>
</tr>
<tr></tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual bool detach_ot_object(const iref&lt;ot::object&gt;& object, bool activate);</code></pre>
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
    <td><strong>returns:</strong> true if successful</td>
    <td>Detach specified object</td>
</tr>
</table>

<table>
<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual void set_fps_camera_pos(const float3& pos, uint joint_id = UMAX32, ot::EJointRotationMode joint_rotation = ot::JointRotModeEnable);</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>
        <strong>pos:</strong> model space position for FPS camera<br>
        <strong>joint_id:</strong> [optional] bone id<br>
        <strong>joint_rotation:</strong> joint rotation mode
    </td>
    <td>-</td>
    <td>Set model space position for FPS camera</td>
</tr>
</table>

<table>
<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual void set_fps_camera_rot(const quat& rot, ot::ERotationMode mouse_rotation);</code></pre>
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
        <strong>mouse_rotation:</strong> mouse rotation mode: 0 freeze, 1 reset & disable, 2 enable, 3 reset & enable
    </td>
    <td>-</td>
    <td>Set model space rotation frame</td>
</tr>
<tr></tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual void set_fps_camera_fov(float hfov, float vfov = 0);</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>
        <strong>hfov:</strong> horizontal FOV in degrees, 0 to reset to the default one<br>
        <strong>vfov:</strong> [optional] vertical FOV in degrees, otherwise computed from aspect ratio
    </td>
    <td>-</td>
    <td>Set FOV to chassis FPS preset and also to current camera if vehicle is entered and FPS camera is active</td>
</tr>
<tr></tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual float3 get_fps_camera_pos() const;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>-</td>
    <td><strong>returns:</strong> current FPS camera position</td>
    <td>Get current FPS camera position</td>
</tr>
<tr></tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual quat get_fps_camera_rot(bool base = false) const;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td><strong>base:</strong> true for the base orientation frame, false for current camera orientation as altered by mouse</td>
    <td><strong>returns:</strong> current FPS camera rotation in model space</td>
    <td>Get current FPS camera rotation</td>
</tr>
<tr></tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual float2 get_fps_camera_fov() const;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>-</td>
    <td><strong>returns:</strong> FPS camera preset FOV for this chassis</td>
    <td>Get FPS camera preset FOV for this chassis</td>
</tr>
<tr></tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual void set_fps_camera_ypr(float yaw, float pitch, float roll, ot::ERotationMode mouse_rotation);</code></pre>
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
        <strong>pitch:</strong> pitch angle in radians, positive up<br>
        <strong>roll:</strong> roll angle in radians, positive clockwise<br>
        <strong>mouse_rotation:</strong> mouse rotation mode: 0 freeze, 1 reset & disable, 2 enable, 3 reset & enable
    </td>
    <td>-</td>
    <td>Set model space orientation for FPS camera</td>
</tr>
<tr></tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual float3 get_fps_camera_ypr(bool base = false) const;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td><strong>base:</strong> true for the base orientation frame, false for current camera orientation as altered by mouse</td>
    <td><strong>returns:</strong> current yaw/pitch/roll angles of the camera in model space in radians</td>
    <td>Get current yaw/pitch/roll angles of the camera</td>
</tr>
<tr></tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual bool set_fps_camera_tracking_point(const double3& target, bool level_horizon);</code></pre>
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
    <td><strong>returns:</strong> true if tracking was enabled, false if center wasn't on terrain or the current camera mode is not FPS</td>
    <td>Enable tracking of world point</td>
</tr>
<tr></tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual bool set_fps_camera_tracking(bool level_horizon);</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td><strong>level_horizon:</strong> keep horizon level (roll the camera)</td>
    <td><strong>returns:</strong> true if tracking was enabled, false if center wasn't on terrain or the current camera mode is not FPS</td>
    <td>Enable tracking of the current world point (in screen center)</td>
</tr>
<tr></tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual bool set_fps_camera_tracking_off();</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>-</td>
    <td><strong>returns:</strong> true if tracking was disabled</td>
    <td>Disable tracking</td>
</tr>
<tr></tr>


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
    <td>-</td>
    <td><strong>returns:</strong> of::snd_group interface</td>
    <td>Get sound group interface</td>
</tr>
<tr></tr>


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
        <strong>name:</strong> hierarchic action name, file/group/action<br>
        <strong>group:</strong> activation group where the action is assigned (default = 0)
    </td>
    <td><strong>returns:</strong> slot id or -1 on failure</td>
    <td>Register action handler for an existing knob</td>
</tr>
<tr></tr>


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
        <strong>name:</strong> hierarchic action name, file/group/action<br>
        <strong>release_event:</strong> receive release events (true/false)<br>
        <strong>group:</strong> activation group (default = 0)
    </td>
    <td><strong>returns:</strong> slot id or -1 on failure</td>
    <td>Register event action handler</td>
</tr>
<tr></tr>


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
        <strong>name:</strong> hierarchic action name<br>
        <strong>ramp:</strong> value limiter parameters<br>
        <strong>group:</strong> activation group (default = 0)
    </td>
    <td><strong>returns:</strong> slot id or -1 on failure</td>
    <td>Register axis action handler</td>
</tr>
<tr></tr>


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
        <strong>name:</strong> hierarchic action name<br>
        <strong>handler:</strong> event handler (void fn(int flags, uint code, uint channel, int handler_id))<br>
        <strong>handler_id:</strong> optional extra data for handler<br>
        <strong>group:</strong> activation group (default = 0)
    </td>
    <td><strong>returns:</strong> slot id or -1 on failure</td>
    <td>Register input action for an existing knob</td>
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
        <strong>name:</strong> hierarchic action name<br>
        <strong>handler:</strong> event handler (void fn(int flags, uint code, uint channel, int handler_id))<br>
        <strong>def_ramp:</strong> ramp parameters for new knob<br>
        <strong>handler_id:</strong> optional extra data<br>
        <strong>def_val:</strong> optional default action value<br>
        <strong>group:</strong> activation group (default = 0)
    </td>
    <td><strong>returns:</strong> slot id or -1 on failure</td>
    <td>Register input action for existing or new knob</td>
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
        <strong>name:</strong> hierarchic action name<br>
        <strong>handler:</strong> optional axis handler (void fn(float val, uint code, uint channel, int handler_id))<br>
        <strong>ramp:</strong> ramp parameters<br>
        <strong>handler_id:</strong> optional extra data<br>
        <strong>def_val:</strong> optional default action value<br>
        <strong>group:</strong> activation group (default = 0)
    </td>
    <td><strong>returns:</strong> slot id or -1 on failure</td>
    <td>Register input action for axis event</td>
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
        <strong>name:</strong> hierarchic action name<br>
        <strong>handler:</strong> optional event handler (void fn(int flags, uint code, uint channel, int handler_id))<br>
        <strong>handler_id:</strong> optional extra data<br>
        <strong>group:</strong> activation group (default = 0)<br>
        <strong>extra_channels:</strong> number of extra channels
    </td>
    <td><strong>returns:</strong> slot id or -1 on failure</td>
    <td>Register input action for button event</td>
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
        <strong>group:</strong> group id<br>
        <strong>activate:</strong> activate or deactivate the group
    </td>
    <td>-</td>
    <td>Activate or deactivate given action group</td>
</tr>
<tr></tr>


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
        <strong>center:</strong> center value, clamped to minval..maxval range
    </td>
    <td>-</td>
    <td>Set the center value for an action</td>
</tr>
<tr></tr>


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
        <strong>value:</strong> action value (clamped)<br>
        <strong>hold:</strong> hold value (disable centering)
    </td>
    <td>-</td>
    <td>Set action value and optionally hold</td>
</tr>
<tr></tr>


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
        <strong>value:</strong> action value (clamped)<br>
        <strong>notify:</strong> notify handler (true/false)
    </td>
    <td>-</td>
    <td>Set action value and optionally notify handler</td>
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
        <strong>offset:</strong> model-space offset<br>
        <strong>dir:</strong> light direction<br>
        <strong>lp:</strong> light parameters<br>
        <strong>joint:</strong> joint to attach the light to (optional)
    </td>
    <td><strong>returns:</strong> light emitter id</td>
    <td>Define a circular spotlight source</td>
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
        <strong>offset:</strong> model-space offset<br>
        <strong>lp:</strong> light parameters<br>
        <strong>joint:</strong> joint to attach the light to (optional)
    </td>
    <td><strong>returns:</strong> light emitter id</td>
    <td>Define a point light source</td>
</tr>
<tr></tr>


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
        <strong>id:</strong> light emitter id<br>
        <strong>on:</strong> turn on (true) or off (false)
    </td>
    <td>-</td>
    <td>Turn light on or off</td>
</tr>
<tr></tr>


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
        <strong>mask:</strong> bitmask of lights<br>
        <strong>on:</strong> turn on (true) or off (false)<br>
        <strong>offset:</strong> offset for bitmask (default = 0)
    </td>
    <td>-</td>
    <td>Turn lights on or off by mask</td>
</tr>
<tr></tr>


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
        <strong>id:</strong> light emitter id
    </td>
    <td>-</td>
    <td>Toggle light on or off</td>
</tr>
<tr></tr>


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
        <strong>mask:</strong> bitmask of lights<br>
        <strong>offset:</strong> offset for bitmask (default = 0)
    </td>
    <td>-</td>
    <td>Toggle lights by mask</td>
</tr>
<tr></tr>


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
        <strong>id:</strong> light emitter id<br>
        <strong>color:</strong> light color<br>
        <strong>range:</strong> light intensity (default = 0)
    </td>
    <td>-</td>
    <td>Set light color and intensity</td>
</tr>
<tr></tr>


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
        <strong>instant:</strong> turn off lights instantly (default = false)
    </td>
    <td>-</td>
    <td>Turn off all lights</td>
</tr>
<tr></tr>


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
        <strong>time:</strong> solar time at vehicle location (out)<br>
        <strong>sun_coef:</strong> sun position relative to horizon (out)
    </td>
    <td>-</td>
    <td>Return current solar time and sun-zenith angle</td>
</tr>
<tr></tr>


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
        <strong>width:</strong> width of the display<br>
        <strong>height:</strong> height of the display<br>
        <strong>mesh_name:</strong> name of the display's mesh in geomob
    </td>
    <td><strong>returns:</strong> id of the display</td>
    <td>Add a new display</td>
</tr>
<tr></tr>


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
    <td><strong>returns:</strong> iref of ot::canvas</td>
    <td>Get the canvas for the specified display</td>
</tr>
<tr></tr>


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
    <td>-</td>
    <td><strong>returns:</strong> dynarray of display names</td>
    <td>Get a list of display names</td>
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
        <strong>joint:</strong> name of the joint the emitter will be attached to<br>
        <strong>texture:</strong> relative path of the texture (must be RGBA8 dds)<br>
        <strong>params:</strong> emitter parameters
    </td>
    <td><strong>returns:</strong> emitter id</td>
    <td>Add a smoke emitter</td>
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
        <strong>joint:</strong> name of the joint the emitter will be attached to<br>
        <strong>texture:</strong> relative path of the texture
    </td>
    <td><strong>returns:</strong> emitter id</td>
    <td>Add a dust emitter</td>
</tr>
<tr></tr>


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
    <td>-</td>
    <td>Set the overall color for the emitter</td>
</tr>
<tr></tr>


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
        <strong>pause:</strong> pause (true/false)
    </td>
    <td>-</td>
    <td>Pause or resume the emitter</td>
</tr>
<tr></tr>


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
    <td><strong>returns:</strong> sound buffer id</td>
    <td>Load a sound buffer from a file</td>
</tr>
<tr></tr>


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
        <strong>type:</strong> sound type (-1 interior only, 0 universal, 1 exterior only)<br>
        <strong>ref_distance:</strong> reference distance for sound attenuation
    </td>
    <td><strong>returns:</strong> sound emitter id</td>
    <td>Attach sound emitter to a model joint by name</td>
</tr>
<tr></tr>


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
        <strong>type:</strong> sound type (-1 interior only, 0 universal, 1 exterior only)<br>
        <strong>ref_distance:</strong> reference distance for sound attenuation
    </td>
    <td><strong>returns:</strong> sound emitter id</td>
    <td>Attach sound emitter to a model joint by id</td>
</tr>
<tr></tr>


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
        <strong>att:</strong> attenuation factor
    </td>
    <td>-</td>
    <td>Set the attenuation for sounds from outside</td>
</tr>
<tr></tr>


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
        <strong>buf:</strong> buffer to store controls<br>
        <strong>append:</strong> append to the buffer (true/false)
    </td>
    <td>-</td>
    <td>Fetch control inputs</td>
</tr>
<tr></tr>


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
        <strong>cmd:</strong> control commands<br>
        <strong>ncmds:</strong> number of commands
    </td>
    <td>-</td>
    <td>Apply control inputs</td>
</tr>
<tr></tr>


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
        <strong>openid:</strong> id of the openable part<br>
        <strong>modifiers:</strong> keyboard modifiers (LSHIFT=1, RSHIFT=2, LCTRL=4, RCTRL=8)
    </td>
    <td>-</td>
    <td>Insert an open door command</td>
</tr>
<tr></tr>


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
    <td>-</td>
    <td><strong>returns:</strong> animator reference</td>
    <td>Get the animator component</td>
</tr>
<tr></tr>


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
        <strong>model:</strong> full model path under packages dir<br>
        <strong>pos:</strong> relative position of the pivot point<br>
        <strong>rot:</strong> relative orientation of the model<br>
        <strong>persistent:</strong> true if the object should be placed persistently into the world
    </td>
    <td><strong>returns:</strong> iref of the object</td>
    <td>Spawn an object</td>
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
        <strong>maxdist:</strong> maximum test distance<br>
        <strong>hp:</strong> hitpoint object to store results (optional)<br>
        <strong>hpflags:</strong> hit flags (optional)
    </td>
    <td><strong>returns:</strong> iref of the object</td>
    <td>Test object interaction from camera view</td>
</tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>iref&lt;ot::object&gt; get_object_in_focus() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> object in interactive focus</td>
    <td>Returns the object that is currently in the interactive focus of the character.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void move(const float3&amp; pos, float yawd = 0.0f, float pitch = 0.0f, float roll = 0.0f);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>pos:</strong> Relative position in tangent space (x: side, y: forward, z: up)<br>
      <strong>yawd:</strong> Yaw angle delta in radians (default: 0.0)<br>
      <strong>pitch:</strong> Pitch angle in radians (default: 0.0)<br>
      <strong>roll:</strong> Roll angle in radians (default: 0.0)
    </td>
    <td></td>
    <td>Moves the character relative to its current position in tangent space.3 <br> 
        <strong>Only dynamic game objects can move.</strong></td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void rotate(const float3&amp; fwd);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><strong>fwd:</strong> Forward vector to align to (in ECEF space)</td>
    <td></td>
    <td>Sets the rotation of the object. This method is primarily for initial setup of the object's rotation. For runtime rotation, the move method is recommended.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float height() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> height above terrain</td>
    <td>Returns the current height of the object above the terrain.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>iref&lt;ot::interactor&gt; enter_vehicle(const iref&lt;ot::object&gt;&amp; obj, uint bone_id = pkg::InvalidBoneId, bool preserve_position = true, const float3&amp; pos = float3(), const quat&amp; rot = quat(), ot::ECameraMode camode = ot::CamPrevious, ot::EControlsBinding bindio = ot::BindControls);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>obj:</strong> Object to enter (can be null if re-entering a different bone)<br>
      <strong>bone_id:</strong> Bone to attach to (default is the model pivot)<br>
      <strong>preserve_position:</strong> True to preserve the current world position relative to the bone, false to reset<br>
      <strong>pos:</strong> Relative position<br>
      <strong>rot:</strong> Relative rotation<br>
      <strong>camode:</strong> Camera mode to use<br>
      <strong>bindio:</strong> Bind user controls
    </td>
    <td><strong>return:</strong> entered object (can be different than the one passed in, in case static object was awakened)</td>
    <td>Enters a vehicle/interactor object. </td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void exit_vehicle(bool preserve_position, const float3&amp; pos = float3(), const quat&amp; rot = quat(), ot::ECameraMode camode = ot::CamPrevious);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>preserve_position:</strong> True to preserve current position relative to the exited object<br>
      <strong>pos:</strong> Relative position to the exited object<br>
      <strong>rot:</strong> Relative rotation to the exited object<br>
      <strong>camode:</strong> Camera mode to use after exit
    </td>
    <td></td>
    <td>Exits the entered object. <br>
        <strong>Note:</strong> currently, this method is only usable for vehicles.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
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
    <td>
        <strong>params:</strong> custom parameters from objdef
    </td>
    <td><strong>returns:</strong> chassis_params</td>
    <td>Initialize chassis (shared across all instances)</td>
</tr>
<tr></tr>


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
    <td>
        <strong>params:</strong> custom parameters from objdef
    </td>
    <td><strong>returns:</strong> chassis_params</td>
    <td>Initialize chassis through script</td>
</tr>
<tr></tr>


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
        <strong>dt:</strong> delta time<br>
        <strong>actbuf:</strong> action buffer
    </td>
    <td>-</td>
    <td>Invoke script-side registered actions</td>
</tr>
<tr></tr>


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
    <td>
        <strong>start:</strong> start (true) or stop (false)
    </td>
    <td>-</td>
    <td>Start or stop the engine</td>
</tr>
<tr></tr>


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
        <strong>name:</strong> parameter name<br>
        <strong>value:</strong> value to set (null means requesting value)
    </td>
    <td><strong>returns:</strong> param value</td>
    <td>Set or get an externally provided parameter</td>
</tr>
<tr></tr>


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
    <td>
        <strong>reload:</strong> reload flag
    </td>
    <td>-</td>
    <td>Initialize object instance</td>
</tr>
<tr></tr>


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
        <strong>dt:</strong> delta time since last update<br>
        <strong>dtinterp:</strong> interpolation time ahead from the last simulation state
    </td>
    <td>-</td>
    <td>Update model instance for rendering</td>
</tr>
<tr></tr>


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
    <td>
        <strong>dt:</strong> delta time
    </td>
    <td>-</td>
    <td></td>
</tr>
<tr></tr>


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
    <td>-</td>
    <td><strong>returns:</strong> </td>
    <td></td>
</tr>
<tr></tr>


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
    <td>-</td>
    <td>-</td>
    <td>Force bind script events</td>
</tr>

</table>