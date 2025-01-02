## Getting interface in script
### JavaScript
```js
    this.explosions = this.$query_interface('ot::js::explosions.get');
```

### Lua
```lua
    self.explosions = query_interface("lua.ot.explosions.get")
```

## Methods

<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint launch_combo(const double3& pos, const float3& speed, float size, const float3& color, const float3& smoke_color, float emitter_radius, float emitter_speed, float particle_size, float smoke_timeout, bool crater, bool solids, bool smoke, bool shadows = false);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
	<strong>pos:</strong> Launch position<br>
        <strong>speed:</strong> Launch speed vector<br>
        <strong>size:</strong> Size<br>
        <strong>color:</strong> Color<br>
        <strong>smoke_color:</strong> Smoke color<br>
        <strong>emitter_radius:</strong> Emitter radius<br>
        <strong>emitter_speed:</strong> Emitter speed<br>
        <strong>particle_size:</strong> Particle size<br>
        <strong>smoke_timeout:</strong> Smoke timeout<br>
        <strong>crater:</strong> Flag for crater creation<br>
        <strong>solids:</strong> Flag for solids<br>
        <strong>smoke:</strong> Flag for smoke<br>
        <strong>shadows:</strong> Flag for shadows
    </td>
    <td><strong>return:</strong> Combo ID</td>
    <td>Launch projectile with a combination of effects</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint launch_tracer(const double3& pos, const float3& speed, float size, const float3& color, float fadeout = 0.5f, float trail = 0.2f, float timeout = 0.0f, float age = 0, uint tracer_id = UMAX32, entity_handle entid = entity_handle(), uint uservalue = 0);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
        <strong>pos:</strong> Launch position<br>
        <strong>speed:</strong> Launch speed vector<br>
        <strong>size:</strong> Tracer size<br>
        <strong>color:</strong> Tracer color<br>
        <strong>fadeout:</strong> Emission reduction parameter<br>
        <strong>trail:</strong> Length of the trail<br>
        <strong>timeout:</strong> Tracer existence time<br>
        <strong>age:</strong> Age of the tracer<br>
        <strong>tracer_id:</strong> Tracer ID to reuse<br>
        <strong>entid:</strong> Object ID to be dragged by tracer<br>
        <strong>uservalue:</strong> Custom value
    </td>
    <td><strong>return:</strong> Tracer ID</td>
    <td>Launch a ballistic tracer with an explosion on impact</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void flash(const double3& pos, float intensity, const float4& color, float range, float timeout);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
        <strong>pos:</strong> Position<br>
        <strong>intensity:</strong> Flash intensity<br>
        <strong>color:</strong> Flash color<br>
        <strong>range:</strong> Flash range<br>
        <strong>timeout:</strong> Flash duration
    </td>
    <td></td>
    <td>Create a flash effect</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>const coid::dynarray&lt;ot::impact_info&gt;& landed_tracers() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> Array of impact_info</td>
    <td>Get array of landed tracers</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void destroy_tracer(uint tracer);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>tracer:</strong> Tracer ID</td>
    <td></td>
    <td>Destroy a tracer object before its lifetime ends</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void make_crater(const double3& pos, float radius);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
        <strong>pos:</strong> ECEF world position<br>
        <strong>radius:</strong> Approximate crater radius
    </td>
    <td></td>
    <td>Create a crater directly</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint create_smoke(const double3& pos, const float3& norm, float radius, float speed, float density, float fade_time, float timeout, const float3& color, float age = 0, uint id = UMAX32);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
        <strong>pos:</strong> ECEF world position<br>
        <strong>norm:</strong> Smoke ejection direction<br>
        <strong>radius:</strong> Emitter radius<br>
        <strong>speed:</strong> Ejection speed<br>
        <strong>density:</strong> Smoke density<br>
        <strong>fade_time:</strong> Smoke effect duration<br>
        <strong>timeout:</strong> Effect timeout<br>
        <strong>color:</strong> Smoke color<br>
        <strong>age:</strong> Age in seconds<br>
        <strong>id:</strong> Emitter ID
    </td>
    <td><strong>return:</strong> Emitter ID</td>
    <td>Create a smoke emitter</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void destroy_smoke(uint id);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>id:</strong> Smoke emitter ID</td>
    <td></td>
    <td>Destroy a smoke emitter</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint create_solid_particles(const double3& pos, const float3& norm, float emitter_radius, float particle_radius, float speed, float spread = 0.4f, float highlight = 0.0f, float age = 0, const float3& bcolor = float3(0.03, 0.02, 0.01), const float4& hcolor = float4(40, 6, 0, 10), uint id = UMAX32);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
        <strong>pos:</strong> ECEF world position<br>
        <strong>norm:</strong> Ejection direction<br>
        <strong>emitter_radius:</strong> Emitter radius<br>
        <strong>particle_radius:</strong> Max particle radius<br>
        <strong>speed:</strong> Ejection speed<br>
        <strong>spread:</strong> Direction dissipation<br>
        <strong>highlight:</strong> Highlight factor<br>
        <strong>age:</strong> Age in seconds<br>
        <strong>bcolor:</strong> Base particle color<br>
        <strong>hcolor:</strong> Highlight color<br>
        <strong>id:</strong> Emitter ID
    </td>
    <td><strong>return:</strong> Emitter ID</td>
    <td>Create an explosion of solid particles</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void destroy_solid_particles(uint id);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>id:</strong> Particle emitter ID</td>
    <td></td>
    <td>Destroy solid particles emitter</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void reset(bool smoke, bool craters);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
        <strong>smoke:</strong> Flag for resetting smoke effects<br>
        <strong>craters:</strong> Flag for resetting craters
    </td>
    <td></td>
    <td>Reset effects for smoke and craters</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint create_beam(float brightness = 100.0f, float half_distance = 7000.0f);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
        <strong>brightness:</strong> Beam light power<br>
        <strong>half_distance:</strong> Distance at which beam loses half its power</td>
    <td><strong>return:</strong> Device ID
    </td>
    <td>Create an infra beam device</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void destroy_beam(uint id);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>id:</strong> Beam ID</td>
    <td></td>
    <td>Destroy an infra beam device</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void beam_on(uint beam, const double3& from, const double3& to, float brightness = 0);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td>
        <strong>beam:</strong> Beam ID<br>
        <strong>from:</strong> Start position<br>
        <strong>to:</strong> End position<br>
        <strong>brightness:</strong> Beam brightness
    </td>
    <td></td>
    <td>Turn the beam on</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void beam_off(uint beam);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>beam:</strong> Beam ID</td>
    <td></td>
    <td>Turn the beam off</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>