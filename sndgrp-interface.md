## Getting interface in script
### JavaScript
From vehicle_script, aircraft_script or charob_script
```js
    this.snd = this.sound();
```

### Lua
From vehicle_script, aircraft_script or charob_script
```lua
    self.snd = self:sound()
```

## Methods

<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void attach_to_geom_inst(const pkg::geomob* obj);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>obj:</strong> geometric object to attach to
    </td>
    <td><strong></strong></td>
    <td>Attaches to object's geometric instance.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void attach_to_geom_inst(entity_handle entity);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>entity:</strong> entity handle to attach to
    </td>
    <td><strong></strong></td>
    <td>Attaches to entity's geometric instance.</td>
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
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>filename:</strong> relative path to the sound file
    </td>
    <td><strong></strong> sound ID</td>
    <td>Loads a sound file from the object or package directory. For independent sound groups, the filename refers to a path in the data or program directory.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint create_source(uint bone, ot::sound_type type = ot::sound_type::universal, float ref_distance = 0);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>bone:</strong> bone ID<br>
      <strong>type:</strong> sound type (default: universal)<br>
      <strong>ref_distance:</strong> reference distance for attenuation (default: 0)
    </td>
    <td><strong></strong> source ID</td>
    <td>Creates a sound source associated with a specific bone.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint create_source_wo_bone(ot::sound_type type = ot::sound_type::universal);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>type:</strong> sound type (default: universal)<br>
    </td>
    <td><strong></strong> source ID</td>
    <td>Creates a sound source.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_source_ecef(uint source_id, const double3& pos);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>source_id:</strong> ID of the source<br>
      <strong>pos:</strong> position in ECEF coordinates
    </td>
    <td><strong></strong></td>
    <td>Sets the position of the source in ECEF coordinates. Once used, the source always relies on ECEF positioning.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

 <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_source_class(uint sourceid, ot::sound_class sndclass);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>source_id:</strong> ID of the source<br>
      <strong>sndclass:</strong> sound class
    </td>
    <td><strong></strong></td>
    <td>Sets source type.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void play(uint sourceid, uint snd, bool looping, bool enqueue, bool break_prev_loops = true);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>sourceid:</strong> ID of the source<br>
      <strong>snd:</strong> sound ID<br>
      <strong>looping:</strong> whether the sound should loop<br>
      <strong>enqueue:</strong> whether the sound should be enqueued and wait until the previous one ends<br>
      <strong>break_prev_loops:</strong> removes existing loops if true, otherwise the new sound is added to the loop chain (default: true)
    </td>
    <td><strong></strong></td>
    <td>Plays sound.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void play_sound(uint id, uint snd);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>id:</strong> ID of the sound source<br>
      <strong>snd:</strong> ID of the sound to play
    </td>
    <td></td>
    <td>Plays the sound once, discarding any previously playing sounds.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void play_loop(uint id, uint snd);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>id:</strong> ID of the sound source<br>
      <strong>snd:</strong> ID of the sound to play
    </td>
    <td></td>
    <td>Plays the sound in a loop, breaking any previously playing sounds.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void enqueue_sound(uint id, uint snd);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>id:</strong> ID of the sound source<br>
      <strong>snd:</strong> ID of the sound to enqueue
    </td>
    <td></td>
    <td>Enqueues the sound to be played once previous loops are finished and then discarded.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void enqueue_loop(uint id, uint snd, bool break_prev_loops = true);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>id:</strong> ID of the sound source<br>
      <strong>snd:</strong> ID of the sound to enqueue<br>
      <strong>break_prev_loops:</strong> if true, breaks any existing loops (default: true)
    </td>
    <td></td>
    <td>Enqueues the sound to play in a loop. If break_prev_loops is true, it removes any existing loops, otherwise the new sound is added to the loop chain.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool is_playing(uint id);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>id:</strong> ID of the sound source
    </td>
    <td>True if sound is playing, false otherwise</td>
    <td>Checks if the specified sound source is currently playing.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool is_looping(uint id);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>id:</strong> ID of the sound source
    </td>
    <td>True if sound is looping, false otherwise</td>
    <td>Checks if the specified sound source is currently looping.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void stop(uint id);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>id:</strong> ID of the source
    </td>
    <td><strong></strong></td>
    <td>Stops sounds on the specified sound source.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_pitch(uint id, float pitch);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>id:</strong> ID of the sound source<br>
      <strong>pitch:</strong> pitch value to set for the sound
    </td>
    <td></td>
    <td>Sets the pitch of the sound source.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_ref_distance(uint id, float ref_dist);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>id:</strong> ID of the sound source<br>
      <strong>ref_dist:</strong> reference distance for sound attenuation
    </td>
    <td></td>
    <td>Sets the reference distance.<br>
        Open AL distance attenuation model<br>
        https://www.desmos.com/calculator/f20nyvlupa</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_gain(uint id, float gain);</code></pre>
    </td>
  </tr>
  <tr>
    <th>Parameter Description</th>
    <th>Returns</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>id:</strong> ID of the source<br>
      <strong>gain:</strong> gain (volume) level
    </td>
    <td><strong></strong></td>
    <td>Sets the gain (volume) for the specified sound source.</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>