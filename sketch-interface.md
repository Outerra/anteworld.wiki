Canvas interface is used to draw lines, texts, images etc. in scene (world).

## Getting interface in script
### JavaScript
```js
    this.sketch = this.$query_interface("ot::js::sketch.get");
```

### Lua
```lua
    self.sketch = query_interface("lua.ot.sketch.get")
```

## Methods

<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint create_group();</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong></strong> Group ID</td>
    <td>Creates an element group and selects it as the current group.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void delete_group(uint group_id);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>group_id:</strong> ID of the group to delete</td>
    <td><strong> </strong></td>
    <td>Deletes the specified group.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void make_group_active(uint group_id);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>group_id:</strong> ID of the group to activate</td>
    <td><strong> </strong></td>
    <td>Activates the specified group and sets it as the current group.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_group_visible(bool visible);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>visible:</strong> true - visible, false - invisible</td>
    <td><strong></strong></td>
    <td>Makes the current group visible or invisible.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void attach_to_element(entity_handle entity_id, bool fit_scale);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>entity_id:</strong>ID of low level entity, to attach the group to<br>
      <strong>fit_scale:</strong> True to fit scale relative to the entity
    </td>
    <td><strong></strong></td>
    <td>Attaches current group to specified entity.
        <strong>Note:</strong> set_position, set_rotation and draws (not ecef variants) are relative to given entity.
    </td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void attach_to_entity(entity_handle entity_id, uint joint = -1);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
      <strong>entity_id:</strong> entity to attach the group to<br>
      <strong>joint:</strong> joint to attach to, -1 for root (default: -1)
    </td>
    <td><strong></strong></td>
    <td>Attach current group to entity and joint.<br>
        <strong>Note:</strong> set_position, set_rotation and draws (not ecef variants) are relative to given entity.
    </td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_position(const double3& pos);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>pos:</strong> position</td>
    <td><strong></strong></td>
    <td>Sets current group position. Position is relative to the attached entity if any, else ECEF.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>const double3& get_position() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong></strong> Position of current group</td>
    <td>Gets the position of the current group. Position is relative to the attached entity if any, else ECEF.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_rotation(const quat& rot);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>rot:</strong> rotation quaternion</td>
    <td><strong></strong></td>
    <td>Sets the rotation of the current group. Rotation is relative to the attached entity if any, else ECEF.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>const quat& get_rotation() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong></strong> Rotation quaternion</td>
    <td>Gets the rotation of the current group. Rotation is relative to the attached entity if any, else ECEF.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_hpr(const float3& hpr);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><strong>hpr:</strong> HPR angles (heading, pitch, roll)</td>
    <td><strong></strong></td>
    <td>Sets the rotation of the current group as HPR angles. Rotation is relative to the attached entity if any, else ECEF.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float3 get_hpr() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong></strong> HPR angles (heading, pitch, roll)</td>
    <td>Gets the rotation of the current group as HPR angles. Rotation is relative to the attached entity if any, else ECEF.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_scale(const float3& scale);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><strong>scale:</strong> scale</td>
    <td><strong></strong></td>
    <td>Sets the scale of the current group.</td>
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
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong></strong> Scale of the current group</td>
    <td>Gets the scale of the current group.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void fit_scale();</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong></strong></td>
    <td>Fits the current group scale to the entity (multiply current group's scale with geom's OBB half vector).<br>
        <strong>Note:</strong> if group isn't attached to entity, nothing happens.
    </td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_color(ot::color color);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><strong>color:</strong> default color</td>
    <td><strong></strong></td>
    <td>Sets the default color for the current group. This color is used in method calls without a color parameter.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>ot::color get_color() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong></strong> Default color</td>
    <td>Gets the default color of the current group.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_hidden_color(ot::color color);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><strong>color:</strong> hidden color</td>
    <td><strong></strong></td>
    <td>Sets the hidden color (the hidden color refers to the color of a sketch concealed behind an object. This sketch becomes visible through the object and has the hidden color).</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>ot::color get_hidden_color() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong></strong> Hidden color</td>
    <td>Gets the hidden color (the hidden color refers to the color of a sketch concealed behind an object. This sketch becomes visible through the object and has the hidden color).</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_group_color(ot::color color);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><strong>color:</strong> color </td>
    <td><strong></strong></td>
    <td>Sets the color multiplier for the current group. This multiplier is used for canvases as well.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>ot::color get_group_color() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong></strong> Color multiplier</td>
    <td>Gets the color multiplier of the current group. This multiplier is used for canvases as well.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_group_hidden_color(ot::color color);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><strong>color:</strong> hidden color multiplier</td>
    <td><strong></strong></td>
    <td>Sets the hidden color multiplier for the current group. This multiplier is used for canvases as well.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>ot::color get_group_hidden_color() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong></strong> Hidden color multiplier</td>
    <td>Gets the hidden color multiplier of the current group. This multiplier is used for canvases as well.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_group_zorder(uchar zorder);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><strong>zorder:</strong> global z-order value</td>
    <td><strong></strong></td>
    <td>Sets the global z-order for the current group.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uchar get_group_zorder() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong></strong> Global z-order value</td>
    <td>Gets the global z-order of the current group.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_xray_mode(bool enable);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><strong>enable:</strong> true to enable, false to disable</td>
    <td><strong></strong></td>
    <td>Sets x-ray mode. If true, 3D geometry will ignore the z-buffer.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool is_xray_mode() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong></strong> true if x-ray mode is enabled, false otherwise</td>
    <td>Checks whether x-ray mode is enabled.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_group_line_width(float width);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><strong>width:</strong> line width</td>
    <td><strong></strong></td>
    <td>Sets the line width.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float get_group_line_width() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong></strong> Line width</td>
    <td>Gets the line width.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void add_line(const float3& pos, ot::color color = ot::ColorAqua, bool restart = false, bool xray = false, ot::color hidden_color = ot::ColorWhite, float width = 1);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>pos:</strong> position in camera space<br>
      <strong>color:</strong> line color (default: aqua)<br>
      <strong>restart:</strong> whether to restart the line<br>
      <strong>xray:</strong> whether the line ignores the z-buffer<br>
      <strong>hidden_color:</strong> hidden line color (default: white)<br>
      <strong>width:</strong> line width (default: 1)
    </td>
    <td><strong></strong></td>
    <td>Draws a line in camera space.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void draw_line_ecef(const double3& pos, bool restart = false);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>pos:</strong> position in ECEF space<br>
      <strong>restart:</strong> whether to restart the line
    </td>
    <td><strong></strong></td>
    <td>Draws a line in ECEF space.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void draw_line_ecef2(const double3& pos, ot::color color = ot::ColorAqua, bool restart = false, bool xray = false, ot::color hidden_color = ot::ColorWhite, float width = 1);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>pos:</strong> position in ECEF space<br>
      <strong>color:</strong> line color (default: aqua)<br>
      <strong>restart:</strong> whether to restart the line<br>
      <strong>xray:</strong> whether the line ignores the z-buffer<br>
      <strong>hidden_color:</strong> hidden line color (default: white)<br>
      <strong>width:</strong> line width (default: 1)
    </td>
    <td><strong></strong></td>
    <td>Draws a line in ECEF.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void draw_line(const float3& pos, bool restart = false);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>pos:</strong> position in group space<br>
      <strong>restart:</strong> whether to restart the line
    </td>
    <td><strong></strong></td>
    <td>Draws a line in group space.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void draw_line2(const float3& pos, ot::color color = ot::ColorAqua, bool restart = false, bool xray = false, ot::color hidden_color = ot::ColorWhite, float width = 1);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>pos:</strong> position in group space<br>
      <strong>color:</strong> line color (default: aqua)<br>
      <strong>restart:</strong> whether to restart the line<br>
      <strong>xray:</strong> whether the line ignores the z-buffer<br>
      <strong>hidden_color:</strong> hidden line color (default: white)<br>
      <strong>width:</strong> line width (default: 1)
    </td>
    <td><strong></strong></td>
    <td>Draws a line in group space.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint create_canvas(uint grp = -1, const double3& offset = double3(0.0), const short2& offset_2d = short2(0));</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>grp:</strong> group ID (default: -1)<br>
      <strong>offset:</strong> 3D offset for the canvas (default: (0.0, 0.0, 0.0))<br>
      <strong>offset_2d:</strong> 2D offset for the canvas (default: (0, 0))
    </td>
    <td><strong></strong>Canvas ID (uint)</td>
    <td>Creates a canvas and selects it as the current canvas.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void delete_canvas(uint id);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><strong>id:</strong> canvas ID to delete</td>
    <td><strong></strong></td>
    <td>Deletes the specified canvas.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void make_canvas_active(uint canvas_id);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><strong>canvas_id:</strong> ID of the canvas to activate</td>
    <td><strong></strong></td>
    <td>Activates the specified canvas.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_canvas_2d_offset(const short2& offset);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><strong>offset:</strong> 2D offset </td>
    <td><strong></strong></td>
    <td>Sets a 2D offset for the canvas position.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_canvas_collider(const short2& min, const short2& max);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>min:</strong> minimum bounds of the collider<br>
      <strong>max:</strong> maximum bounds of the collider
    </td>
    <td><strong></strong></td>
    <td>Sets canvas collider.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>int4 get_collider_at_pos(const short2& pos) const;</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><strong>pos:</strong> position</td>
    <td><strong></strong> rel pos x, rel pos y, id, group_id</td>
    <td>Gets collider details at the specified position (usage unclear).</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_canvas_color(ot::color color);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><strong>color:</strong> global modulation color for the canvas</td>
    <td><strong></strong></td>
    <td>Sets the global modulation color for the canvas.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_canvas_font(const coid::token& font_file);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><strong>font_file:</strong> file path for the font</td>
    <td><strong></strong></td>
    <td>Sets the current font for text rendering on the canvas.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint get_canvas_font_height();</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><strong></strong></td>
    <td><strong></strong> Canvas font pixel height</td>
    <td>Returns the pixel height of the current font.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void clear_canvas();</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><strong></strong></td>
    <td><strong></strong></td>
    <td>Clears the content of the canvas.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void canvas_push_state();</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><strong></strong></td>
    <td><strong></strong></td>
    <td>Pushes the current state (matrix, clip region, etc.) onto the stack.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void canvas_pop_state();</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><strong></strong></td>
    <td><strong></strong></td>
    <td>Pops the state from the stack.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void canvas_translate(float x, float y);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>x:</strong> translation on the X-axis<br>
      <strong>y:</strong> translation on the Y-axis
    </td>
    <td><strong></strong></td>
    <td>Applies a translation to the current matrix.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void canvas_rotate(float angle);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><strong>angle:</strong> angle in degrees</td>
    <td><strong></strong></td>
    <td>Applies a rotation to the current matrix.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void draw_text(const float2& pos, ot::color color, const coid::token& text);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>pos:</strong> position to draw text<br>
      <strong>color:</strong> text color<br>
      <strong>text:</strong> text
    </td>
    <td><strong></strong></td>
    <td>Draws text onto the active canvas.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void canvas_draw_line(const float2& pos0, const float2& pos1, ot::color color);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>pos0:</strong> starting position of the line<br>
      <strong>pos1:</strong> ending position of the line<br>
      <strong>color:</strong> line color
    </td>
    <td><strong></strong></td>
    <td>Draws a line on the current canvas.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void canvas_fill_rect(const float2& pos, const float2& size, ot::color color);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>pos:</strong> top-left corner position<br>
      <strong>size:</strong> width and height of the rectangle<br>
      <strong>color:</strong> fill color
    </td>
    <td><strong></strong></td>
    <td>Draws a filled rectangle on the canvas.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint load_image(const coid::token& path);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><strong>path:</strong> path to the image file</td>
    <td><strong></strong> Image ID or -1 if not found</td>
    <td>Loads an image into the cache and returns its ID.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void free_image(uint image_id);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><strong>image_id:</strong> ID of the image to free</td>
    <td><strong></strong></td>
    <td>Releases the allocated image memory. The release is deferred until the frame is rendered.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void draw_image(uint image_id, const float2& pos, ot::color color);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>image_id:</strong> ID of the image to draw<br>
      <strong>pos:</strong> position to draw the image<br>
      <strong>color:</strong> modulation color for the image
    </td>
    <td><strong></strong></td>
    <td>Draws an image onto the active canvas.
        <strong>Note:</strong> Currently it can loads imgsets only (example in bin/ui/basic.imgset)
    </td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void draw_image_size(uint image_id, const float2& pos, const float2& size, ot::color color);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>image_id:</strong> ID of the image to draw<br>
      <strong>pos:</strong> position to draw the image<br>
      <strong>size:</strong> dimensions of the image<br>
      <strong>color:</strong> color for the image
    </td>
    <td><strong></strong></td>
    <td>Draws an image with specific dimensions on the canvas (scale is in pixels).
        <strong>Note:</strong> currently it can loads imgsets only (example in bin/ui/basic.imgset)
    </td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>const double3& camera_pos() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><strong></strong></td>
    <td><strong></strong>Camera position</td>
    <td>Returns the current camera position.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float3 get_screen_pix(uint group_id, const float3& offset);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>group_id:</strong> ID of the group<br>
      <strong>offset:</strong> offset point relative to the group
    </td>
    <td><strong></strong>Screen position in pixels</td>
    <td>Gets the offset point relative to the group (known bug: does not work correctly if the group is attached to an entity)</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

</table>