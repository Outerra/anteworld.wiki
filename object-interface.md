## Getting interface in script
### JavaScript
In script_module api
```js
    this.object = this.get_object(object_id);
```

Can be also retreived from creating instance script_module api (object of created instance is returned)
```js
    this.object = this.create_instance(instance_path, start_pos, start_rot, object_type);
    // or
    this.object = this.create_static_instance(instance_path, start_pos, start_rot, object_type);
```

### Lua
In script_module api
```lua
    self.object = self:get_object(object_id);
```

Can be also retreived from creating instance script_module api (object of created instance is returned)
```lua
    self.object = self:create_instance(instance_path, start_pos, start_rot, object_type);
    // or
    self.object = self:create_static_instance(instance_path, start_pos, start_rot, object_type);
```

## Methods


<table>
<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual ot::objcat category() const = 0;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>-</td>
    <td><strong>returns:</strong> category of the underlying object</td>
    <td>Return category of the underlying object</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual ot::objtype type_mask() const = 0;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>-</td>
    <td><strong>returns:</strong> type mask of the underlying object</td>
    <td>Return type mask of the underlying object</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual uint id() const = 0;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>-</td>
    <td><strong>returns:</strong> unique object ID</td>
    <td>Return unique object ID</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual void* get_custom_data() const = 0;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>-</td>
    <td><strong>returns:</strong> custom data</td>
    <td>Get custom data</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual void set_custom_data(void* p) = 0;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td><strong>p:</strong> pointer to custom data</td>
    <td>-</td>
    <td>Set custom data</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual uint get_editor_id() const = 0;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>-</td>
    <td><strong>returns:</strong> editor ID</td>
    <td>Get editor ID</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual void set_editor_id(uint id) = 0;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td><strong>id:</strong> editor ID</td>
    <td>-</td>
    <td>Set editor ID</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual coid::token get_objurl() const = 0;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>-</td>
    <td><strong>returns:</strong> object path (package URL)</td>
    <td>Return object path (package URL)</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual bool get_objdef_info(ifc_out ot::pkginfo::obj& info) const = 0;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td><strong>info:</strong> object definition information </td>
    <td><strong>returns:</strong> true if the objdef information was successfully retrieved</td>
    <td>Retrieve objdef information</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>
</table>


<table>
<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual coid::token get_objdef_param(const coid::token& key, const coid::token& group = coid::token()) const = 0;</code></pre>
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
    <td>Return parameter from objdef</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>
</table>


<table>
<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual const double3& get_pos() const = 0;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>-</td>
    <td><strong>returns:</strong> ECEF world position</td>
    <td>Return ECEF world position</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual void set_pos(const double3& pos) = 0;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td><strong>pos:</strong> world position</td>
    <td>-</td>
    <td>Set world position</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual const quat& get_rot() const = 0;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>-</td>
    <td><strong>returns:</strong> object rotation from the reference frame (-z forward, +y up)</td>
    <td>Return object rotation from the reference frame (-z forward, +y up)</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual void set_rot(const quat& rot) = 0;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td><strong>rot:</strong> object rotation</td>
    <td>-</td>
    <td>Set object rotation from the reference frame (-z forward, +y up)</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual void set_pos_rot(const double3& pos, const quat& rot) = 0;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>
        <strong>pos:</strong> world position<br>
        <strong>rot:</strong> object rotation
    </td>
    <td>-</td>
    <td>Set position and rotation</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual int get_positional_data(ifc_out ot::dynamic_pos& data) const = 0;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td><strong>data:</strong> positional data</td>
    <td><strong>returns:</strong> true if data was successfully retrieved</td>
    <td>Retrieve positional data</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual bool set_positional_data(const ot::dynamic_pos& data) = 0;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td><strong>data:</strong> positional data</td>
    <td><strong>returns:</strong> true if data was successfully set</td>
    <td>Set positional data</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>
</table>

<table>
<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual void set_fps_camera_pos(const float3& pos, uint joint_id = UMAX32, ot::EJointRotationMode joint_rotation = ot::JointRotModeEnable) = 0;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>
        <strong>pos:</strong> FPS camera position<br>
        <strong>joint_id:</strong> joint id<br>
        <strong>joint_rotation:</strong> joint rotation mode
    </td>
    <td>-</td>
    <td>Set model space position for FPS camera</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>
</table>

<table>
<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual void set_fps_camera_rot(const quat& rot, ot::ERotationMode mouse_rotation) = 0;</code></pre>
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
        <strong>mouse_rotation:</strong> mouse rotation mode: 0 freeze, 1 reset&disable, 2 enable, 3 reset & enable
    </td>
    <td>-</td>
    <td>Set model space rotation frame</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual void set_fps_camera_fov(float hfov, float vfov = 0) = 0;</code></pre>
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
        <strong>vfov:</strong> optional vertical FOV in degrees, otherwise computed from aspect ratio
    </td>
    <td>-</td>
    <td>Set FOV to chassis fps preset and also to current camera if vehicle is entered and fpc camera is active</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual float3 get_fps_camera_pos() const = 0;</code></pre>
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
    <td>Return current FPS camera position</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual quat get_fps_camera_rot(bool base = false) const = 0;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td><strong>base:</strong> true for the base orientation frame, false for current camera orientation as</td>
    <td><strong>returns:</strong> current FPS camera rotation in model space</td>
    <td>Return current FPS camera rotation in model space</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual float2 get_fps_camera_fov() const = 0;</code></pre>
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
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual float3 heading_pitch_roll() const = 0;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>-</td>
    <td><strong>returns:</strong> heading/pitch/roll angles of the object in radians</td>
    <td>Get heading/pitch/roll angles of the object in radians</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual iref&lt;ot::geomob&gt; get_geomob(int id = 0) const = 0;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td><strong>id:</strong> 0 the main body</td>
    <td><strong>returns:</strong> geomob reference</td>
    <td>Get geomob reference by id</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>
</table>


<table>
<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual ot::ECameraMode enter(ot::ECameraMode camode = ot::CamPrevious, ot::EControlsBinding bindio = ot::BindControls) = 0;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>
        <strong>camode:</strong> camera mode to enter<br>
        <strong>bindio:</strong> controls binding mode
    </td>
    <td><strong>returns:</strong> current camera mode</td>
    <td>Enter the vehicle with preferred camera mode</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>
</table>

<table>
<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual void exit() = 0;</code></pre>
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
    <td>Return camera control to UFO controller</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual void fetch_controls(ifc_out coid::dynarray32&lt;int32&gt;& buf, bool append) = 0;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>
        <strong>buf:</strong> captured input controls data<br>
        <strong>append:</strong> true if data should be appended into the buffer, false for swap/set
    </td>
    <td>-</td>
    <td>Fetch input controls data captured when vehicle was entered with ot::BindCapture</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual void apply_controls(const int32* cmd, uint ncmds) = 0;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>
        <strong>cmd:</strong> input command array pointer returned from fetch_controls<br>
        <strong>ncmds:</strong> number of commands in the array
    </td>
    <td>-</td>
    <td>Apply input controls data</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual void pause(bool p) = 0;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td><strong>p:</strong> pause/unpause simulation</td>
    <td>-</td>
    <td>Pause/unpause simulation</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual void remove_from_scene() = 0;</code></pre>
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
    <td>Remove from the scene</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual void set_visible(bool visible) = 0;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td><strong>visible:</strong> show or hide the geom object</td>
    <td>-</td>
    <td>Show/hide whole geom object</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual bool is_visible() const = 0;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>-</td>
    <td><strong>returns:</strong> true if the object is visible</td>
    <td>Check if the object is visible</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual bool is_ready() const = 0;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>-</td>
    <td><strong>returns:</strong> true if the geom is fully loaded</td>
    <td>Check if the geom is fully loaded</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual bool is_persistent() const = 0;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>-</td>
    <td><strong>returns:</strong> true if the object is persistent in the world</td>
    <td>Check if the object is persistent in the world</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual bool is_script_error() const = 0;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>-</td>
    <td><strong>returns:</strong> true if script loading failed and object can't get into the ready state</td>
    <td>Check if script loading failed</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual bool is_script_enabled() const = 0;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>-</td>
    <td><strong>returns:</strong> true if update_frame is enabled</td>
    <td>Check if script update_frame is enabled</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual void enable_script(bool en) = 0;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td><strong>en:</strong> enable or disable invocation of script update_frame</td>
    <td>-</td>
    <td>Enable/disable invocation of script update_frame</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual void commit() = 0;</code></pre>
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
    <td>Update object in cache, change to persistent if necessary (only effective on static objects)</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual void set_collision_group(uint group, uint mask) = 0;</code></pre>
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
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual uint get_collision_group(ifc_out uint* mask) const = 0;</code></pre>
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
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual void extra_force(const float3& mpos, const float3& force, bool worldspace = false) = 0;</code></pre>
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
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual void extra_impulse(const float3& mpos, const float3& impulse, bool worldspace = false) = 0;</code></pre>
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
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual float3 com_offset() const = 0;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>-</td>
    <td><strong>returns:</strong> current offset from model pivot to center of mass</td>
    <td>Get current offset from model pivot to center of mass</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>


<tr>
    <td colspan="3">
        <pre lang="cpp"><code>virtual btCollisionObject* collision_object() const = 0;</code></pre>
    </td>
</tr>
<tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
</tr>
<tr>
    <td>-</td>
    <td><strong>returns:</strong> the underlying physics collision object, if any</td>
    <td>Get the underlying physics collision object, if any</td>
</tr>
<tr>
    <td colspan="3"></td>
</tr>

</table >