Geomob interface defines the following methods:

| Type   | Name              | Parameters | Parameter Description | Returns                      | Description                        |
|--------|-------------------|------------|-----------------------|------------------------------|------------------------------------|
| method | **get_first_bone** | -          | -                     | **return:** first bone ID    | Get the first bone ID.             |
| method | **get_inst_id**    | -          | -                     | **return:** instance ID      | Get the instance ID.               |
| method | **get_pos**        | -          | -                     | **return:** position         | Get object's position.             |
| method | **get_rot**        | -          | -                     | **return:** rotation         | Get object's rotation quaternion.  |
| method | **get_ecef_pos**   | -          | -                     | **return:** ECEF position    | Get object's world (ECEF) position.|
| method | **get_ecef_rot**   | -          | -                     | **return:** ECEF rotation    | Get object's world (ECEF) rotation.|
| method | **get_relative_pos** | bool **model_space** <br> uint **joint** = -1 | **model_space** - Compute relative coordinates versus the root bone of the parent object, else vs. attached bone.<br>**joint** - Relative joint ID of the object to get the position for, instead of the root bone. | **return:** relative position | Get object's relative position. |
| method | **get_relative_rot** | bool **model_space** <br> uint **joint** = -1 | **model_space** - Compute relative coordinates versus the root bone of the parent object, else vs. attached bone.<br>**joint** - Relative joint ID of the object to get the rotation for, instead of the root bone. | **return:** relative rotation | Get object's relative rotation quaternion. |
| method | **model_space_pos** | const double3& **pos** | **pos** - model-space coordinates to transform. | **return:** bone-space coordinates | Transform model-space coordinates into bone-space ones. |
| method | **model_space_transform** | const double3& **pos** <br> const quat& **rot** | **pos** - model-space position to transform.<br>**rot** - model-space rotation to transform. | **return:** bone-space transform | Transform model-space coordinates into bone-space ones. |
| method | **bone_space_pos** | uint **bone** <br> const float3& **model_pos** | **bone** - bone ID.<br>**model_pos** - model-space position to transform. | **return:** bone-space coordinates | Transform model-space coordinates into bone-space ones. |
| method | **bone_space_transform** | uint **bone** <br> const float3& **model_pos** <br> const quat& **model_rot** | **bone**: bone ID.<br>**model_pos** - Model-space position to transform.<br>**model_rot** - Model-space rotation to transform. | **return:** bone-space transform | Transform model-space coordinates into bone-space ones. |
| method | **get_pos_obb_center** | - | - | **return:** OBB center position | Get world position of OBB center. |
| method | **get_world_pos_offset** | const float3& **offset** <br> uint **bone** = pkg::InvalidBoneId | **offset** - model's relative offset.<br>**bone** - bone ID. | **return:** world position | Get world position of a point in model's relative offset. |
| method | **get_scale** | - | - | **return:** scale | Get instance scale. |
| method | **set_scale** | const float3& **scale** | **scale** - new scale. | - | Set instance scale. |
| method | **set_pos** | const double3& **pos** | **pos** - new world position (ECEF). | - | Set object's world position (ECEF). |
| method | **move** | const float3& **vec** | **vec** - vector to move by. | - | Move object by the given vector. |
| method | **set_rot** | const quat& **rot** | **rot** - new rotation quaternion. | - | Set object's rotation quaternion. |
| method | **add_rot** | const quat& **rot** | **rot** - rotation quaternion to add. | - | Add rotation to object's current rotation. |
| method | **set_pos_rot** | const double3& **pos** <br> const quat& **rot** | **pos** - new position.<br>**rot** - new rotation. | - | Set object's position and rotation. |
| method | **remove_from_scene** | - | - | - | Remove object from the scene. |
| method | **get_children_count** | -   | -  | **return:** children count | Get the number of child entities. |
| method | **get_child_entity_id** | uint **local_child_index** | **local_child_index** - index of the local child entity | **return:** child entity ID | Get the entity ID of a child entity by local index. |
| method | **get_objurl**         | -  | -   | **return:** object URL | Get the URL of the object. |
| method | **get_objdef_info**    | ifc_out ot::pkginfo::obj& **info** | **info** - object definition info to fill | **return:** success status | Get the object definition info. |
| method | **get_obj_param**      | const coid::token& **key** <br> const coid::token& **group** | **key** - parameter key<br>**group** - parameter group | **return:** parameter value | Get the value of an object parameter. |
| method | **get_lod_count**      | - | -   | **return:** LOD count | Get the number of LODs (levels of detail). |
| method | **has_collision_geometry** | - | - | **return:** has collision geometry | Check if the object has collision geometry. |
| method | **get_collision_lod**  | - | -  | **return:** collision LOD | Get the collision level of detail (LOD). |
| method | **get_bone_id**        | const coid::token& **name** | **name** - bone name  | **return:** global bone ID | Get the global bone ID by bone name. |
| method | **get_obb_offset**     | -          | -                     | **return:** OBB offset | Get vector from the model pivot into the center of the OBB. |
| method | **get_pivot**          | -          | -                     | **return:** pivot position | Get the pivot position. |
| method | **get_obb_hvec**       | -          | -                     | **return:** OBB half-vector | Get OBB's diagonal half-vector. |
| method | **get_geom_instance_data_ptr** | -  | -                     | **return:** geometry instance data pointer | Get geometry instance data pointer. |
| method | **get_eid**            | -          | -                     | **return:** entity ID | Return entity ID. |
| method | **set_custom_data**    | uint **custom_data** | **custom_data** - custom data value | - | Set custom data (used by scene editor). |
| method | **get_custom_data**    | -          | -                     | **return:** custom data value | Get custom data (used by scene editor). |
| method | **get_joint**          | const coid::token& **name** | **name** - joint/bone name | **return:** joint/bone ID | Get joint/bone ID by name. |
| method | **get_mesh_id** | const coid::token& **name**  <br> uint8 **lod_group** = 0xff  <br> uint8 **mat_group** = 0xff | **name** - mesh name<br>**lod_group** - LOD group for given base name (0xff if all LOD groups)<br>**mat_group** - material group for given base name (0xff if all material groups) | **return:** mesh ID for given params | Get mesh ID. |
| method | **set_joint_visible** | uint **joint**  <br> bool **visible**  <br> bool **recursive** = true | **joint** - joint ID<br>**visible** - visibility flag<br>**recursive** - apply recursively to child joints | - | Show/hide bone hierarchy (not implemented). |
| method | **reset_joint** | uint **bone_id** | **bone_id** - bone ID | - | Reset bone to default state. |
| method | **rotate_joint** | uint **bone_id** <br> float **angle** <br> const float3& **vec** <br> bool **orig** = false | **bone_id** - bone ID<br>**angle** - rotation angle in radians<br>**vec** - rotation axis vector (MUST BE normalized)<br>**orig** - true if rotation should go from the bind pose, otherwise accumulate | - | Rotate bone along an axis (incremental). |
| method | **rotate_joint_orig** | uint **bone_id** <br> float **angle** <br> const float3& **vec** | **bone_id** - bone ID<br>**angle** - rotation angle in radians<br>**vec** - rotation axis vector (MUST BE normalized) | - | Rotate bone along an axis (from default orientation). |
| method | **rotate_joint_cs** | uint **bone_id** <br> float **cos_angle** <br> float **sin_angle** <br> const float3& **vec** <br> bool **orig** = false | **bone_id** - bone ID<br>**cos_angle** - cosine of rotation angle<br>**sin_angle** - sine of rotation angle<br>**vec** - rotation axis vector (MUST BE normalized)<br>**orig** - true if rotation should go from the bind pose, otherwise accumulate | - | Rotate bone along an axis (incremental, using cos/sin). |
| method | **rotate_joint_cs_orig** | uint **bone_id** <br> float **cos_angle** <br> float **sin_angle** <br> const float3& **vec** | **bone_id** - bone ID<br>**cos_angle** - cosine of rotation angle<br>**sin_angle** - sine of rotation angle<br>**vec** - rotation axis vector (MUST BE normalized) | - | Rotate bone along an axis (from default orientation, using cos/sin). |
| method | **move_joint** | uint **bone_id** <br> const float3& **vec** <br> bool **orig** = false | **bone_id** - bone ID<br>**vec** - movement vector<br>**orig** - true if movement should go from the bind pose, otherwise accumulate | - | Move bone (incremental). |
| method | **move_joint_orig** | uint **joint** <br> const float3& **vec** | **joint** - joint ID<br>**vec** - movement vector | - | Move bone (from default position). |
| method | **set_mesh_visible** | coid::token **name** <br> bool **show** | **name** - mesh name<br>**show** - visibility flag | - | Control mesh visibility. |
| method | **set_mesh_visible_id** | uint **id** <br> bool **show** | **id** - ID from get_mesh_id with additional flags<br>**show** - visibility flag | - | Control mesh visibility using mesh ID. |
| method | **set_mesh_and_shadow_visible** | coid::token **name** <br> bool **show_mesh** <br> bool **show_shadow** | **name** - mesh name<br>**show_mesh** - mesh visibility flag<br>**show_shadow** - shadow visibility flag | - | Control mesh and shadow visibility. |
| method | **set_mesh_and_shadow_visible_id** | uint **id** <br> bool **show_mesh** <br> bool **show_shadow** | **id** - ID from get_mesh_id with additional flags<br>**show_mesh** - mesh visibility flag<br>**show_shadow** - shadow visibility flag | - | Control mesh and shadow visibility using mesh ID. |
| method | **is_mesh_and_shadow_visible_id** | uint **id** <br> ifc_out bool& **show_mesh** <br> ifc_out bool& **show_shadow** | **id** - ID from get_mesh_id with additional flags<br>**show_mesh** - mesh visibility flag (output)<br>**show_shadow** - shadow visibility flag (output) | - | Check mesh and shadow visibility using mesh ID. |
| method | **get_joint_model_pos** | uint **joint** | **joint** - joint ID | **return:** joint position in model space | Get joint position in model space. |
| method | **get_joint_ecef_pos** | uint **joint** | **joint** - joint ID | **return:** joint position in ECEF space | Get joint position in ECEF space. |
| method | **get_joint_ecef_tm** | uint **joint** <br> ifc_out double3& **pos** <br> ifc_out quat& **rot** | **joint** - joint ID<br>**pos** - joint position in ECEF space (output)<br>**rot** - joint rotation in ECEF space (output) | **return:** success status | Get joint transformation in ECEF space. |
| method | **get_joint_ecef_rot_z** | uint **joint** | **joint** - joint ID | **return:** joint rotation around Z-axis in ECEF space | Get joint rotation around Z-axis in ECEF space. |
| method | **get_num_bones** | - | - | **return:** number of bones | Get number of bones. |
| method | **get_bone_meta_ptr** | - | - | **return:** pointer to bones meta information | Get constant pointer to bones meta information (parent IDs). |
| method | **get_bone_desc_ptr** | - | - | **return:** pointer to bones description | Get constant pointer to bones description (bone name, etc). |
| method | **get_bone_ibp_ptr** | - | - | **return:** pointer to inverse bind pose transformations | Get constant pointer to inverse bind pose transformations. |
| method | **get_bone_bp_local_ptr** | - | - | **return:** pointer to bones bind pose local transformations | Get constant pointer to bones bind pose local transformations. |
| method | **get_bone_local_ptr** | - | - | **return:** pointer to bones local transformations | Get pointer to bones local transformations. |
| method | **get_bone_model_data** | - | - | **return:** range of bone model transformations | Get range of bone model transformations. |
| method | **set_visible** | bool **visible** | **visible** - visibility flag | - | Show/hide whole geom object. |
| method | **is_visible** | - | - | **return:** true if the geom's visible flag is true | Check if the geom is visible. |
| method | **is_ready** | - | - | **return:** true if the geom is fully loaded | Check if the geom is fully loaded. |
| method | **get_bone_model_tm** | uint **joint** <br> ifc_out float3& **pos** <br> ifc_out quat& **rot** | **joint** - joint ID<br>**pos** - position (output)<br>**rot** - rotation (output) | **return:** success status | Get current bone model space transformation from previous frame. |
| method | **get_bone_model_tm_offset** | uint **joint** <br> const float3& **offset** <br> ifc_out float3& **pos** <br> ifc_out quat& **rot** | **joint** - joint ID<br>**offset** - offset vector<br>**pos** - position (output)<br>**rot** - rotation (output) | **return:** success status | Get bone model space transformation from previous frame with extra offset. |
| method | **get_bone_ecef_bp_tm** | uint **joint** <br> ifc_out double3& **pos** <br> ifc_out quat& **rot** | **joint** - joint ID<br>**pos** - position in ECEF space (output)<br>**rot** - rotation in ECEF space (output) | **return:** success status | Get bone bind pose ECEF space transformation (inverse of IBP). |
| method | **get_bone_model_bp_tm** | uint **joint** <br> ifc_out float3& **pos** <br> ifc_out quat& **rot** | **joint** - joint ID<br>**pos** - position in model space (output)<br>**rot** - rotation in model space (output) | **return:** success status | Get bone bind pose model space transformation (inverse of IBP). |
| method | **get_bone_local_bp_tm** | uint **joint** <br> ifc_out float3& **pos** <br> ifc_out quat& **rot** | **joint** - joint ID<br>**pos** - position in local space (output)<br>**rot** - rotation in local space (output) | **return:** success status | Get bone local bind pose transformation. |
| method | **get_bone_skin_dq** | uint **bone_id** | **bone_id** - bone ID | **return:** pointer to bone skin transformation data | Get bone skin transformation for previous frame. |
| method | **get_bone_local_tm** | uint **joint** <br> ifc_out float3& **pos** <br> ifc_out quat& **rot** | **joint** - joint ID<br>**pos** - position in local space (output)<br>**rot** - rotation in local space (output) | **return:** success status | Get current bone local space transformation from parent. |
| method | **get_joint_from_mesh** | uint **mesh_id** | **mesh_id** - mesh ID | **return:** bone ID to which the given mesh is attached | Get bone ID to which the mesh is attached. |
| method | **get_mesh_attached_to_joint** | uint **joint_id** <br> int **idx** = 0 | **joint_id** - relative bone ID<br>**idx** - order number of the mesh (multiple meshes can be on the same bone) | **return:** mesh ID of the idx-th mesh attached to given bone | Get mesh ID attached to a given bone. |
| method | **get_meshes_ptr** | - | - | **return:** pointer to mesh descriptions | Get constant pointer to mesh descriptions. |
| method | **get_meshes_data_ptr** | - | - | **return:** pointer to mesh data | Get constant pointer to mesh data. |
| method | **get_lods_ptr** | - | - | **return:** pointer to LOD groups | Get constant pointer to LOD groups. |
| method | **get_collision_meshes_ptr** | - | - | **return:** pointer to collision meshes | Get constant pointer to collision meshes. |
| method | **get_mesh_flags_ptr** | - | - | **return:** pointer to mesh flags | Get pointer to mesh flags. |
| method | **get_mesh_data_static_ptr** | - | - | **return:** pointer to static mesh data | Get pointer to static mesh data. |
| method | **get_meshes** | - | - | **return:** range of mesh descriptions | Get range of mesh descriptions. |
| method | **get_lods** | - | - | **return:** dynamic array of LOD groups | Get dynamic array of LOD groups. |
| method | **get_collision_meshes** | - | - | **return:** collision meshes | Get collision meshes. |
| method | **get_collision_mesh_ecef_tm** | uint **mesh_id** <br> ifc_out double3& **pos** <br> ifc_out quat& **rot** | **mesh_id** - mesh ID of collision mesh<br>**pos** - world position of collision shape (output)<br>**rot** - world rotation of collision shape (output) | **return:** false if given mesh_id was wrong | Get collision mesh world transformation with mesh ID. |
| method | **attach_to** | const iref<ot::geomob>& **geom** <br> uint **joint_id** = pkg::InvalidBoneId <br> bool **preserve_location** = true | **geom** - reference to geom object<br>**joint_id** - joint ID<br>**preserve_location** - flag to preserve location | - | Attach to another geom object. |
| method | **attach_geom** | const coid::token& **url** <br> const coid::token& **joint** <br> const double3& **pos** <br> const quat& **rot** | **url** - URL of geom<br>**joint** - joint name<br>**pos** - position<br>**rot** - rotation | **return:** entity handle | Attach geom to another entity. |
| method | **is_attached** | - | - | **return:** true if this geom is attached to another one | Check if the geom is attached to another. |
| method | **parent_joint** | - | - | **return:** bone of parent object this object is attached to | Get the bone of the parent object this object is attached to. |
| method | **get_world_transform** | ifc_out double3& **pos** <br> ifc_out quat& **rot** | **pos** - world position (output)<br>**rot** - world rotation (output) | - | Get world transform of the geom. |
| method | **get_mtl_count** | - | - | **return:** number of materials | Get number of materials. |
| method | **get_mtl_id** | uint **id** | **id** - material ID | **return:** material ID | Get material ID. |
| method | **get_internal_temperature** | uint **channel** | **channel** - channel number (0..3) | **return:** internal object temperature in degrees Celsius | Get internal temperature. |
| method | **set_internal_temperature** | uint **channel** <br> float **temperature** | **channel** - channel number (0..3)<br>**temperature** - temperature in degrees Celsius | - | Set internal temperature. |
| method | **get_mesh_data_static_cpu** | uint **mesh** | **mesh** - mesh ID | **return:** pointer to static mesh data | Get pointer to static mesh data for a specific mesh. |
| method | **get_mesh_data_cpu** | uint **mesh** | **mesh** - mesh ID | **return:** pointer to mesh data | Get pointer to mesh data for a specific mesh. |
| method | **get_positions** | const pkg::mesh_data_static_cpu* **mds** | **mds** - pointer to static mesh data | **return:** pointer to positions | Get positions from static mesh data. |
| method | **get_indices** | const pkg::mesh_data_static_cpu* **mds** | **mds** - pointer to static mesh data | **return:** pointer to indices | Get indices from static mesh data. |
| method | **get_mesh_model_transform** | uint **mesh_id** | **mesh_id** - mesh ID | **return:** mesh model transformation | Convert internal float4x3 to transform. |
| method | **create_dynamic_lightmap** | uint **width** <br> uint **height** | **width** - width of the lightmap<br>**height** - height of the lightmap | **return:** lightmap ID | Create a dynamic lightmap. |
| method | **destroy_dynamic_lightmap** | uint **lightmap_id** | **lightmap_id** - lightmap ID | - | Destroy a dynamic lightmap. |
| method | **get_dynamic_lightmap_id** | - | - | **return:** lightmap ID | Get dynamic lightmap ID. |
| method | **add_light_block** | uint **x** <br> uint **y** <br> uint **width** <br> uint **height** | **x** - x position<br>**y** - y position<br>**width** - width of the block<br>**height** - height of the block | **return:** light block ID | Add a light block. |
| method | **remove_light_block** | uint **light_block_id** | **light_block_id** - light block ID | - | Remove a light block. |
| method | **turn_on_block** | uint **light_block_id** <br> uint **rgbi** | **light_block_id** - light block ID<br>**rgbi** - RGBI color | - | Turn on a light block. |
| method | **turn_off_block** | uint **light_block_id** | **light_block_id** - light block ID | - | Turn off a light block. |
| method | **turn_off_lightmap** | - | - | - | Turn off the lightmap. |
| method | **set_emissive_multiplier** | float **m** | **m** - emissive multiplier | - | Set emissive multiplier. |
| method | **get_emissive_multiplier** | - | - | **return:** emissive multiplier | Get emissive multiplier. |
| method | **get_excluded_passes** | - | - | **return:** excluded passes | Get excluded passes. |
| method | **add_excluded_pass** | short **pass_flag** | **pass_flag** - pass flag to be excluded | - | Add an excluded pass. |
| method | **remove_excluded_pass** | short **pass_flag** | **pass_flag** - pass flag to be removed | - | Remove an excluded pass. |
| method | **get_displays_names** | - | - | **return:** dynamic array of display names | Get display names. |
| method | **create_display** | uint **width** <br> uint **height** <br> const coid::token& **display_name** | **width** - width of the display<br>**height** - height of the display<br>**display_name** - name of the display | **return:** display handle | Create a display. |
| method | **remove_display** | display_handle **handle** | **handle** - display handle | - | Remove a display. |
| method | **get_display_canvas** | display_handle **display_id** | **display_id** - display handle | **return:** canvas reference | Get canvas of a display. |
| method | **set_in_interior_flag** | bool **val** | **val** - flag value | - | Set the interior flag. |
| method | **get_attached_entities** | - | - | **return:** dynamic array of attached entities | Get attached entities. |
| method | **get_bones_with_attributes** | ifc_out coid::dynarray32<uint>& **bones_ids_out** | **bones_ids_out** - output array of bone IDs | - | Get bones with attributes. |
| method | **get_bones_containing_attribute** | coid::token **attribute_key** <br> ifc_out coid::dynarray32<uint>& **bones_ids_out** | **attribute_key** - attribute key<br>**bones_ids_out** - output array of bone IDs | - | Get bones containing a specific attribute. |
| method | **get_bone_attributes_keys** | uint **bone_id** <br> ifc_out coid::dynarray32<coid::charstr>& **bone_attributes_keys_out** | **bone_id** - bone ID<br>**bone_attributes_keys_out** - output array of attribute keys | **return:** true if successful | Get bone attribute keys. |
| method | **get_bone_attribute_value** | uint **bone_id** <br> coid::token **attribute_key** <br> ifc_out coid::charstr& **attribute_value_out** | **bone_id** - bone ID<br>**attribute_key** - attribute key<br>**attribute_value_out** - output attribute value | **return:** true if successful | Get bone attribute value. |
| method | **get_knob_data** | uint **bone_id** | **bone_id** - bone ID | **return:** knob data | Get knob data for a bone. |