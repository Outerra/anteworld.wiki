## Methods

<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool preload_object(const coid::token& model_url)</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td><strong> model_url: </strong> URL of the object model to preload</td>
    <td><strong> return: </strong> true if preloading succeeded</td> 
    <td> Preload object </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>coid::token get_module_dir() const</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td> </td>
    <td><strong> return: </strong> module directory</td> 
    <td> Get module directory </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_time(int dyear, double tday, bool utc, float flowmul = 1)</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td><strong> dyear: </strong> day of the year<br>
    <strong> tday: </strong> time of day in seconds<br>
    <strong> utc: </strong> true for UTC, false for solar time<br>
    <strong> flowmul: </strong> time flow multiplier (default: 1)</td>
    <td> </td> 
    <td> Set time, either solar or UTC </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool load_location(const coid::token& name, bool use_datetime)</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td><strong> name: </strong> save name <br>
    <strong> use_datetime: </strong> if date/time is contained in the location file, apply it</td>
    <td><strong> return: </strong> true if the location was found </td> 
    <td> Jump to a location that was saved in game campos </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool set_location(double lon, double lat, float height)</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td><strong> lon: </strong> longitude <br>
    <strong> lat: </strong> latitude <br>
    <strong> height: </strong> height above terrain</td>
    <td><strong> return: </strong> true if the location is valid</td> 
    <td> Jump to a location given lat/lon and height above terrain </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool is_location_ready() const</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td> </td>
    <td><strong> return: </strong> true if last loaded location is ready </td> 
    <td> Check if the last loaded location is ready </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool open_window(const coid::token& url)</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td><strong> url: </strong> relative path, with optional query part (e.g. url?param1&param2 ...) <br>
     recognized tokens: <br>
        name - window name <br>
        width - initial window width <br>
        height - initial window height <br>
        x - initial window x position <br>
        y - initial window y position <br>
        transparent - true or 1 if the window should support transparency
    </td>
    <td><strong> return: </strong> true if the window was successfully opened</td> 
    <td> Open a browser window, loading specified html </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>int set_value_str(int param_a, int param_b, const coid::token& value)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500"> Parameter Description </th>
    <th width="500"> Returns </th>
    <th width="500"> Description </th>
  </tr>
  <tr>
    <td><strong> param_a: </strong> first parameter<br>
        <strong> param_b: </strong> second parameter<br>
        <strong> value: </strong> string value to set</td>
    <td><strong> return: </strong>  </td>
    <td> Function for communicating between html windows and script, sets string value for the specified parameters </td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>int get_value_str(int param_a, int param_b, ifc_out coid::charstr& value)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500"> Parameter Description </th>
    <th width="500"> Returns </th>
    <th width="500"> Description </th>
  </tr>
  <tr>
    <td><strong> param_a: </strong> first parameter<br>
        <strong> param_b: </strong> second parameter<br>
        <strong> value: </strong> string value retrieved </td>
    <td><strong> return: </strong> </td>
    <td> Function for communicating between html windows and script, gets string value for the specified parameters </td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>int set_value_num(int param_a, int param_b, double value)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500"> Parameter Description </th>
    <th width="500"> Returns </th>
    <th width="500"> Description </th>
  </tr>
  <tr>
    <td><strong> param_a: </strong> first parameter<br>
        <strong> param_b: </strong> second parameter<br>
        <strong> value: </strong> numeric value to set</td>
    <td><strong> return: </strong> </td>
    <td> Function for communicating between html windows and script, sets numeric value for the specified parameters </td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>int get_value_num(int param_a, int param_b, ifc_out double& value)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500"> Parameter Description </th>
    <th width="500"> Returns </th>
    <th width="500"> Description </th>
  </tr>
  <tr>
    <td><strong> param_a: </strong> first parameter<br>
        <strong> param_b: </strong> second parameter<br>
        <strong> value: </strong> numeric value retrieved </td>
    <td><strong> return: </strong> </td>
    <td> Function for communicating between html windows and script, gets numeric value for the specified parameters </td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>int register_event_ext(const coid::token& name, bool release_event, uint group = 0)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500"> Parameter Description </th>
    <th width="500"> Returns </th>
    <th width="500"> Description </th>
  </tr>
  <tr>
    <td><strong> name: </strong> hierarchic action name, file/group/action<br>
        <strong> release_event: </strong> true if handler should also receive release events (if bound to key) <br>
        <strong> group: </strong> activation group where the action is assigned (can be enabled/disabled together) (default: 0)</td>
    <td><strong> return: </strong> slot ID or -1 on fail</td>
    <td> Register event action handler </td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>int register_axis_ext(const coid::token& name, const ot::ramp_params& ramp, uint group = 0)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500"> Parameter Description </th>
    <th width="500"> Returns </th>
    <th width="500"> Description </th>
  </tr>
  <tr>
    <td><strong> name: </strong> hierarchic action name, file/group/action<br>
        <strong> ramp: </strong> value limiter parameters (ignored for buttons)<br>
        <strong> group: </strong> activation group where the action is assigned (can be enabled/disabled together) (default: 0)</td>
    <td><strong> return: </strong> slot ID or -1 on fail</td>
    <td> Register axis action handler </td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>int register_axis_handler(const coid::token& name, ot::fn_axis_action&& handler, const ot::ramp_params& ramp, int handler_id = 0, const float* def_val = nullptr, uint group = 0)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500"> Parameter Description </th>
    <th width="500"> Returns </th>
    <th width="500"> Description </th>
  </tr>
  <tr>
    <td><strong> name: </strong> hierarchic action name, file/group/action<br>
        <strong> handler: </strong> optional handler for changed value, void fn(float val, uint code, uint channel, int handler_id)<br>
        <strong> ramp: </strong> value limiter parameters<br>
        <strong> handler_id: </strong> extra data for the handler (default is 0)<br>
        <strong> def_val: </strong> optional default action value<br>
        <strong> group: </strong> activation group where the action is assigned (can be enabled/disabled together) (default: 0)</td>
    <td><strong> return: </strong> slot ID or -1 on fail</td>
    <td> Register input action sending events on value change (full state button and axis) </td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>int register_event_handler(const coid::token& name, ot::fn_event_action&& handler, int handler_id = 0, uint group = 0, uint extra_channels = 0)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500"> Parameter Description </th>
    <th width="500"> Returns </th>
    <th width="500"> Description </th>
  </tr>
  <tr>
    <td><strong> name: </strong> hierarchic action name, file/group/action<br>
        <strong> handler: </strong> optional handler for changed value, void fn(int flags, uint code, uint channel, int handler_id)<br>
        <strong> handler_id: </strong> optional extra data for the handler (default: 0)<br>
        <strong> group: </strong> activation group where the action is assigned (can be enabled/disabled together) (default: 0)<br>
        <strong> extra_channels: </strong> number of extra channels that are handled (multiple engines etc)</td>
    <td><strong> return: </strong> slot ID or -1 on fail</td>
    <td> Register input action sending events on button press (value > 0) </td>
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
    <td><strong>group:</strong> group ID<br>
        <strong>activate:</strong> activate/deactivate the group</td>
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
    <td><strong>action:</strong> action ID<br>
        <strong>center:</strong> center value, will be clamped to minval..maxval range</td>
    <td> </td>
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
    <td><strong>action:</strong> action ID<br>
        <strong>value:</strong> instant action value, will be clamped to minval..maxval range<br>
        <strong>hold:</strong> true if the value should be held (disabled centering)</td>
    <td><strong>  </strong> </td>
    <td>Set instant action value</td>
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
    <td><strong>action:</strong> action ID<br>
        <strong>value:</strong> instant action value, will be clamped to minval..maxval range<br>
        <strong>notify:</strong> invoke/don't invoke the handler</td>
    <td><strong>  </strong> </td>
    <td>Set instant action value</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>iref&lt;ot::object&gt; create_instance(const coid::token& model, const double3& pos, const glm::quat& rot, ot::object_create_flags flags)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500"> Parameter Description </th>
    <th width="500"> Returns </th>
    <th width="500"> Description </th>
  </tr>
  <tr>
    <td>
      <strong>model:</strong> full model path under packages dir<br>
      <strong>pos:</strong> world position of the pivot point<br>
      <strong>rot:</strong> orientation of the model<br>
      <strong>flags:</strong> persistent, colliding, kinematic create flags
    </td>
    <td><strong>return:</strong> reference to the created object instance</td>
    <td>Create object instance</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>iref&lt;ot::object&gt; create_static_instance(const coid::token& model, const double3& pos, const glm::quat& rot, ot::object_create_flags flags)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500"> Parameter Description </th>
    <th width="500"> Returns </th>
    <th width="500"> Description </th>
  </tr>
  <tr>
    <td>
      <strong>model:</strong> full model path under packages dir<br>
      <strong>pos:</strong> world position of the pivot point<br>
      <strong>rot:</strong> orientation of the model<br>
      <strong>flags:</strong> persistent, colliding, kinematic create flags
    </td>
    <td><strong>return:</strong> reference to the created object instance</td>
    <td>Create object instance as a static object</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>entity_handle create_sensor(const double3& pos, const quat& rot, float radius)</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500"> Parameter Description </th>
    <th width="500"> Returns </th>
    <th width="500"> Description </th>
  </tr>
  <tr>
    <td>
      <strong>pos:</strong> position of the sensor<br>
      <strong>rot:</strong> rotation of the sensor<br>
      <strong>radius:</strong> radius of the sphere-shaped sensor
    </td>
    <td><strong>return:</strong>entity_handle of the sensor</td>
    <td>Create sensor of sphere shape</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>const coid::dynarray32&lt;ot::triggered_sensor_info&gt;& get_tiggered_sensors() const</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500"> Parameter Description </th>
    <th width="500"> Returns </th>
    <th width="500"> Description </th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> array of sensors triggered in the current frame</td>
    <td>Get sensors triggered in current frame</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>const coid::dynarray&lt;ot::impact_info&gt;& get_landed_projectiles() const</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500"> Parameter Description </th>
    <th width="500"> Returns </th>
    <th width="500"> Description </th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> array of landed projectiles (tracers)</td>
    <td>Get array of landed projectiles (tracers)</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>int2 screen_size() const</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500"> Parameter Description </th>
    <th width="500"> Returns </th>
    <th width="500"> Description </th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> screen size in pixels</td>
    <td>Retrieve the screen size in pixels.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float meter_size(float dist) const</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500"> Parameter Description </th>
    <th width="500"> Returns </th>
    <th width="500"> Description </th>
  </tr>
  <tr>
    <td><strong>dist:</strong> distance</td>
    <td><strong>return:</strong> screen size (in pixels) of one meter large object at given distance from camera</td>
    <td>Calculate the screen size in pixels of a 1-meter object at a given distance.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float pixel_size(const double3& pos, float pixels = 1.0f) const</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500"> Parameter Description </th>
    <th width="500"> Returns </th>
    <th width="500"> Description </th>
  </tr>
  <tr>
    <td>
      <strong>pos:</strong> ECEF position<br>
      <strong>pixels:</strong> width/height in pixels (defauls: 1.0)
    </td>
    <td><strong>return:</strong> object size (in meters) of object at given pos that occupies given width of pixels</td>
    <td>Calculate the object size in meters for a given pixel width or height.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>const double3& get_camera_pos() const</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500"> Parameter Description </th>
    <th width="500"> Returns </th>
    <th width="500"> Description </th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> current camera world position</td>
    <td>Retrieve the current camera world position</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float3 get_camera_dir() const</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500"> Parameter Description </th>
    <th width="500"> Returns </th>
    <th width="500"> Description </th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> current camera direction</td>
    <td>Retrieve the current camera direction.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>const quat& get_camera_rot(bool base = true) const</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500"> Parameter Description </th>
    <th width="500"> Returns </th>
    <th width="500"> Description </th>
  </tr>
  <tr>
    <td>
      <strong>base:</strong> if true, returns final camera rotation (with trackers rotation applied), otherwise returns the base rotation
    </td>
    <td><strong>return:</strong> current camera rotation from default ECEF frame</td>
    <td>Retrieve the current camera rotation</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float3 get_camera_hpr() const</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500"> Parameter Description </th>
    <th width="500"> Returns </th>
    <th width="500"> Description </th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> current camera heading pitch roll angles [rad]</td>
    <td>Retrieve the current camera orientation as heading, pitch, and roll angles.</td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_camera_pos(const double3& pos)</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td><strong> pos: </strong> world position </td>
    <td></td> 
    <td> Set camera position in the world </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_camera_dir(const float3& dir, bool align_horizon)</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td>
      <strong> dir: </strong> direction vector in ECEF<br>
      <strong> align_horizon: </strong> if true, align camera to be horizontal
    </td>
    <td></td> 
    <td> Set camera direction, aligned with the tangent plane </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_camera_rot(const quat& rot, bool camspace = true)</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td>
      <strong> rot: </strong> rotation from default ECEF frame<br>
      <strong> camspace: </strong> true for camera space (-z forward), false for model space (+y forward)
    </td>
    <td></td> 
    <td> Set camera rotation </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_camera_fov(float hfov, float vfov = 0)</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td>
      <strong> hfov: </strong> horizontal fov in degrees<br>
      <strong> vfov: </strong> optional vertical fov in degrees, otherwise computed from aspect ratio
    </td>
    <td></td> 
    <td> Set camera field of view (FOV) </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float2 get_camera_fov() const</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td></td>
    <td><strong> return: </strong> current camera horizontal and vertical fov in degrees </td> 
    <td> Retrieve camera field of view </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float3 get_screen_pos(const double3& pos) const</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td><strong> pos: </strong> world position </td>
    <td><strong> return: </strong> position xy in normalized -1..1 range and depth from the camera</td> 
    <td> Get normalized screen position where a point in the world would be projected </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float3 get_screen_pix(const double3& pos, bool ydown = true) const</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td>
      <strong> pos: </strong> world position<br>
      <strong> ydown: </strong> screen position with y+ axis going down
    </td>
    <td><strong> return: </strong> position xy in pixels (left-top origin) and depth from the camera </td> 
    <td> Get screen position where a point in the world would be projected </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

<tr>
    <td colspan="3">
      <pre lang="cpp"><code>double3 get_world_pos_from_screen_pos(const float2& screenpos, float distance) const</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td>
      <strong> screenpos: </strong> screen position xy in normalized -1..1 range<br>
      <strong> distance: </strong> distance from camera in meters
    </td>
    <td><strong> return: </strong> ECEF position </td> 
    <td> Get world position distance away from given direction </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>double3 get_world_pos_from_screen_pix(const float2& screenpix, float distance) const</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  </tr>
  <tr> 
    <td>
      <strong> screenpix: </strong> pixel position on the screen (top-left origin)<br>
      <strong> distance: </strong> distance from camera in meters
    </td>
    <td><strong> return: </strong> ECEF position </td> 
    <td> Get world position distance away from given direction </td>
  </tr>
  <tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float3 ray_from_screen_pix(const float2& screenpix, bool pnorm = true) const</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td>
      <strong> screenpix: </strong> pixel position on the screen, left-bottom origin<br>
      <strong> pnorm: </strong> normalize the output vector; if false, vector points to the projection plane
    </td>
    <td><strong> return: </strong> ray in world space </td> 
    <td> View ray in world space for given pixel coordinates </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float3 ray_from_screen_pos(const float2& screenpos, bool pnorm = true) const</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td>
      <strong> screenpos: </strong> screen position xy in normalized -1..1 range<br>
      <strong> pnorm: </strong> normalize output vector; if false the vector goes onto the projection plane (can be multiplied with scene depth instead of ray depth)
    </td>
    <td><strong> return: </strong> ray in world space </td> 
    <td> View ray in world space for given pixel coordinates </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>iref&lt;ot::object&gt; find_object(const double3& from, const float3& ray, float maxlen, ifc_out double3* hitpoint = 0, ifc_out float3* normal = 0, entity_handle exclude_obj = entity_handle()) const</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td>
      <strong> from: </strong> world position of the start point<br>
      <strong> ray: </strong> normalized ray direction<br>
      <strong> maxlen: </strong> maximum distance to check<br>
      <strong> hitpoint: </strong> optional, world space coordinates of hit point<br>
      <strong> normal: </strong> optional, surface normal at hit point<br>
      <strong> exclude_obj: </strong> optional, object to exclude from intersection
    </td>
    <td><strong> return: </strong> iref to the object, if any </td> 
    <td> Find an object intersected by the ray <br>
    <strong>Note:</strong> keep the ray as short as possible
    </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>iref&lt;ot::object&gt; find_object_mesh(const double3& from, const float3& ray, float maxlen, ifc_out int& mesh_id, ifc_out double3* hitpoint = 0, ifc_out float3* normal = 0, entity_handle exclude_obj = entity_handle()) const;</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td>
      <strong> mesh_id: </strong> [out] collision mesh (shape) id<br>
      <strong> hitpoint: </strong> [out] world space coordinates of point hit<br>
      <strong> normal: </strong> maximum distance to check<br>
      <strong> hitpoint: </strong> optional, world space coordinates of hit point<br>
      <strong> normal: </strong> [out] world space surface normal<br>
    </td>
    <td><strong> return: </strong> iref to the mesh, if any </td> 
    <td> Find object and its collision mesh hit by the ray <br>
    <strong>Note:</strong> keep the ray as short as possible
    </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float ray_intersect(const double3& from, const float3& dir, float maxdist, float negdist = -FLT_MIN, ifc_out float* waterdist = 0, ifc_out ot::hitpoint* hp = 0, ot::hit_flags hpflags = {.hit = true, .normal = true}) const;</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td>
      <strong> from: </strong> world position of the start point<br>
      <strong> dir: </strong> ray direction (normalized)<br>
      <strong> maxdist: </strong> max distance to check<br>
      <strong> negdist: </strong> negative distance to check in case the 'from' point is under terrain, must be <0<br>
      <strong> hp: </strong> hitpoint, normal and material info. Contains also meshid and objid if hp->fobjects param is true<br>
    </td>
    <td><strong> return: </strong> distance to intersection, >= maxdist if none, <= negdist if missing terrain data or too far below terrain </td> 
    <td> Find intersection with terrain
    </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool is_valid_object(entity_handle eid) const</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td><strong> eid: </strong> entity ID </td>
    <td><strong> return: </strong> true if given entity is a valid object </td> 
    <td> Checks whether entity is valid object </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>iref&lt;ot::object&gt; get_object(entity_handle eid) const;</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td><strong> eid: </strong> entity ID </td>
    <td><strong> return: </strong> object reference </td> 
    <td> Get object </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool remove_object(entity_handle eid);</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td><strong> eid: </strong> entity ID </td>
    <td><strong> return: </strong> true if object was successfully removed </td> 
    <td> Remove object </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void pause(bool value)</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td><strong> value: </strong> true -> pause, false->unpause </td>
    <td></td> 
    <td> Pause the engine </td>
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
      <pre lang="cpp"><code>virtual void before_simulation_step(int dtns, uint64 ns_sim) { }</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td>
      <strong> dtns: </strong> time delta [ns] since simulation step<br>
      <strong> ns_sim: </strong> absolute simulation time [ns]
    </td>
    <td></td> 
    <td> Event before simulation step </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual void visual_update(float dtrender, float dtsim, float dtinterpolate) { }</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td>
      <strong> dtrender: </strong> time delta [s] since the last frame<br>
      <strong> dtsim: </strong> simulation time delta [s] since the last frame<br>
      <strong> dtinterpolate: </strong> delta time from last simulation step to predicted frame time
    </td>
    <td></td> 
    <td> Game visual update (simulation step) event </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual bool on_initialize() { throw coid::exception(HANDLER_NOT_IMPLEMENTED_MESSAGE); }</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td></td>
    <td><strong> return: </strong> true if initialization was successful </td> 
    <td> Initialize script module </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual bool on_initialize_script() { return true; }</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td></td>
    <td><strong> return: </strong> true if initialization was successful </td> 
    <td> Initialize script module</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual void update_actions_script(float dt, const coid::range&lt;int32&gt;& actbuf) { }</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td>
      <strong> dt: </strong> delta time since the last frame<br>
      <strong> actbuf: </strong> 
    </td>
    <td></td> 
    <td> Invoke script-side registered actions </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual int on_set_value_str(int param_a, int param_b, const coid::token& value) { throw coid::exception(HANDLER_NOT_IMPLEMENTED_MESSAGE); }</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td>
      <strong> param_a: </strong> first parameter<br>
      <strong> param_b: </strong> second parameter<br>
      <strong> value: </strong> string value to set
    </td>
    <td><strong> return: </strong> int result of the operation </td> 
    <td> Event for communicating between html windows and script, sets string value from script  </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual int on_get_value_str(int param_a, int param_b, coid::charstr& value) { throw coid::exception(HANDLER_NOT_IMPLEMENTED_MESSAGE); }</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td>
      <strong> param_a: </strong> first parameter<br>
      <strong> param_b: </strong> second parameter<br>
      <strong> value: </strong> string value to retrieve
    </td>
    <td><strong> return: </strong> int result of the operation </td> 
    <td> Event for communicating between html windows and script, gets string value from html window</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual int on_set_value_num(int param_a, int param_b, double value) { throw coid::exception(HANDLER_NOT_IMPLEMENTED_MESSAGE); }</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td>
      <strong> param_a: </strong> first parameter<br>
      <strong> param_b: </strong> second parameter<br>
      <strong> value: </strong> numeric value to set
    </td>
    <td><strong> return: </strong> int result of the operation </td> 
    <td> Event for communicating between html windows and script, sets numeric value from script </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual int on_get_value_num(int param_a, int param_b, double& value) { throw coid::exception(HANDLER_NOT_IMPLEMENTED_MESSAGE); }</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td>
      <strong> param_a: </strong> first parameter<br>
      <strong> param_b: </strong> second parameter<br>
      <strong> value: </strong> numeric value to retrieve
    </td>
    <td><strong> return: </strong> int result of the operation </td> 
    <td> Event for communicating between html windows and script, gets numeric value from html window</td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual void on_destroy() { }</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td></td>
    <td></td> 
    <td> Event triggered when the object is destroyed </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual bool on_reload() { return false; }</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td></td>
    <td><strong> return: </strong> false if reload fails, true if reload is successful </td> 
    <td> Event triggered when the object is reloaded </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual void on_final_camera(const double3& pos, const quat& rot) { }</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td>
      <strong> pos: </strong> camera position in world space<br>
      <strong> rot: </strong> camera rotation as a quaternion
    </td>
    <td></td> 
    <td> Invoked after the final camera position in the frame is known </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual void on_before_reload(coid::dynarray&lt;uint8&gt;& user_data) { }</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td>
      <strong> user_data: </strong> user data 
    </td>
    <td></td> 
    <td> Called before script module is reloaded </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual void on_after_reload(const coid::dynarray&lt;uint8&gt;& user_data) { }</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td>
      <strong> user_data: </strong> value filled in on_before_reload
    </td>
    <td></td> 
    <td> Event triggered after the script module is reloaded </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual bool on_mouse_button(int button, bool state, ot::kbd_modifier modifiers) { return false; }</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td>
      <strong> button: </strong> mouse button (0 = left, 1 = right, 2 = middle)<br>
      <strong> state: </strong> true for pressed, false for released<br>
      <strong> modifiers: </strong> keyboard modifier bit flags, from LSB: LSHIFT, RSHIFT, LCTRL, RCTRL, LALT, RALT
    </td>
    <td><strong> return: </strong> </td> 
    <td> Mouse button press/release event </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual bool on_mouse_wheel(int dy, ot::kbd_modifier modifiers) { return false; }</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td>
      <strong> dy: </strong> roll amount<br>
      <strong> modifiers: </strong> keyboard modifier bit flags
    </td>
    <td><strong> return: </strong> </td> 
    <td> Mouse wheel event </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual void on_main_menu(bool value) { }</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td>
      <strong> value: </strong> true if menu opened, false if menu closed
    </td>
    <td></td> 
    <td> Event fired on the main menu open/close </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual void on_preload_object_done(coid::token model_url) { }</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td>
      <strong> model_url: </strong> url of preloaded objdef
    </td>
    <td></td> 
    <td> Event called when preloading of object is done </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>virtual void force_bind_script_events() { }</code></pre>
    </td>
  </tr>
  <tr> 
    <th width="500"> Parameter Description </th> 
    <th width="500"> Returns </th> 
    <th width="500"> Description </th>
  </tr>
  <tr> 
    <td></td>
    <td></td> 
    <td>  </td>
  </tr>
  <tr>
    <td colspan="3">
    </td>
  </tr>
</table>