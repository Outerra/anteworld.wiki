## Getting interface in script
### JavaScript
From vehicle_script, aircraft_script or charob_script
```js
    this.geom = this.get_geomob(0);
```

### Lua
From vehicle_script, aircraft_script or charob_script
```lua
    self.geom = self:get_geomob(0)
```

## Methods

<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code> uint get_first_bone() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> first bone ID</td>
    <td>Get the first bone ID.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
  
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>entity_handle get_inst_id() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> instance ID</td>
    <td>Get the instance ID.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
  
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>const double3& get_pos() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> position</td>
    <td>Get object's position.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
  
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>const quat& get_rot() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> rotation</td>
    <td>Get object's rotation quaternion.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
  
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>double3 get_ecef_pos() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> ECEF position</td>
    <td>Get object's world (ECEF) position.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
  
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>quat get_ecef_rot() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> ECEF rotation</td>
    <td>Get object's world (ECEF) rotation.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
  
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float3 get_relative_pos(bool model_space, uint joint = -1) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>model_space:</strong> Compute relative coordinates versus the root bone of the parent object, else vs. attached bone.<br><strong>joint:</strong> Relative joint ID of the object to get the position for, instead of the root bone.</td>
    <td><strong>return:</strong> relative position</td>
    <td>Get object's relative position.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
  
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>quat get_relative_rot(bool model_space, uint joint = -1) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>model_space:</strong> Compute relative coordinates versus the root bone of the parent object, else vs. attached bone.<br><strong>joint:</strong> Relative joint ID of the object to get the rotation for, instead of the root bone.</td>
    <td><strong>return:</strong> relative rotation</td>
    <td>Get object's relative rotation quaternion.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
  
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float3 model_space_pos(const double3& pos) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>pos:</strong> model-space coordinates to transform.</td>
    <td><strong>return:</strong> bone-space coordinates</td>
    <td>Transform model-space coordinates into bone-space ones.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
  
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>pkg::transform model_space_transform(const double3& pos, const quat& rot) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>pos:</strong> model-space position to transform.<br><strong>rot:</strong> model-space rotation to transform.</td>
    <td><strong>return:</strong> bone-space transform</td>
    <td>Transform model-space coordinates into bone-space ones.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float3 bone_space_pos(uint bone, const float3& model_pos) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>bone:</strong> bone ID.<br><strong>model_pos:</strong> model-space position to transform.</td>
    <td><strong>return:</strong> bone-space coordinates</td>
    <td>Transform model-space coordinates into bone-space ones.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>pkg::transform bone_space_transform(uint bone, const float3& model_pos, const quat& model_rot) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>bone:</strong> bone ID.<br><strong>model_pos:</strong> Model-space position to transform.<br><strong>model_rot:</strong> Model-space rotation to transform.</td>
    <td><strong>return:</strong> bone-space transform</td>
    <td>Transform model-space coordinates into bone-space ones.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>double3 get_pos_obb_center() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> OBB center position</td>
    <td>Get world position of OBB center.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>double3 get_world_pos_offset(const float3& offset, uint bone = pkg::InvalidBoneId) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>offset:</strong> model's relative offset.<br><strong>bone:</strong> bone ID.</td>
    <td><strong>return:</strong> world position</td>
    <td>Get world position of a point in model's relative offset.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>const float3& get_scale() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> scale</td>
    <td>Get instance scale.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code> void set_scale(const float3& scale);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>scale:</strong> new scale.</td>
    <td></td>
    <td>Set instance scale.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_pos(const double3& pos);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>pos:</strong> new world position (ECEF).</td>
    <td></td>
    <td>Set object's world position (ECEF).</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void move(const float3& vec);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>vec:</strong> vector to move by.</td>
    <td></td>
    <td>Move object by the given vector.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_rot(const quat& rot);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>rot:</strong> new rotation quaternion.</td>
    <td></td>
    <td>Set object's rotation quaternion.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void add_rot(const quat& rot);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>rot:</strong> rotation quaternion to add.</td>
    <td></td>
    <td>Add rotation to object's current rotation.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_pos_rot(const double3& pos, const quat& rot);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>pos:</strong> new position.<br><strong>rot:</strong> new rotation.</td>
    <td></td>
    <td>Set object's position and rotation.</td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void remove_from_scene();</code></pre>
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
    <td>Remove object from the scene.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint get_children_count() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> children count</td>
    <td>Get the number of child entities.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>entity_handle get_child_entity_id(uint local_child_index) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>local_child_index:</strong> index of the local child entity.</td>
    <td><strong>return:</strong> child entity ID</td>
    <td>Get the entity ID of a child entity by local index.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>const coid::charstr& get_objurl() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> object URL</td>
    <td>Get the URL of the object.</td>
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
    <td><strong>info:</strong> object definition info to fill.</td>
    <td><strong>return:</strong> success status</td>
    <td>Get the object definition info.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>coid::token get_obj_param(const coid::token& key, const coid::token& group) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>key:</strong> parameter key.<br><strong>group:</strong> parameter group.</td>
    <td><strong>return:</strong> parameter value</td>
    <td>Get the value of an object parameter.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>ushort get_lod_count() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> LOD count</td>
    <td>Get the number of LODs (levels of detail).</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool has_collision_geometry() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> has collision geometry</td>
    <td>Check if the object has collision geometry.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>const pkg::mesh_group* get_collision_lod() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> collision LOD</td>
    <td>Get the collision level of detail (LOD).</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint get_bone_id(const coid::token& name) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>name:</strong> bone name.</td>
    <td><strong>return:</strong> global bone ID</td>
    <td>Get the global bone ID by bone name.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float3 get_obb_offset() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> OBB offset</td>
    <td>Get vector from the model pivot into the center of the OBB.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float3 get_pivot() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> pivot position</td>
    <td>Get the pivot position.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float3 get_obb_hvec() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> OBB half-vector</td>
    <td>Get OBB's diagonal half-vector.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>const pkg::geom_instance_data* get_geom_instance_data_ptr() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> geometry instance data pointer</td>
    <td>Get geometry instance data pointer.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>entity_handle get_eid() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> entity ID</td>
    <td>Return entity ID.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_custom_data(uint custom_data) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>custom_data:</strong> custom data value.</td>
    <td></td>
    <td>Set custom data (used by scene editor).</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint get_custom_data() const;</code></pre>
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
    <td>Get custom data (used by scene editor).</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint get_joint(const coid::token& name) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>name:</strong> joint/bone name.</td>
    <td><strong>return:</strong> joint/bone ID</td>
    <td>Get joint/bone ID by name.</td>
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
    <td><strong>name:</strong> mesh name.<br><strong>lod_group:</strong> LOD group for given base name (0xff if all LOD groups).<br><strong>mat_group:</strong> material group for given base name (0xff if all material groups).</td>
    <td><strong>return:</strong> mesh ID for given params</td>
    <td>Get mesh ID.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_joint_visible(uint joint, bool visible, bool recursive = true);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>joint:</strong> joint ID.<br><strong>visible:</strong> visibility flag.<br><strong>recursive:</strong> apply recursively to child joints.</td>
    <td></td>
    <td>Show/hide bone hierarchy (not implemented).</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void reset_joint(uint bone_id);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>bone_id:</strong> bone ID.</td>
    <td></td>
    <td>Reset bone to default state.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void rotate_joint(uint bone_id, float angle, const float3& vec, bool orig = false);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>bone_id:</strong> bone ID.<br><strong>angle:</strong> rotation angle in radians.<br><strong>vec:</strong> rotation axis vector (MUST BE normalized).<br><strong>orig:</strong> true if rotation should go from the bind pose, otherwise accumulate.</td>
    <td></td>
    <td>Rotate bone along an axis (incremental).</td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void rotate_joint_orig(uint bone_id, float angle, const float3& vec);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>bone_id:</strong> bone ID<br><strong>angle:</strong> rotation angle in radians<br><strong>vec:</strong> rotation axis vector (MUST BE normalized)</td>
    <td></td>
    <td>Rotate bone along an axis (from default orientation).</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void rotate_joint_cs(uint bone_id, float cos_angle, float sin_angle, const float3& vec, bool orig = false);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>bone_id:</strong> bone ID<br><strong>cos_angle:</strong> cosine of rotation angle<br><strong>sin_angle:</strong> sine of rotation angle<br><strong>vec:</strong> rotation axis vector (MUST BE normalized)<br><strong>orig:</strong> true if rotation should go from the bind pose, otherwise accumulate</td>
    <td></td>
    <td>Rotate bone along an axis (incremental, using cos/sin).</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void rotate_joint_cs_orig(uint bone_id, float cos_angle, float sin_angle, const float3& vec);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>bone_id:</strong> bone ID<br><strong>cos_angle:</strong> cosine of rotation angle<br><strong>sin_angle:</strong> sine of rotation angle<br><strong>vec:</strong> rotation axis vector (MUST BE normalized)</td>
    <td></td>
    <td>Rotate bone along an axis (from default orientation, using cos/sin).</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void move_joint(uint bone_id, const float3& vec, bool orig = false);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>bone_id:</strong> bone ID<br><strong>vec:</strong> movement vector<br><strong>orig:</strong> true if movement should go from the bind pose, otherwise accumulate</td>
    <td></td>
    <td>Move bone (incremental).</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void move_joint_orig(uint joint, const float3& vec);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>joint:</strong> joint ID<br><strong>vec:</strong> movement vector</td>
    <td></td>
    <td>Move bone (from default position).</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_mesh_visible(coid::token name, bool show);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>name:</strong> mesh name<br><strong>show:</strong> visibility flag</td>
    <td></td>
    <td>Control mesh visibility.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_mesh_visible_id(uint id, bool show);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>id:</strong> ID from get_mesh_id with additional flags<br><strong>show:</strong> visibility flag</td>
    <td></td>
    <td>Control mesh visibility using mesh ID.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_mesh_and_shadow_visible(coid::token name, bool show_mesh, bool show_shadow);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>name:</strong> mesh name<br><strong>show_mesh:</strong> mesh visibility flag<br><strong>show_shadow:</strong> shadow visibility flag</td>
    <td></td>
    <td>Control mesh and shadow visibility.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_mesh_and_shadow_visible_id(uint id, bool show_mesh, bool show_shadow);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>id:</strong> ID from get_mesh_id with additional flags<br><strong>show_mesh:</strong> mesh visibility flag<br><strong>show_shadow:</strong> shadow visibility flag</td>
    <td></td>
    <td>Control mesh and shadow visibility using mesh ID.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void is_mesh_and_shadow_visible_id(uint id, ifc_out bool& show_mesh, ifc_out bool& show_shadow);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>id:</strong> ID from get_mesh_id with additional flags<br><strong>show_mesh:</strong> mesh visibility flag (output)<br><strong>show_shadow:</strong> shadow visibility flag (output)</td>
    <td></td>
    <td>Check mesh and shadow visibility using mesh ID.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float3 get_joint_model_pos(uint joint) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>joint:</strong> joint ID</td>
    <td><strong>return:</strong> joint position in model space</td>
    <td>Get joint position in model space.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>double3 get_joint_ecef_pos(uint joint) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>joint:</strong> joint ID</td>
    <td><strong>return:</strong> joint position in ECEF space</td>
    <td>Get joint position in ECEF space.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool get_joint_ecef_tm(uint joint, ifc_out double3& pos, ifc_out quat& rot) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>joint:</strong> joint ID<br><strong>pos:</strong> joint position in ECEF space (output)<br><strong>rot:</strong> joint rotation in ECEF space (output)</td>
    <td><strong>return:</strong> success status</td>
    <td>Get joint transformation in ECEF space.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float3 get_joint_ecef_rot_z(uint joint) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>joint:</strong> joint ID</td>
    <td><strong>return:</strong> joint rotation around Z-axis in ECEF space</td>
    <td>Get joint rotation around Z-axis in ECEF space.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint get_num_bones() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> number of bones</td>
    <td>Get number of bones.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>const pkg::bone_meta2* get_bone_meta_ptr() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> pointer to bones meta information</td>
    <td>Get constant pointer to bones meta information (parent IDs).</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>const pkg::bone_desc* get_bone_desc_ptr() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> pointer to bones description</td>
    <td>Get constant pointer to bones description (bone name, etc).</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>const pkg::transform* get_bone_ibp_ptr() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> pointer to inverse bind pose transformations</td>
    <td>Get constant pointer to inverse bind pose transformations.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>const pkg::transform* get_bone_bp_local_ptr() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> pointer to bones bind pose local transformations</td>
    <td>Get constant pointer to bones bind pose local transformations.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>pkg::transform* get_bone_local_ptr() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> pointer to bones local transformations</td>
    <td>Get pointer to bones local transformations.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>coid::range&lt;pkg::transform&gt; get_bone_model_data() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> range of bone model transformations</td>
    <td>Get range of bone model transformations.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_visible(bool visible);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>visible:</strong> visibility flag</td>
    <td></td>
    <td>Show/hide whole geom object.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool is_visible() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> true if the geom's visible flag is true</td>
    <td>Check if the geom is visible.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool is_ready() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> true if the geom is fully loaded</td>
    <td>Check if the geom is fully loaded.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool get_bone_model_tm(uint joint, ifc_out float3& pos, ifc_out quat& rot) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>joint:</strong> joint ID<br><strong>pos:</strong> position (output)<br><strong>rot:</strong> rotation (output)</td>
    <td><strong>return:</strong> success status</td>
    <td>Get current bone model space transformation from previous frame.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool get_bone_model_tm_offset(uint joint, const float3& offset, ifc_out float3& pos, ifc_out quat& rot) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>joint:</strong> joint ID<br><strong>offset:</strong> offset vector<br><strong>pos:</strong> position (output)<br><strong>rot:</strong> rotation (output)</td>
    <td><strong>return:</strong> success status</td>
    <td>Get bone model space transformation from previous frame with extra offset.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool get_bone_ecef_bp_tm(uint joint, ifc_out double3& pos, ifc_out quat& rot) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>joint:</strong> joint ID<br><strong>pos:</strong> position in ECEF space (output)<br><strong>rot:</strong> rotation in ECEF space (output)</td>
    <td><strong>return:</strong> success status</td>
    <td>Get bone bind pose ECEF space transformation (inverse of IBP).</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool get_bone_model_bp_tm(uint joint, ifc_out float3& pos, ifc_out quat& rot) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>joint:</strong> joint ID<br><strong>pos:</strong> position in model space (output)<br><strong>rot:</strong> rotation in model space (output)</td>
    <td><strong>return:</strong> success status</td>
    <td>Get bone bind pose model space transformation (inverse of IBP).</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool get_bone_local_bp_tm(uint joint, ifc_out float3& pos, ifc_out quat& rot) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>joint:</strong> joint ID<br><strong>pos:</strong> position in local space (output)<br><strong>rot:</strong> rotation in local space (output)</td>
    <td><strong>return:</strong> success status</td>
    <td>Get bone local bind pose transformation.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>const pkg::bone_gpu_data* get_bone_skin_dq(uint bone_id) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>bone_id:</strong> bone ID</td>
    <td><strong>return:</strong> pointer to bone skin transformation data</td>
    <td>Get bone skin transformation for previous frame.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool get_bone_local_tm(uint joint, ifc_out float3& pos, ifc_out quat& rot) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>joint:</strong> joint ID<br><strong>pos:</strong> position in local space (output)<br><strong>rot:</strong> rotation in local space (output)</td>
    <td><strong>return:</strong> success status</td>
    <td>Get current bone local space transformation from parent.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint get_joint_from_mesh(uint mesh_id) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>mesh_id:</strong> mesh ID</td>
    <td><strong>return:</strong> bone ID to which the given mesh is attached</td>
    <td>Get bone ID to which the mesh is attached.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint get_mesh_attached_to_joint(uint joint_id, int idx = 0) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>joint_id:</strong> relative bone ID<br><strong>idx:</strong> order number of the mesh (multiple meshes can be on the same bone)</td>
    <td><strong>return:</strong> mesh ID of the idx-th mesh attached to given bone</td>
    <td>Get mesh ID attached to a given bone.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>const pkg::mesh_desc* get_meshes_ptr() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> pointer to mesh descriptions</td>
    <td>Get constant pointer to mesh descriptions.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>const pkg::mesh_data_cpu* get_meshes_data_ptr() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> pointer to mesh data</td>
    <td>Get constant pointer to mesh data.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>const pkg::mesh_group* get_lods_ptr() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> pointer to LOD groups</td>
    <td>Get constant pointer to LOD groups.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>const pkg::mesh_group* get_collision_meshes_ptr() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> pointer to collision meshes</td>
    <td>Get constant pointer to collision meshes.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>ushort* get_mesh_flags_ptr() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> pointer to mesh flags</td>
    <td>Get pointer to mesh flags.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>const pkg::mesh_data_static_cpu* get_mesh_data_static_ptr();</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> pointer to static mesh data</td>
    <td>Get pointer to static mesh data.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>coid::range&lt;const pkg::mesh_desc&gt; get_meshes() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> range of mesh descriptions</td>
    <td>Get range of mesh descriptions.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>coid::dynarray&lt;pkg::mesh_group&gt; get_lods() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> dynamic array of LOD groups</td>
    <td>Get dynamic array of LOD groups.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>pkg::mesh_group get_collision_meshes() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> collision meshes</td>
    <td>Get collision meshes.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool get_collision_mesh_ecef_tm(uint mesh_id, ifc_out double3& pos, ifc_out quat& rot) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>mesh_id:</strong> mesh ID of collision mesh<br><strong>pos:</strong> world position of collision shape (output)<br><strong>rot:</strong> world rotation of collision shape (output)</td>
    <td><strong>return:</strong> false if given mesh_id was wrong</td>
    <td>Get collision mesh world transformation with mesh ID.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void attach_to(const iref&lt;ot::geomob&gt;& geom, uint joint_id = pkg::InvalidBoneId, bool preserve_location = true);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>geom:</strong> reference to geom object<br><strong>joint_id:</strong> joint ID<br><strong>preserve_location:</strong> flag to preserve location</td>
    <td></td>
    <td>Attach to another geom object.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>entity_handle attach_geom(const coid::token& url, const coid::token& joint, const double3& pos, const quat& rot);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>url:</strong> URL of geom<br><strong>joint:</strong> joint name<br><strong>pos:</strong> position<br><strong>rot:</strong> rotation</td>
    <td><strong>return:</strong> entity handle</td>
    <td>Attach geom to another entity.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool is_attached() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> true if this geom is attached to another one</td>
    <td>Check if the geom is attached to another.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint parent_joint() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> bone of parent object this object is attached to</td>
    <td>Get the bone of the parent object this object is attached to.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void get_world_transform(ifc_out double3& pos, ifc_out quat& rot) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>pos:</strong> world position (output)<br><strong>rot:</strong> world rotation (output)</td>
    <td></td>
    <td>Get world transform of the geom.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint get_mtl_count() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> number of materials</td>
    <td>Get number of materials.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint get_mtl_id(uint id) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>id:</strong> material ID</td>
    <td><strong>return:</strong> material ID</td>
    <td>Get material ID.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float get_internal_temperature(uint channel) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>channel:</strong> channel number (0..3)</td>
    <td><strong>return:</strong> internal object temperature in degrees Celsius</td>
    <td>Get internal temperature.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_internal_temperature(uint channel, float temperature);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>channel:</strong> channel number (0..3)<br><strong>temperature:</strong> temperature in degrees Celsius</td>
    <td></td>
    <td>Set internal temperature.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>const pkg::mesh_data_static_cpu* get_mesh_data_static_cpu(uint mesh) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>mesh:</strong> mesh ID</td>
    <td><strong>return:</strong> pointer to static mesh data</td>
    <td>Get pointer to static mesh data for a specific mesh.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>const pkg::mesh_data_cpu* get_mesh_data_cpu(uint mesh) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>mesh:</strong> mesh ID</td>
    <td><strong>return:</strong> pointer to mesh data</td>
    <td>Get pointer to mesh data for a specific mesh.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>const int2* get_positions(const pkg::mesh_data_static_cpu* mds) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>mds:</strong> pointer to static mesh data</td>
    <td><strong>return:</strong> pointer to positions</td>
    <td>Get positions from static mesh data.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>const ushort* get_indices(const pkg::mesh_data_static_cpu* mds) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>mds:</strong> pointer to static mesh data</td>
    <td><strong>return:</strong> pointer to indices</td>
    <td>Get indices from static mesh data.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>pkg::transform get_mesh_model_transform(uint mesh_id) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>mesh_id:</strong> mesh ID</td>
    <td><strong>return:</strong> mesh model transformation</td>
    <td>Convert internal float4x3 to transform.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint create_dynamic_lightmap(uint width, uint height);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>width:</strong> width of the lightmap<br><strong>height:</strong> height of the lightmap</td>
    <td><strong>return:</strong> lightmap ID</td>
    <td>Create a dynamic lightmap.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void destroy_dynamic_lightmap(uint lightmap_id);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>lightmap_id:</strong> lightmap ID</td>
    <td></td>
    <td>Destroy a dynamic lightmap.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint get_dynamic_lightmap_id() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> lightmap ID</td>
    <td>Get dynamic lightmap ID.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint add_light_block(uint x, uint y, uint width, uint height);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>x:</strong> x position<br><strong>y:</strong> y position<br><strong>width:</strong> width of the block<br><strong>height:</strong> height of the block</td>
    <td><strong>return:</strong> light block ID</td>
    <td>Add a light block.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void remove_light_block(uint light_block_id);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>light_block_id:</strong> light block ID</td>
    <td></td>
    <td>Remove a light block.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void turn_on_block(uint light_block_id, uint rgbi);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>light_block_id:</strong> light block ID<br><strong>rgbi:</strong> RGBI color</td>
    <td></td>
    <td>Turn on a light block.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void turn_off_block(uint light_block_id);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>light_block_id:</strong> light block ID</td>
    <td></td>
    <td>Turn off a light block.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void turn_off_lightmap();</code></pre>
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
    <td>Turn off the lightmap.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_emissive_multiplier(float m);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>m:</strong> emissive multiplier</td>
    <td></td>
    <td>Set emissive multiplier.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float get_emissive_multiplier();</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> emissive multiplier</td>
    <td>Get emissive multiplier.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>short get_excluded_passes() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> excluded passes</td>
    <td>Get excluded passes.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void add_excluded_pass(short pass_flag);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>pass_flag:</strong> pass flag to be excluded</td>
    <td></td>
    <td>Add an excluded pass.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void remove_excluded_pass(short pass_flag);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>pass_flag:</strong> pass flag to be removed</td>
    <td></td>
    <td>Remove an excluded pass.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>coid::dynarray&lt;coid::charstr&gt; get_displays_names() const;</code></pre>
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
    <td>Get display names.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>display_handle create_display(uint width, uint height, const coid::token& display_name);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>width:</strong> width of the display<br><strong>height:</strong> height of the display<br><strong>display_name:</strong> name of the display</td>
    <td><strong>return:</strong> display handle</td>
    <td>Create a display.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void remove_display(display_handle handle);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>handle:</strong> display handle</td>
    <td></td>
    <td>Remove a display.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>iref&lt;ot::canvas&gt; get_display_canvas(display_handle display_id);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>display_id:</strong> display handle</td>
    <td><strong>return:</strong> canvas reference</td>
    <td>Get canvas of a display.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_in_interior_flag(bool val);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>val:</strong> flag value</td>
    <td></td>
    <td>Set the interior flag.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>coid::dynarray&lt;entity_handle&gt; get_attached_entities() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> dynamic array of attached entities</td>
    <td>Get attached entities.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void get_bones_with_attributes(ifc_out coid::dynarray32&lt;uint&gt;& bones_ids_out);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>bones_ids_out:</strong> output array of bone IDs</td>
    <td></td>
    <td>Get bones with attributes.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void get_bones_containing_attribute(coid::token attribute_key, ifc_out coid::dynarray32&lt;uint&gt;& bones_ids_out);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>attribute_key:</strong> attribute key<br><strong>bones_ids_out:</strong> output array of bone IDs</td>
    <td></td>
    <td>Get bones containing a specific attribute.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool get_bone_attributes_keys(uint bone_id, ifc_out coid::dynarray32&lt;coid::charstr&gt;& bone_attributes_keys_out);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>bone_id:</strong> bone ID<br><strong>bone_attributes_keys_out:</strong> output array of attribute keys</td>
    <td><strong>return:</strong> true if successful</td>
    <td>Get bone attribute keys.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool get_bone_attribute_value(uint bone_id, coid::token attribute_key, ifc_out coid::charstr& attribute_value_out);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>bone_id:</strong> bone ID<br><strong>attribute_key:</strong> attribute key<br><strong>attribute_value_out:</strong> output attribute value</td>
    <td><strong>return:</strong> true if successful</td>
    <td>Get bone attribute value.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>ot::knobs::knob_data get_knob_data(uint bone_id) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>bone_id:</strong> bone ID</td>
    <td><strong>return:</strong> knob data</td>
    <td>Get knob data for a bone.</td>
  </tr>
</table>

